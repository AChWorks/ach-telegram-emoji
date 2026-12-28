# Project specification — ACh Telegram Emoji

**Status:** [Custom emoji are live](TELEGRAM-PACKS.md). Ordinary stickers remain [parked](https://github.com/AChWorks/ach-telegram-emoji/issues/2).

## Purpose

ACh Telegram Emoji is the single repository for an ACh-branded design and production workflow for Telegram **Custom Emoji** and, later, **Sticker** packs. It is a curated library and reproducible set of tools, not an attempt to rehost every icon catalogue.

## Accepted scope

- Preserve references and terms for potentially useful external icon libraries.
- Select or import licensed assets, avoiding unnecessary manual re-creation where existing Telegram media can be reused.
- Support multiple consistent variants of the same visual family, e.g. monochrome, colored/duotone, and colored-background badges.
- Keep source provenance and license/permission records alongside outputs.
- Prepare, preview, validate, and publish Telegram Custom Emoji packs owned by ACh.
- Extend to Telegram stickers later without migrating the project to another repository.
- Keep work, evidence, future decisions and incomplete tasks in the repository and Issues rather than relying on chat history.

## Product and engineering boundaries

- **Publishing is an external action.** Present the exact title, short name, owner, assets and target Telegram account for owner approval before publishing or changing live packs.
- **Credential and personal data boundaries:** Use an approved protected service credential/runtime mechanism; never store secrets or real-user messages/selection state in public Git.
- **Source rights:** The current families use selected icon libraries and custom artwork. Earlier third-party Telegram import candidates are out of scope. Check rights separately for future sources.
- **Project license:** ACh-authored source code, tools, tests, and project documentation use [MPL-2.0](../LICENSE). Third-party artwork and derived icon outputs are not relicensed by the repository-wide license.
- **Third-party library terms:** Follow each set's license as applied to specific files; not every “free” icon is redistributable. Preserve required notices/attribution.
- **Style consistency:** Each generated pack should have a coherent source, weight, scale, padding and palette, even if the wider project hosts many families.
- Do not invent restrictions unrelated to real Telegram format/API contracts. Keep import, transformation and publishing separate so experiments do not imply publication.

## Delivery evidence

See the [public catalogue and verification procedure](TELEGRAM-PACKS.md). The [development guide](DEVELOPMENT.md) separates production evidence from the renderer and CLI tests.

## Primary references

- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Telegram sticker creation and formats](https://core.telegram.org/stickers)
- [Icon sources](ICON-SOURCES.md)
- [Developer / operation guide](DEVELOPMENT.md)
