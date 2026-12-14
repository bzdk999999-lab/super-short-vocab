# 超级短词库 / Super Short Vocab

单文件离线优先的中英德短词库工具，支持 Supabase 云端账号同步与多设备协作。

- 线上地址（HTTPS，GitHub Pages）：https://bzdk999999-lab.github.io/super-short-vocab/
- 本地离线版：直接打开 `index.html`（IndexedDB 本地存储，无需注册）。
- 云端同步版：登录后可跨设备同步、成员权限隔离、共享词库乐观并发同步。

## 技术

单文件 HTML（原生 JS + IndexedDB）+ Supabase（Postgres / Auth / PostgREST）。零构建。

## 部署

GitHub Pages 自动部署：`.github/workflows/pages.yml`（main 分支 push 触发）。
