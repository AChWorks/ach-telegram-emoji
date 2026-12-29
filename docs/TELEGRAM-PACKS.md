# Published Telegram custom emoji

[The catalogue](../packs.json) is the single machine-readable record. [README](../README.md) links to the live sets and credits. No private chat, account or credential data is needed for lookup.

## Data contract

- `packs` is keyed by the short name before `_by_AChEmojiBot`. Use the exact `name` for Telegram API operations. Display titles are short labels without GitHub links. Never use them as lookup keys.
- `packs[pack].ids[icon]` is a decimal string for Telegram's `custom_emoji_id` or a button's `icon_custom_emoji_id`. Do not parse it as a JavaScript number. It is not a downloadable file ID.
- `icons.shared` gives the one-based position and fallback emoji for the twelve style packs. Keys match the original MingCute selection. Solar and Phosphor fields identify the closest source glyphs, not necessarily literal translations of the key. The last eleven positions are `number-1` through `number-10`, followed by `number-0`.
- `icons.vpn` gives the separate positions, fallback emoji and sources for Hell Service VPN. Keys are case-sensitive, including `V2Ray`, `WireGuard` and `ایران`. Use position for ordering, not JSON object iteration. Fallback emoji can repeat.
- Telegram applies contextual color only when `needs_repainting` is true. The catalogue records the static format and dimensions once at the root.

## Title changes

Keep the public credits and license notices accessible from the publishing bot’s About section and the README. Check both before removing any attribution link. For a title-only change, verify the bot and compare every live set against the catalogue first. Use `setStickerSetTitle` with the existing name and approved title only. Never recreate the set. Read back all sets, verifying titles, exact names, addemoji URLs and every ID in position order before updating titles and the verification date (Tehran time). On an uncertain result, read back before retrying.

## Provenance

The style packs were built from SVG icon families and the ACh numeric badges. Use the [license notices](../README.md#telegram-pack-credits) and the [source guide](ICON-SOURCES.md) before adapting artwork. Default uses the filled silhouette, Fill uses semantic colors and Line uses outlines with a nominal 15% weight increase. Outline preserves the exact alpha mask of each corresponding Line image and replaces its fixed colors with white for Telegram contextual recoloring (`needs_repainting=true`).

The VPN pack uses circular V2Ray and Trojan badges and rounded squares for L2TP, IPsec, VLESS, VMess, REALITY and Iran. A null source denotes an ACh design. Source links identify references, not redistribution permissions. Some third-party mark permissions remain unverified. This registry contains public identifiers and metadata only.

## Verification and maintenance

The snapshot date is in `verified_on`. The live check used the publishing bot's `getMe` and `getStickerSet` for every set. It compared the ordered IDs with the publication records and checked titles, dimensions, static type, fallback emoji and repainting. All IDs were distinct across the catalogue. Publication checks also resolved custom emoji IDs and compared downloaded images with source renders. These checks do not certify rendering on every Telegram client.

After an approved change, read the set back, reconcile each position against the approved manifest and confirm the image before assigning its key. Compare the count and all IDs, including unchanged sets, before updating the snapshot. Keep private state outside Git. Preserve existing keys when artwork is unchanged. Update the README summary only if the counts, links or credits change. Reconcile uncertain requests before retrying. A documentation change does not authorize Telegram publication.
