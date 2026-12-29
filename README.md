# ACh Telegram Emoji

**13 published packs · 2,333 custom emoji** · [Download the public ID catalogue](https://raw.githubusercontent.com/AChWorks/ach-telegram-emoji/main/packs.json) · [Schema and verification](docs/TELEGRAM-PACKS.md)

[packs.json](packs.json) lists the names, links and custom emoji IDs for all 13 packs. When using these IDs in a bot, keep them as strings.

| Family | Filled · text color | Filled · fixed colors | Line · fixed colors | Outline · text color |
| --- | --- | --- | --- | --- |
| MingCute | [Default](https://t.me/addemoji/AChDefault_by_AChEmojiBot) | [Fill](https://t.me/addemoji/AChFill_by_AChEmojiBot) | [Line](https://t.me/addemoji/AChLine_by_AChEmojiBot) | [Outline](https://t.me/addemoji/AChOutline_by_AChEmojiBot) |
| Solar | [Default](https://t.me/addemoji/AChSolarDefault_by_AChEmojiBot) | [Fill](https://t.me/addemoji/AChSolarFill_by_AChEmojiBot) | [Line](https://t.me/addemoji/AChSolarLine_by_AChEmojiBot) | [Outline](https://t.me/addemoji/AChSolarOutline_by_AChEmojiBot) |
| Phosphor | [Default](https://t.me/addemoji/AChPhosphorDefault_by_AChEmojiBot) | [Fill](https://t.me/addemoji/AChPhosphorFill_by_AChEmojiBot) | [Line](https://t.me/addemoji/AChPhosphorLine_by_AChEmojiBot) | [Outline](https://t.me/addemoji/AChPhosphorOutline_by_AChEmojiBot) |

Each of these twelve packs has 191 entries in the same order. [Hell Service VPN](https://t.me/addemoji/HellServiceVPN_by_AChEmojiBot) has 41 service, client and platform icons with its own keys.

## Look up an emoji

```python
import json
from pathlib import Path

packs = json.loads(Path("packs.json").read_text(encoding="utf-8"))["packs"]
wallet = packs["AChSolarFill"]["ids"]["wallet"]
zero = packs["AChDefault"]["ids"]["number-0"]
vpn = packs["HellServiceVPN"]["ids"]["WireGuard"]
```

## Telegram pack credits

- **ACh Default, Fill, Line and Outline** use [MingCute Design](https://github.com/Richard9394/MingCute) via [Iconify](https://github.com/iconify/icon-sets/blob/master/json/mingcute.json), under [Apache 2.0](https://github.com/Richard9394/MingCute/blob/main/LICENSE). ACh recolored and resized the icons and adjusted the line weight.
- **ACh Solar** uses [Solar by 480 Design](https://www.figma.com/community/file/1166831539721848736), licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). [Vector source](https://github.com/iconify/icon-sets/blob/master/json/solar.json). ACh selected and mapped the icons, rendered them as 100 × 100 PNGs, changed colors and line weights, and redrew the dot-circle variant.
- **ACh Phosphor** uses [Phosphor Icons](https://github.com/phosphor-icons/core), Copyright (c) 2023 Phosphor Icons. [Full MIT license and copyright notice](assets/sources/phosphor/LICENSE.phosphor.txt). [Vector source](https://github.com/iconify/icon-sets/blob/master/json/ph.json). ACh selected and mapped the icons, changed colors and line weights, and rendered 100 × 100 PNGs.
- Each edition includes 180 family icons plus 11 ACh number badges (0–10) using DejaVu Sans Bold. Default is designed for Telegram text-color adaptation. Fill and Line use fixed colors. No endorsement by the original designers is implied.
- **Hell Service VPN** combines custom badges, an Iran silhouette and third-party marks. See [provenance and remaining checks](docs/TELEGRAM-PACKS.md#provenance). Inclusion does not grant rights to redistribute logos.

## Development

[Project scope](docs/PROJECT-SPEC.md) · [Development and operations](docs/DEVELOPMENT.md) · [Icon sources](docs/ICON-SOURCES.md) · [Issues](https://github.com/AChWorks/ach-telegram-emoji/issues)

The Phosphor renderer demo and experimental Telegram CLI are separate from the published catalogue. No token is needed to read public IDs.

**Project license: [Mozilla Public License 2.0 (MPL-2.0)](LICENSE).** Original ACh source code, tools, tests, and project documentation are made available under MPL-2.0. The license requires modified covered source files to remain under MPL when distributed, while allowing use alongside separately licensed files. This does **not** relicense third-party Phosphor assets, generated artwork based on them, or externally imported emoji/stickers; those retain their own rights and notices.

Never commit bot tokens, service credential IDs, operator identities, chat contents, local `data/` selections, virtual environments, or private imported files.
