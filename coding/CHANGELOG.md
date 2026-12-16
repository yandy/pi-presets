# CHANGELOG

本组合包的变更记录：每次第三方依赖升/降级、清单路径变化都记一条。

## [0.1.1] - 2026-12-16

- 升级依赖 `superpowers` `v7.0.2` → `v7.1.0`（commit `522986dabe61efd8bee711a6ffe30df679cf6195`），仍以 `git+https://github.com/obra/superpowers.git#v7.1.0` 声明。
- v7.1.0 的主要变化是 brainstorming 提问更少、小改动更快、worktree 清理更安全（<https://github.com/obra/superpowers/releases/tag/v7.1.0>）。
- skills 仍为 15 个，扩展路径仍是 `node_modules/superpowers/.pi/extensions/superpowers.ts`；`.pi/extensions/superpowers.ts` 本次有更新。
- 更新 `package-lock.json` 时需临时执行一次 `npm install --allow-git=all`：npm 12 在已有 lockfile 且根 git 依赖换 tag 时会误报 `EALLOWGIT`（<https://github.com/npm/cli/issues/10373>）。更新完成后 `allow-git=root` 下 `npm ci` 正常。

## [0.1.0] - 2026-11-20

- 初始版本，`coding` 类。
- 新增依赖 `superpowers` `v7.0.2`（<https://github.com/obra/superpowers>，commit `22f0b463e7a5e579904dd6211a520321035526f7`），以 `git+https://github.com/obra/superpowers.git#v7.0.2` 声明。
- 提供 15 个 skills（`node_modules/*/skills` 命中 `node_modules/superpowers/skills`）与 1 个扩展（`node_modules/superpowers/.pi/extensions/superpowers.ts`）。
- 扩展写显式路径而非 glob：pi 的 glob 展开会丢弃含 `.` 开头路径段的匹配，`node_modules/*/.pi/extensions` 匹配不到。
- `package-lock.json` 的 `resolved` 手工固定为 `git+https://…`，替换 npm 默认写出的 `git+ssh://git@github.com/…`，避免要求 GitHub SSH key。
