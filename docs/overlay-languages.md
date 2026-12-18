# Overlay languages for VODKA 0.7.7

Open F10, choose Picture, then Language. Press Enter, use Left or Right and confirm with Enter. Auto uses the Windows UI language. A saved choice goes in the picture section of settings.ini. LARP_LANGUAGE overrides the choice. LARP_GAME_LANGUAGE remains independent.

## Scope

This prototype builds on CUWF's [PR #3875](https://github.com/skuza-oss/vodka/pull/3875) at cf5e905. Its history includes the original two commits. The author credits larpcitybackup/larp for the catalogs and generator, and [#1641](https://github.com/skuza-oss/vodka/pull/1641) and VGLALALA/vodka-rdna #77 for Chinese text and glyph work. Russian presentation and runtime feedback come from [#3568](https://github.com/skuza-oss/vodka/pull/3568) at 52b7ecd. This extension was prepared with OpenAI Codex.

The 11 catalogs serve F10, startup progress, common F9 metrics and alert text. Russian retains additional runtime feedback. Driver replies and some diagnostic text can still appear in English. The launcher, game dialogue, subtitles and external mods have separate language settings. Native review of the inherited machine translations is outstanding.

## Review checklist

- Run cargo test --locked -p larp-core --lib i18n and cargo test --locked -p larp-hle --test overlay_language.
- Switch between English, Russian, Simplified Chinese and Traditional Chinese. Check the first and last item of each F10 tab, F9 in both modes, compilation progress and frame generation feedback.
- Verify bracket spacing, long descriptions and right-aligned metrics at small resolutions. Check the saved choice after a restart and confirm that gameplay language is unchanged.
- Verify catalog provenance with the contributors before redistribution. Keep keys, placeholders and internal setting values stable across locales.

## Pixel fonts

Latin and Cyrillic use the overlay bitmap grid. Chinese menu text uses a subset of [GNU Unifont 16.0.04](https://unifoundry.com/pub/unifont/unifont-16.0.04/font-builds/unifont-16.0.04.hex.gz). Keep overlay-cjk-OFL.txt with distributions. External characters can use the Windows fallback.

To regenerate overlay-cjk.bin, run the following Python from the repository root with the linked archive saved as unifont-16.0.04.hex.gz. Run the chinese_catalogs_use_pixel_glyphs test after changing either catalog.

~~~python
import gzip
from pathlib import Path

with gzip.open("unifont-16.0.04.hex.gz", "rt") as source:
    font = dict(line.strip().split(":") for line in source)
chars = {c for tag in ("zh-CN", "zh-TW")
         for c in Path(f"locales/{tag}.json").read_text(encoding="utf8") if not c.isascii()}
data = bytearray()
for c in sorted(chars):
    bits = bytes.fromhex(font[f"{ord(c):04X}"])
    if len(bits) == 16:
        bits = b"".join(bytes([0, row]) for row in bits)
    assert len(bits) == 32 and any(bits)
    data.extend(ord(c).to_bytes(2, "big") + bits)
Path("crates/larp-gpu/src/overlay/overlay-cjk.bin").write_bytes(data)
~~~
