# 2026-11-27 — fixed-width slot limits

Companion to the glossary's [Fixed-width labels](../../TRANSLATION_GLOSSARY.md#fixed-width-labels) section. A tester's Turkish screenshot (Navigation editor, placement segments) showed the selected “Gezinme çubuğu” segment pushed below its outline. The cause was in the app (a segment whose text sits at the edge of its width is shifted down by baseline alignment; fixed in the app), but it showed that translators had no measured limits for slots that cannot grow.

Since this round, 67 keys carry `maxLength` (and 31 of them `maxLines` 2) in `context.json`, measured from the layout code on a 360 dp phone, and `Translations.ps1 -Command validate` / `prepare` reject a value that does not fit. Calibration: on the tester's own screenshot (1080 px wide, density 3.0, so a 360 dp screen) the 14 sp labels “Araç çubuğu” and “Gezinme çubuğu” measure about 85 % of their Arial width; the validator counts 0.5 em per unit, the catalogues' Arial average, which leaves about 15 % margin.

Machine translation, not reviewed by native speakers. Shortened to fit (old → new, measured width, limit):

| Locale | Key | Before | After | Width | Limit (units × lines) |
|---|---|---|---|---|---|
| af | `fonts.story_emoji_follow` | Dieselfde as die toepassing | Soos die toepassing | 25.5 → 18.0 | 13 × 2 |
| ar | `fonts.story_emoji_default` | إعداد Instagram الافتراضي | افتراضي Instagram | 24.0 → 16.5 | 13 × 2 |
| bg | `fonts.story_emoji_follow` | Като в приложението | Като в апликацията | 19.7 → 18.6 | 13 × 2 |
| bg | `fonts.story_emoji_default` | По подразбиране в Instagram | Като в Instagram | 27.0 → 15.5 | 13 × 2 |
| fil-PH | `settings.like_animation.mystery_hearts` | Mga misteryosong puso | Misteryosong puso | 20.0 → 16.5 | 15 × 2 |
| fil-PH | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Nakataas na hinlalaki | MyInsta · Hinlalaki | 29.0 → 18.0 | 15 × 2 |
| fr | `settings.like_animation.myinsta_clap` | MyInsta · Applaudissements | MyInsta · Bravo | 25.0 → 14.0 | 15 × 2 |
| gu | `analyzer.result.wait_day` | 24 કલાક | 24 ક | 7.3 → 3.7 | 7 × 1 |
| gu | `analyzer.result.wait_two_days` | 48 કલાક | 48 ક | 7.3 → 3.7 | 7 × 1 |
| hi | `analyzer.result.wait_none` | कोई नहीं | शून्य | 7.7 → 3.6 | 7 × 1 |
| hu | `fonts.story_emoji_follow` | Ugyanaz, mint az alkalmazásban | Mint az alkalmazás | 28.5 → 17.0 | 13 × 2 |
| hu | `fonts.story_emoji_default` | Instagram alapértelmezése | Instagram alap | 24.5 → 13.5 | 13 × 2 |
| hu | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Hüvelykujj felfelé | MyInsta · Hüvelykujj fel | 26.5 → 22.5 | 15 × 2 |
| kn | `fonts.story_emoji_default` | Instagram ಪೂರ್ವನಿಯೋಜಿತ | Instagram ಡೀಫಾಲ್ಟ್ | 23.0 → 18.5 | 13 × 2 |
| kn | `history.source.chat` | ಚಾಟ್‌ನಲ್ಲಿ ಕಳುಹಿಸಿದ್ದು | ಚಾಟ್‌ನಲ್ಲಿ ಬಂದದ್ದು | 21.5 → 18.5 | 20 × 1 |
| kn | `history.tab.profiles` | ಪ್ರೊಫೈಲ್‌ಗಳು | ಪ್ರೊಫೈಲ್ | 13.5 → 9.0 | 13 × 1 |
| pt-PT | `history.source.chat` | Enviado numa conversa | Numa conversa | 20.0 → 12.5 | 20 × 1 |
| ru | `settings.like_animation.myinsta_neon` | MyInsta · Неоновое сердце | MyInsta · Неон | 24.9 → 13.4 | 15 × 2 |
| ru | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Большой палец вверх | MyInsta · Палец вверх | 28.7 → 20.5 | 15 × 2 |
| sr-Cyrl-RS | `fonts.story_emoji_default` | Подразумевано у Instagram-у | Као у Instagram-у | 27.5 → 16.5 | 13 × 2 |
| sr | `fonts.story_emoji_default` | Подразумевано у Instagram-у | Као у Instagram-у | 27.5 → 16.5 | 13 × 2 |
| ta | `fonts.story_emoji_default` | Instagram இயல்புநிலை | Instagram இயல்பு | 23.0 → 17.0 | 13 × 2 |
| ta | `settings.like_animation.myinsta_thumbs_up` | MyInsta · கட்டைவிரல் உயர்த்தல் | MyInsta · கட்டைவிரல் | 30.5 → 21.0 | 15 × 2 |
| ta | `history.tab.profiles` | சுயவிவரங்கள் | சுயவிவரம் | 15.0 → 12.0 | 13 × 1 |
| te | `analyzer.result.wait_none` | ఏదీ లేదు | లేదు | 8.0 → 4.5 | 7 × 1 |
| tl | `settings.like_animation.mystery_hearts` | Mga misteryosong puso | Misteryosong puso | 20.0 → 16.5 | 15 × 2 |
| tl | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Nakataas na hinlalaki | MyInsta · Hinlalaki | 29.0 → 18.0 | 15 × 2 |
| tr | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Başparmak yukarı | MyInsta · Başparmak | 24.5 → 18.0 | 15 × 2 |
| tr | `navigation.layout.zones.navbar` | Gezinme çubuğu | Gezinme | 13.5 → 7.0 | 20 × 1 |
| uk | `fonts.story_emoji_default` | За замовчуванням в Instagram | Типово в Instagram | 28.1 → 17.7 | 13 × 2 |
| uk | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Великий палець угору | MyInsta · Палець угору | 29.8 → 21.6 | 15 × 2 |

Uncertain choices, to confirm: hi “शून्य” (“zero”) for None because “कोई नहीं” does not fit the 42 dp pill; gu “24 ક” follows the narrow hour unit; kn and ta use the singular for the Profiles tab; kn “ಡೀಫಾಲ್ಟ್” and ta “இயல்பு” for “default”; bg “апликацията” instead of “приложението”; sr “Као у Instagram-у” and bg/af “like the app” phrasing; fr “Bravo”, tr “Başparmak”, fil “Hinlalaki” and ru “Неон” are shorter names of the same animation. Shortenings that fit once each capacity was rounded to the nearest unit rather than down were reverted (el Share, uk Lock, ta and fi and kn and da labels).

File name format chips: on a 360 dp phone they were too narrow even for English with the “1 · ” order prefix (“1 · Carousel number”). The app now lets a chip wrap to two lines (rows stay the same height), and the 10 token keys carry 15 × 2 lines; every locale fits, so no chip label was abbreviated.

Media Center type pills: the grid now shows every item's source in the 16-unit corner pill that Story and Highlight already had (the pill gives way to a carousel count or the selection mark, and ellipsizes there). The six other `media.center.type.*` keys carry 16 × 1. Daniel asked for a one-word tag, so `media.center.type.profile` (“Profile photo”) is now each locale's own word for Profile, taken from `history.kind.profile` (pt-PT “Perfil”); ja keeps the full “プロフィール” instead of the History tab's “プロフ”, and zh keeps “头像/頭像”, already one word. ar “ملف شخصي” and vi “Hồ sơ” stay two words: those languages have no one-word form. Highlight keeps Instagram's own terms (fr “À la une”, it “In evidenza”, tr “Öne çıkan”).
