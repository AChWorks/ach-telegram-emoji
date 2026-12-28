# ACh Telegram Emoji

A public workspace for designing, curating, generating, and publishing **Telegram Custom Emoji and Sticker packs**.

> مخزن پروژهٔ ACh برای ساخت و مدیریت پک‌های اختصاصی ایموجی و در آینده استیکر تلگرام. منابع و مراحل کار در همین مخزن نگهداری می‌شوند.

## Telegram pack credits

| Published collection | Default | Fill | Line |
| --- | --- | --- | --- |
| ACh Solar | [Default](https://t.me/addemoji/AChSolarDefault_by_AChEmojiBot) | [Fill](https://t.me/addemoji/AChSolarFill_by_AChEmojiBot) | [Line](https://t.me/addemoji/AChSolarLine_by_AChEmojiBot) |
| ACh Phosphor | [Default](https://t.me/addemoji/AChPhosphorDefault_by_AChEmojiBot) | [Fill](https://t.me/addemoji/AChPhosphorFill_by_AChEmojiBot) | [Line](https://t.me/addemoji/AChPhosphorLine_by_AChEmojiBot) |

The following notices apply to the Default, Fill and Line editions. Pack titles point here so recipients can find the sources and terms.

- **ACh Solar** uses [Solar by 480 Design](https://www.figma.com/community/file/1166831539721848736), licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). [Vector source](https://github.com/iconify/icon-sets/blob/master/json/solar.json). ACh selected and mapped the icons, rendered them as 100 × 100 PNGs, changed colors and line weights, and redrew the dot-circle variant.
- **ACh Phosphor** uses [Phosphor Icons](https://github.com/phosphor-icons/core), Copyright (c) 2023 Phosphor Icons. [Full MIT license and copyright notice](assets/sources/phosphor/LICENSE.phosphor.txt). [Vector source](https://github.com/iconify/icon-sets/blob/master/json/ph.json). ACh selected and mapped the icons, changed colors and line weights, and rendered 100 × 100 PNGs.
- Each edition includes 180 family icons plus 11 ACh number badges (0–10) using DejaVu Sans Bold. Default is designed for Telegram text-color adaptation. Fill and Line use fixed colors. No endorsement by the original designers is implied.

![Three Phosphor-based styles, twelve demo icons](previews/phosphor-3-styles.png)

## What is already here

- **Source list:** [icon libraries, URLs, and license considerations](docs/ICON-SOURCES.md).
- **Telegram references:** [candidate packs and links](docs/TELEGRAM-PACKS.md).
- **Static icon renderer:** `render_icon_pack.py` converts Phosphor SVG icons to transparent Telegram-sized PNGs in three styles: `mono`, `color`, and `badge`.
- **Sample assets:** 12 icons × 3 styles, plus cached upstream SVGs, manifest, preview and upstream MIT license in `assets/` and `previews/`.
- **Telegram pack workbench (experimental):** `emoji_tool.py` can import emoji from public packs by short name, collect chosen emoji from an authorized bot chat, list/remove selections, archive original media, and prepare a new set via Bot API. The published sets above were created separately via Bot API. They do not validate the import or publishing paths in this experimental tool.
- **Offline tests:** `tests/test_emoji_tool.py`.

## Developer quick start

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
.venv/bin/python render_icon_pack.py
```

The renderer downloads only the required Phosphor SVGs at a pinned upstream revision, then caches them in `assets/sources/phosphor/`. It does not require a Telegram token. You can select icons with `--icons wallet,gear,credit-card`. See [development and Telegram procedures](docs/DEVELOPMENT.md).

## Direction

1. Curate or import licensed emoji and icons; allow selections rather than copying every item.
2. Generate consistent styles and compare them at **actual Telegram display sizes**.
3. Assemble and validate Custom Emoji sets, then publish only after explicit owner approval.
4. Extend the same project to **regular/static and animated/video Telegram Stickers** when that phase is authorized.

The durable project scope and completion criteria are in [PROJECT-SPEC](docs/PROJECT-SPEC.md). Unfinished work belongs in [GitHub Issues](https://github.com/AChWorks/ach-telegram-emoji/issues) rather than chat history.

## Attribution and licensing

The Phosphor sample icons are licensed **MIT** by their respective copyright holders; their unmodified license is included in [`assets/sources/phosphor/LICENSE.phosphor.txt`](assets/sources/phosphor/LICENSE.phosphor.txt) and the source revision is recorded in the manifest. Other recommended libraries may require attribution or have different redistribution rules. The linked library is **not** automatically imported or licensed by this repository. See [ICON-SOURCES](docs/ICON-SOURCES.md).

**Project license: [Mozilla Public License 2.0 (MPL-2.0)](LICENSE).** Original ACh source code, tools, tests, and project documentation are made available under MPL-2.0. The license requires modified covered source files to remain under MPL when distributed, while allowing use alongside separately licensed files. This does **not** relicense third-party Phosphor assets, generated artwork based on them, or externally imported emoji/stickers; those retain their own rights and notices.

Never commit bot tokens, service credential IDs, operator identities, chat contents, local `data/` selections, virtual environments, or private imported files.
