# 2026-11-27 — fixed-width slot limits

Companion to the glossary's [Fixed-width labels](../../TRANSLATION_GLOSSARY.md#fixed-width-labels) section. A tester's Turkish screenshot (Navigation editor, placement segments) showed the selected “Gezinme çubuğu” segment pushed below its outline. The cause was in the app (a segment whose text sits at the edge of its width is shifted down by baseline alignment; fixed in the app), but it showed that translators had no measured limits for slots that cannot grow.

Since this round, 57 keys carry `maxLength` (and 21 of them `maxLines` 2) in `context.json`, measured from the layout code on a 360 dp phone, and `Translations.ps1 -Command validate` / `prepare` reject a value that does not fit. Calibration: on the tester's own screenshot (1080 px wide, density 3.0, so a 360 dp screen) the 14 sp labels “Araç çubuğu” and “Gezinme çubuğu” measure about 85 % of their Arial width; the validator counts 0.5 em per unit, the catalogues' Arial average, which leaves about 15 % margin.

Machine translation, not reviewed by native speakers. Shortened to fit (old → new, measured width, limit):

| Locale | Key | Before | After | Width | Limit |
|---|---|---|---|---|---|
| tr | `navigation.layout.zones.navbar` | Gezinme çubuğu | Gezinme | 13.5 → 7 | 20 (short form, like fr “Navigation”) |
| pt-PT | `history.source.chat` | Enviado numa conversa | Numa conversa | 20 → 13 | 19 |
| gu | `analyzer.result.wait_day` | 24 કલાક | 24 ક | 7.3 → 3.7 | 7 × 1 |
| gu | `analyzer.result.wait_two_days` | 48 કલાક | 48 ક | 7.3 → 3.7 | 7 × 1 |
| hi | `analyzer.result.wait_none` | कोई नहीं | शून्य | 7.7 → 3.6 | 7 × 1 |
| te | `analyzer.result.wait_none` | ఏదీ లేదు | లేదు | 8.0 → 4.5 | 7 × 1 |
| ar | `fonts.story_emoji_default` | إعداد Instagram الافتراضي | افتراضي Instagram | 24.0 → 16.5 | 14 × 2 |
| bg | `fonts.story_emoji_default` | По подразбиране в Instagram | Като в Instagram | 27.0 → 15.5 | 14 × 2 |
| hu | `fonts.story_emoji_default` | Instagram alapértelmezése | Instagram alap | 24.5 → 13.5 | 14 × 2 |
| uk | `fonts.story_emoji_default` | За замовчуванням в Instagram | Типово в Instagram | 28.1 → 17.7 | 14 × 2 |
| hu | `fonts.story_emoji_follow` | Ugyanaz, mint az alkalmazásban | Mint az alkalmazás | 28.5 → 17.0 | 14 × 2 |
| kn | `history.source.chat` | ಚಾಟ್‌ನಲ್ಲಿ ಕಳುಹಿಸಿದ್ದು | ಚಾಟ್‌ನಲ್ಲಿ ಬಂದದ್ದು | 21.5 → 18.5 | 19 × 1 |
| ta | `history.source.chat` | அரட்டையில் வந்தது | அரட்டை வழி | 20.0 → 12.5 | 19 × 1 |
| kn | `history.tab.profiles` | ಪ್ರೊಫೈಲ್‌ಗಳು | ಪ್ರೊಫೈಲ್ | 13.5 → 9.0 | 12 × 1 |
| ta | `history.tab.profiles` | சுயவிவரங்கள் | சுயவிவரம் | 15.0 → 12.0 | 12 × 1 |
| el | `media.center.share` | Κοινοποίηση | Κοινή χρήση | 12.1 → 11.5 | 12 × 1 |
| uk | `media.viewer.vault` | Заблокувати | Блокувати | 12.1 → 9.9 | 12 × 1 |
| ta | `settings.like_animation.custom` | இறக்குமதி செய்யப்பட்டது | இறக்குமதி | 27.5 → 12.0 | 14 × 2 |
| fil-PH | `settings.like_animation.mystery_hearts` | Mga misteryosong puso | Misteryosong puso | 20.0 → 16.5 | 14 × 2 |
| tl | `settings.like_animation.mystery_hearts` | Mga misteryosong puso | Misteryosong puso | 20.0 → 16.5 | 14 × 2 |
| fr | `settings.like_animation.myinsta_clap` | MyInsta · Applaudissements | MyInsta · Bravo | 25.0 → 14.0 | 14 × 2 |
| ru | `settings.like_animation.myinsta_neon` | MyInsta · Неоновое сердце | MyInsta · Неон | 24.9 → 13.4 | 14 × 2 |
| fi | `settings.like_animation.myinsta_shatter` | MyInsta · Sirpaloituminen | MyInsta · Särkyminen | 24.0 → 19.0 | 14 × 2 |
| kn | `settings.like_animation.myinsta_shatter` | MyInsta · ಚೂರಾಗುವುದು | MyInsta · ಚೂರು | 24.0 → 15.0 | 14 × 2 |
| da | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Tommelfinger op | MyInsta · Tommel op | 23.5 → 17.5 | 14 × 2 |
| fil-PH | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Nakataas na hinlalaki | MyInsta · Hinlalaki | 29.0 → 18.0 | 14 × 2 |
| tl | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Nakataas na hinlalaki | MyInsta · Hinlalaki | 29.0 → 18.0 | 14 × 2 |
| hu | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Hüvelykujj felfelé | MyInsta · Hüvelykujj fel | 26.5 → 22.5 | 14 × 2 |
| ru | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Большой палец вверх | MyInsta · Палец вверх | 28.7 → 20.5 | 14 × 2 |
| ta | `settings.like_animation.myinsta_thumbs_up` | MyInsta · கட்டைவிரல் உயர்த்தல் | MyInsta · கட்டைவிரல் | 30.5 → 21.0 | 14 × 2 |
| tr | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Başparmak yukarı | MyInsta · Başparmak | 24.5 → 18.0 | 14 × 2 |
| uk | `settings.like_animation.myinsta_thumbs_up` | MyInsta · Великий палець угору | MyInsta · Палець угору | 29.8 → 21.6 | 14 × 2 |

Uncertain choices: hi “शून्य” (“zero”) for None because “कोई नहीं” does not fit the 42 dp pill; gu “24 ક” follows the narrow hour unit; ta “அரட்டை வழி” (“via chat”); kn and ta use the singular for the Profiles tab; fr “Bravo”, tr “Başparmak”, fil “Hinlalaki” and fi “Särkyminen” are shorter names of the same animation.

Not limited yet: the file name format chips (Settings › download file name). On a 360 dp phone they are too narrow even for English with the “1 · ” order prefix (“1 · Carousel number”), so their layout is under review rather than 77 labels being abbreviated.
