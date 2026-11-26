# 2026-11-26 — v27.1.0 beta 5 texts

Scope: the delta between the app catalogue (`en.json` revision 17) and `source/en.json` revision 16: 20 new strings and 6 strings whose English changed. No plurals. The new texts cover Instants "Preview before sending" (Discard, preview failure, video audience), Accurate active status, the Clock choices and "Time only in the last 24 hours" of the date format sheet, the DATE AND TIME section of Appearance, Media Center by account, the Analyzer reminder for another account, the History "Yours" label, and Unsent for other accounts in this app. The reworded ones are the collection picker help, the exact date summary and help, the Appearance and Stories summaries and the APPEARANCE section header (formerly TIME & APPEARANCE). The 43 distinct locales move to revision 14; identity copies take their base locale's values. `en`, `pt-PT` and `context` are synced from the app (revisions 17, 18).

Process: per-locale work packages (English, previous English and previous translation for reworded keys, owner's pt-PT, context, the catalogue's existing terms for Send Instant, Cancel, Delete, Exact dates and times, Seen, Appearance, Stories, Media Center, Analyzer and the existing date-format options), machine translation in 7 parallel groups, mechanical checks (keys, `@{username}`, line breaks, quoted labels, section header equal to the Appearance title), then one independent reviewer over the whole delta. Its corrections were applied before merging; `Translations.ps1 validate` reports 100% coverage for every file.

## Decisions

- `settings.instants_capture_preview.summary` quotes the real button labels: the catalogue's `media.instant.send` (Send Instant) and the new `media.instant.discard`.
- `settings.unsent_other_accounts.summary`: the second sentence means that an account that is not open receives only a notification, without the media. In 23 locales the first draft attached "only" to the recipient ("Instagram notifies only accounts that are not open"); those were rewritten so that "only" restricts the notification.
- `history.source.own_post` / `own_reel` ("Yours") is one short independent word in a narrow grid cell; it is inflected for post and Reel where the language does (Portuguese Tua/Teu, it Tuo/Tuo, pl Twój/Twoja, de Eigener/Eigenes, bg/ru/sr/hr feminine/masculine). Bare determiners were replaced by independent forms: fr "À toi", nl "Van jou", tr "Sizinki", fa "مال شما".
- Off:/On: in `settings.media_center_by_account.summary` follows the catalogue's other switch summaries (de Aus/An, ms Mati/Hidup, th เมื่อปิด/เมื่อเปิด, zh 关闭时/开启时 and 關閉時/開啟時).
- "Active now" reuses each catalogue's existing wording from `settings.exact_active_time.summary`.
- Section headers follow each catalogue's style (upper case where the script has case; el without accents, as in ΙΣΤΟΡΙΕΣ).

## Open for native speakers

- Width of "Yours" in the three-column History Reels grid for el "Δική σας", id/ms "Milik Anda/anda", vi "Của bạn" (not measured on a device).
- New Discard verbs, especially ar "تجاهل", he "השלכה", fa "دور انداختن", ru "Удалить".
- Naturalness of the Indic locales (bn, gu, kn, mr, ta, te) was not judged by the reviewer; only structure and terms were checked.
- ja: whether Instagram's Japanese "Active now" is the catalogue's 「アクティブ」.
