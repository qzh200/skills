---
name: minecraft-vanilla-block-models
description: Minecraft 版本 blockstate/模型/纹理资源管线：从客户端 jar 提取内嵌资源、运行时版本目录加载、modres 模型解析与渲染集成及验证
---

# 原版方块模型与纹理管线

## 适用场景
在原理图/模型渲染器中扩展或修改 Minecraft 原版方块几何与纹理解析：内嵌资源、下载的运行时版本资源、blockstate 变体/multipart 解析、UV/旋转/着色。

## 内嵌资源与运行时版本资源
- 内嵌仅保留 `assets/minecraft/blockstates/*.json` 与 `assets/minecraft/models/block/*.json`（体积小，随二进制分发），纹理单独放 `assets/minecraft/textures/block/*.png`、`entity/*.png` 与 `lang/{zh_cn,en_us}.json`；不要把 PNG 重复打进模型目录。
- 从用户实例/客户端 jar 提取时，模型 `parent` 引用应留在 `block/` 内，纹理引用为 `minecraft:block/...`；不同版本纹理集可能缺名称（如链条/草），需别名到现有纹理或回退。
- 新增方块若在所用版本 jar 中无 blockstate/模型，应继续走旧形状/纹理回退，不要强行报错。
- 运行时版本管理：从版本清单与版本 JSON 获取 `client.jar`（镜像源 + 官方源回退），只解出 `blockstates/models` JSON、`textures/{block,entity}` PNG、`lang/{zh_cn,en_us}.json` 到 `<root>/<version>/assets/minecraft/...`；先写临时目录再重命名；拒绝缺 blockstates（要求 1.13+）与路径穿越；缓存清单与当前版本标记。
- `LoadOfficialDir(dir)` 构造 `vanilla=true` 的 store（键 `minecraft:block/x`、`minecraft:entity/...`、`minecraft:...`）；缺少 blockstates 返回错误。活动 store 用原子指针管理，nil 表示回退内嵌。
- 调色板：每个方块取默认属性（变体用最低分偏好 north/bottom/straight/y/false；multipart 取首个 `when`）；合并原版与模组，按完整方块 ID 去重，排除空气；中文名仅对运行时语言缺失的项回退内嵌表。

## 模型加载规则
- `LoadModelFS(fsys, root, ns)` 构造无纹理/语言的模型 store，渲染侧用 `sync.OnceValue` 只初始化一次。
- 先查内嵌/运行时模型文件，**再**回退 builtin 模板；否则 `block/cube_all`、`block/rail_flat` 等模板会短路丢失原始 elements。
- 解析器必须接受 `ns == "minecraft"`，由调用方决定使用哪个 store。
- 原版语义用 `vanilla` 标志隔离，避免影响模组行为与既有测试：
  - 面省略 `uv` 时按元素边界隐式推导默认 UV（down/up/north/south/west/east 各有映射）；模组四边无 uv 保持 `HasUV=false`。
  - 元素旋转的 `rescale`：绕旋转轴垂直的两轴按 `1/cos(angle)` 缩放后再旋转。
- multipart：收集**所有**匹配的 `apply`；若任一部件解析出四边面，则把全部部件合并为四边面模型（立方体部件转 6 面）；全部为立方体模板时返回第一个（保持模组测试契约）。`when` 字符串值需支持 `a|b` 多选。
- 满方块优化：单元素 `[0,0,0]→[16,16,16]`、无旋转/缩放、6 面、纯满 UV（或省略）→ 输出 `cube` 模板并带每面 `FaceTint`（-1 为无），让渲染器走带剔除与 AO 的盒体路径；草方块等多元素保持四边面。
- 四边面记录 `Face`（0..5 对应 ±X ±Y ±Z，-1 交叉）、`TintIndex`（-1 无）、`Closed`（元素定义全 6 面）；原版按 `TwoSided && !Closed` 做背面剔除。
- 每面 `FaceTint` 初始化为 -1，并随 blockstate `x`/`y` 旋转一起旋转。

## 渲染集成
- 解析顺序：活动运行时 store →（若活动非 nil）内嵌 store → 特殊模型 → 通用回退。
- 纹理读取：优先活动运行时 store，回退内嵌纹理集。
- **缓存键必须包含资源代际前缀**（store 代际 + 运行时版本代际），覆盖所有纹理/图标/模型/面缓存；否则切换版本后残留旧纹理。
- 纹理键需包含纹理名、tint 类型、alpha、UV 矩形与 UV 旋转。着色按 `tintindex`（草/树叶/红石/干叶/水炼药锅等）配合 alpha 规则。
- 不要把 cube 纹理接入旧的逐面纹理候选表；调色板/图标统一走模型构建入口。

## 验证
- `go vet ./...`、`go test ./...`、重新构建。
- 审计脚本：对示例/素材调色板中的每个 `minecraft:*` 状态解析模型，检查所有四边形/立方体纹理引用是否存在于纹理集；预期未解析项仅为实体/内建/当前 jar 缺失的方块。
- 运行时切换测试：临时版本目录 → 加载 → 注入 store → 图标/模型反映新纹理；注入 nil 后必须回到内嵌纹理（可抓缓存键缺前缀）。
- 接触表视觉检查：场景构建+渲染导出检查草方块侧面叠加、树叶着色、楼梯/半砖/栅栏/墙/玻璃板、门/活板门、活塞/漏斗/侦测器、红石/铁轨、作物交叉植物。清理临时脚本与输出图。
