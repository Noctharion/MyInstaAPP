# 2026-11-22 — v27.1.0 beta 4 texts

Scope: the delta between the app catalogue (`en.json` revision 13) and `source/en.json` revision 12: 42 new keys (39 strings, 3 plurals) for Download to collection (collection picker, manager, edit and delete sheets, private collections, creator auto-sort rules and the two settings rows). No English text changed and no key was removed. The 43 distinct locales move to revision 10; identity copies take their base locale's values. The app catalogues move to revision 13 so that a cached revision 12 pack does not hide the new bundled text.

Process: per-locale work packages (English, owner's pt-PT, context, placeholders, plural categories, the catalogue's existing terms for Media Center, Trash, Download, creator and the common buttons), translation in 6 parallel groups, then an independent reviewer per group who re-read every entry against English, context and the existing catalogue.

## Decisions

- "Collection" is a named download folder of the person's own. One word per locale, used in all 42 entries.
- Where the natural word already names something else in the catalogue, a loanword or another word was chosen: el "άλμπουμ" (συλλογή is the phone gallery), gu/mr/kn "કલેક્શન / कलेक्शन / ಕಲೆಕ್ಷನ್" (the native word is storage or the Unsent archive). zh-CN/zh-HK/zh-TW use 合集, because 收藏 is Instagram's Save.
- "Remove" (a creator link) uses the catalogue's own remove verb where it has one (`media.center.remove`): fr Retirer, es Quitar, ru Убрать, uk Прибрати, ko 제거, bn সরান. Otherwise the catalogue's Remove equals its Delete.
- `rule_moves` refers to the creator's account ("Account @{user}", honorific plural in Indic locales), so no gender is assumed.
- `{name}` never takes a case suffix: it follows the word for collection, quoted where the catalogue quotes names.
- None of these keys sits in a fixed-width slot; buttons were kept short.

## Open for native speakers

- zh-TW 合集 is understandable but slightly Mainland in feel.
- ar مجموعة also means "group" elsewhere in the catalogue (Instagram's own Arabic word for collections).
- New "file manager" terms in ar, fa, he, tr, id, ms, tl, vi, th, ja, ko and zh.
