# webtiles-lua

<!--
[![License](https://img.shields.io/github/license/eak1mov/webtiles-lua)](https://github.com/eak1mov/webtiles-lua/blob/main/LICENSE)
[![GitHub Repo](https://img.shields.io/github/stars/eak1mov/webtiles-lua)](https://github.com/eak1mov/webtiles-lua)
-->

Lua implementation of [WebTiles](https://github.com/eak1mov/webtiles) tile storage format.

## Requirements

- Lua 5.1+ or LuaJIT
- `flatbuffers` (included)
- `bit` (only required for Lua 5.1: [bitlib](https://github.com/LuaDist/bitlib))
- [Bazel](https://bazel.build/) (for docker images and tests)

### Usage in Nginx/OpenResty

Build docker image example:
```bash
bazel build nginx:docker_pkg
docker build -t webtiles-nginx-dev - < bazel-bin/nginx/docker_pkg.tar.gz
```

`nginx.conf`:
```nginx
location ~ ^/tiles/\d+/\d+/\d+$ {
    content_by_lua_file /usr/local/openresty/nginx/lua/handle_tiles.lua;
}
```

`handle_tiles.lua`:
```lua
local wt = require("webtiles")
local x, y, z = ...
local function fileAccess(offset, size)
    -- read file via io.open or other methods
end
local tileData = wt.readTileData(x, y, z, fileAccess)
ngx.print(tileData)
```

## Tests

```
$ bazel build testdata
$ lua5.3 webtiles_test.lua
$ lua5.1 webtiles_test.lua
$ luajit webtiles_test.lua
```

## Perfomance comparison

Hardware configuration: AMD EPYC 9654, 96 CPU, 25 GbE network. Datasets were stored in tmpfs.  
Load profile is based on requests from OSM [tile_logs](https://planet.openstreetmap.org/tile_logs/).

| Tile Storage Format  | small_z14                  | medium_z12               | large_z15                |
|----------------------|----------------------------|--------------------------|--------------------------|
| WebTiles (Basic)     | 100k+ RPS, 24 Gbps, 7 CPU  | 59k RPS, 25 Gbps, 9 CPU  | 80k RPS, 25 Gbps, 7 CPU  |
| WebTiles (Sparse)    | 100k+ RPS, 24 Gbps, 19 CPU | 59k RPS, 25 Gbps, 14 CPU | 80k RPS, 25 Gbps, 42 CPU |
| static files z/x/y   | 100k+ RPS, 24 Gbps, 5 CPU  | 59k RPS, 25 Gbps, 5 CPU  | fail¹                    |
| mbtileserver v0.11.0 | 51k RPS, 12 Gbps, 46 CPU   | 32k RPS, 14 Gbps, 36 CPU | 40k RPS, 13 Gbps, 52 CPU |
| go-pmtiles v1.29.1   | 38k RPS, 9 Gbps, 14 CPU    | 29k RPS, 12 Gbps, 17 CPU | 36k RPS, 11 Gbps, 13 CPU |

¹ _Ran out of inodes due to too many files._  

`large_z15` — tiles from `20251229.pmtiles`, `~120 GiB`.  
`medium_z12` — tiles from `20251229.pmtiles`, zooms 0-12 only, `~16 GiB`.  
`small_z14` — tiles from `2024-12-27-netherlands.mbtiles`, 52071 tiles, `~650 MiB`.  
