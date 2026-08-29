# Agent Note: 基于 web kernel 的 factory profile 模板

Status: implemented

[English](2026-08-29-factory-profile-template.md) | 中文

## 问题

Fábrica 产品需要一个具名 `dsh` profile 来启动 harness kernel。把 `web` 模板键当作静默别名会隐藏该产品名，并让 Flow、ERP 或 NocoBase 包进入初始 bundle 列表，仿佛它们就是 kernel。

再做一个仅供 factory 使用的应用 bundle，会在 client 叶子存在之前发明第二套浏览器 UI。

## 决策

`PROFILE_TEMPLATES.factory` 是 [app-boot profile 模板](../../../../packages/boot/app-boot/src/profile.ts) 中一个独立的随附键。其有序 bundle 为 `@deepseek-ai/dsh-base` 然后 `@deepseek-ai/dsh-web-app`，与 `web` 相同，且 `patchReload: live`。`loadProfile(..., 'factory', ...)` 在首次使用时自动初始化该目录。没有 `dsh factory` 别名。

初始 bundle 名称不包含子串 `flow`、`erp`、`frappe`、`kb`、`dbhub`、`channels` 或 `nocobase`。后续叶子分别持有 SaaS 耦合、Flow 轨道和 client profile。

本笔记细化 [profile 插件组合包](../architecture/2026-08-05-profile-plugin-bundles.zh.md) 中的清单；该笔记仍持有分层、双锚点解析和 `dsh plugin`。

## 测试

`packages/boot/app-boot/tests/profile.spec.ts` 会加载 `factory`，断言 `dsh.profile.bundles` 等于模板，并拒绝每个 bundle 名称中的禁止子串。

## 曾考虑的替代方案

**把 `factory` 当作 `web` 的别名。** 不予采纳，因为静默别名没有自己的模板键，之后对 `web` 的改动会在没有独立约定的情况下改写 Fábrica 启动，测试也无法单独固定 factory 的 bundle 列表。

**交付新的 `@deepseek-ai/dsh-factory-app` 组合包。** 不予采纳，因为本叶子不新增 UI；kernel 就是现有 web-app 栈，只是使用产品名。

**在模板中纳入 Flow、ERP、WeKB、DBHub、Channels 或 NocoBase。** 不予采纳，因为那些包不是 kernel；后续工单持有这些耦合。

**启动时要求 Codex。** 不予采纳，因为随附 kernel 已经通过 `dsh --profile` 启动，不依赖该基础。

## 后果

`dsh --profile factory` 会像其他随附模板一样自动初始化，并启动与 `web` 相同的浏览器应用。两个键共享一份 bundle 列表；改动 `web` 不会改写 `factory`。领域产品由后续叶子叠加，本模板也不包含 factory 专用 UI。
