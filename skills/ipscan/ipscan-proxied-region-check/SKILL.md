---
name: ipscan-proxied-region-check
description: Add or change an IP-region/service-region check in E:/ip_scan (Go + Onevra/MyGo) that requests a site through a node via the built-in client.
---

# Adding a proxied region/service check to ipscan

## Relevant files
- `internal/speedtest/dial.go` — `OpenStream(ctx, node, host, port)` opens a tunnel through supported nodes. Unsupported protocols return `内置客户端暂不支持 ...`.
- `internal/google/region.go` — example lookup: Google Terms `国家/地区版本`. `ParseRegion` regex: `国家/地区版本：</a>\s*([^<]{1,32})`.
- `internal/app/app.go` — `RegionLookup` interface, `App.Region`, `Row.GoogleRegion/GoogleBusy/GoogleErr`, `lookupRegions` (4 workers), gen-guarded updates.
- `internal/screen/table.go` — column spec list, `cells` index cases, `compareRows`, `hasSortValue`, `matchesQuery`.
- `cmd/ipscan/main.go` — dependency wiring (`controller.Region = google.New()`).

## Steps
1. Probe package: parse endpoint via `url.Parse`, require https, `speedtest.OpenStream`, wrap `tls.Client` with `ServerName`, write manual `GET` HTTP/1.1 with `Connection: close`, `http.ReadResponse`, limit body, parse marker.
2. Add optional provider to `App`; run concurrently with `Scanner.Scan` and `Wait` before status Done. Cap workers; use `a.update(gen, ...)` for every row write.
3. On cancel, clear busy but do not leave an error (check `ctx.Err()`).
4. Table: insert column spec, shift every later `case N` in `cells`, add sort/search support. Column min widths must keep score visible at 1180 px; shrink list is `{4, 5, 0}`.
5. README: feature table, mechanism section, project structure, data sources/privacy, known limits. Update any “default makes no proxied connection” claim.

## Verification
- `go test ./...`, `go vet ./...`, `go build`.
- UI: run the screen test and inspect snapshot `%TEMP%\ipscan-*.png` at 1280 and 1180 widths.
- Parser: fetch live page with Python urllib (direct socket may hang), save HTML, run `ParseRegion` in a temporary Go test, then delete fixture/test.
- `-race` unavailable (no cgo on this Windows box).

## Gotchas
- Same node may differ from IP registry; keep the two columns independent.
- Unsupported protocols are majority in many subscriptions; expected column value is `不支持`.
- Google page can change; return `查询失败` rather than fabricate a value.
