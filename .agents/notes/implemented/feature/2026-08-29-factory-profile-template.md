# Agent Note: Factory profile template on the web kernel

Status: implemented

English | [中文](2026-08-29-factory-profile-template.zh.md)

## Problem

The Fábrica product needs a named `dsh` profile that boots the harness kernel. Reusing the `web` template key as a silent alias hides that product name and lets Flow, ERP, or NocoBase packages join the initial bundle list as if they were the kernel.

A new factory-only application bundle would invent a second browser UI before the client leaf exists.

## Decision

`PROFILE_TEMPLATES.factory` is a distinct shipped key in [app-boot profile templates](../../../../packages/boot/app-boot/src/profile.ts). Its ordered bundles are `@deepseek-ai/dsh-base` then `@deepseek-ai/dsh-web-app`, matching `web`, with `patchReload: live`. `loadProfile(..., 'factory', ...)` auto-initializes that directory on first use. There is no `dsh factory` alias.

The initial bundle names contain none of the substrings `flow`, `erp`, `frappe`, `kb`, `dbhub`, `channels`, or `nocobase`. Later leaves own SaaS coupling, the Flow rail, and the client profile.

This note specializes the inventory in [profile plugin bundles](../architecture/2026-08-05-profile-plugin-bundles.md); that note still owns layering, two-anchor resolution, and `dsh plugin`.

## Testing

`packages/boot/app-boot/tests/profile.spec.ts` loads `factory`, asserts `dsh.profile.bundles` equals the template, and rejects the forbidden substrings on each bundle name.

## Alternatives considered

**Treat `factory` as an alias of `web`.** Rejected because a silent alias has no own template key, so a later change to `web` would rewrite Fábrica boot without a distinct contract, and tests could not pin the factory bundle list independently.

**Ship a new `@deepseek-ai/dsh-factory-app` bundle.** Rejected because this leaf adds no UI; the kernel is the existing web-app stack under a product name.

**Include Flow, ERP, WeKB, DBHub, Channels, or NocoBase in the template.** Rejected because those packages are not the kernel; later tickets own those couplings.

**Require Codex to boot.** Rejected because the shipped kernel already launches through `dsh --profile` without that foundation.

## Consequences

`dsh --profile factory` auto-initializes like the other shipped templates and boots the same browser application as `web`. Two keys share one bundle list; changing `web` does not rewrite `factory`. Domain products layer on later, and a missing factory-specific UI stays out of this template.
