# Overlay languages for VODKA 0.7.7

Open F10, choose Picture, then Language. Press Enter, use Left or Right and confirm with Enter. Auto uses the Windows UI language. A saved choice goes in the picture section of settings.ini. LARP_LANGUAGE overrides the choice. LARP_GAME_LANGUAGE remains independent.

## Scope

This prototype builds on CUWF's [PR #3875](https://github.com/skuza-oss/vodka/pull/3875) at cf5e905. Its history includes the original two commits. The author credits larpcitybackup/larp for the catalogs and generator, and [#1641](https://github.com/skuza-oss/vodka/pull/1641) and VGLALALA/vodka-rdna #77 for Chinese text and glyph work. Russian presentation and runtime feedback come from [#3568](https://github.com/skuza-oss/vodka/pull/3568) at 52b7ecd. This extension was prepared with OpenAI Codex.

The 11 catalogs serve F10, startup progress, common F9 metrics and alert text. Russian retains additional runtime feedback. Some generated diagnostics, including non-Russian limiter recommendations and memory pressure messages, can still appear in English. The launcher, game dialogue, subtitles and external mods have separate language settings. Native review of the inherited machine translations is outstanding.

## Review checklist

- Run cargo test --locked -p larp-core --lib i18n and cargo test --locked -p larp-hle --test overlay_language.
- Switch between English, Russian, Simplified Chinese and Traditional Chinese. Check the first and last item of each F10 tab, F9 in both modes, compilation progress and frame generation feedback.
- Verify bracket spacing, long descriptions and right-aligned metrics at small resolutions. Check the saved choice after a restart and confirm that gameplay language is unchanged.
- Verify catalog provenance with the contributors before redistribution. Keep keys, placeholders and internal setting values stable across locales.
