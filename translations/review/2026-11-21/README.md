# 2026-11-21 — v27.1.0 beta 2 texts

Scope: the delta between the app catalogue (`en.json` revision 11, 3,376 entries: 3,289 strings and 87 plurals) and `source/en.json` revision 10: 299 new keys (277 strings, 22 plurals), 10 entries whose English changed, and 5 removed keys (`media.download.choice.selected`, `media.download.choice.unselected`, `media.story.results`, `navigation.appearance.compact_disabled`, `settings.downloads.paths29`). New areas: Media Center (views, item types, viewer, trash, Locked folder, hidden mode), highlight and profile selection downloads, file name labels, conversation notification sounds, typing and online alerts, Quick navigation, exact dates and times with the date format sheet, Disable calls, Blend visits, unlimited pinned chats, comment GIF names, Instagram link handling, the official-source notice and the Analyzer Full-update reminder. Every other entry was left as it was.

The app catalogues `en.json` and `pt-PT.json` move to revision 11 so that a pack revision 10 cached by an earlier build no longer shadows the new bundled text (a cached pack wins when its revision is equal or higher).

Process:
- Lead: delta and per-locale work packages (English, context note, placeholders, the locale's plural categories, the previous translation of revised entries, the catalogue's existing terms that the new text reuses, label pairs that must match or be quoted exactly, literals).
- Translation: the 309 entries for the 43 distinct locales in 11 parallel groups. Identity copies take their base locale's values.
- Independent QA: a separate reviewer per group re-read every entry against English, context and the existing catalogue, with the real widths taken from the app code (below), and fixed wording, terminology, grammar, plural agreement and invented names.
- Lead review: width check of the fixed buttons, catalogue terms for Copy caption, full wording for the two trash buttons.

## Width

Measured in the app code, not estimated:
- Fixed width, one line, 11 sp, five equal buttons: the Media Center selection bar and the viewer bar (`media.viewer.favorite`, `media.center.share`, `media.viewer.export`, `media.viewer.vault`, `media.viewer.delete`, and `media.vault.leave` in the three-button Locked folder bar). All 43 locales are at most 12 Latin characters (6 CJK) there.
- Two-button trash bar (`media.trash.restore`, `media.trash.delete_forever`) and the full-width Copy caption button in the info sheet: full wording. Copy caption uses each catalogue's existing Copy caption action (`text.copy_caption`).
- Single-line chips in a horizontal scroller (views, sort, item types): short, no abbreviations. File name chips shrink their text when long; the English “Carousel number” is already wider than the earlier chips.
- Not width-limited: Quick navigation menu rows, side bar rows, settings rows, sheets, toasts and screen-reader labels (the player icon buttons). The first pass had been given stricter limits and had shortened or renamed some of these; QA restored the full catalogue labels (Ghost Mode, Unsent Messages, MyInsta settings) and the full feature names.

## Terms for the new features

Media Center and Locked folder are rendered as each language names a media centre and Google Photos' Locked Folder. pt-PT keeps the owner's “Ocultos” for the Locked folder.

| locale | Media Center | Locked folder | Quick navigation | Exact dates and times | Conversation sounds | Typing alerts | Online alerts | Disable calls |
|---|---|---|---|---|---|---|---|---|
| en | Media Center | Locked folder | Quick navigation | Exact dates and times | Conversation sounds | Typing alerts | Online alerts | Disable calls |
| af | Mediasentrum | Geslote vouer | Vinnige navigasie | Presiese datums en tye | Gesprekklanke | Tikwaarskuwings | Aanlyn-waarskuwings | Skakel oproepe af |
| ar | مركز الوسائط | المجلد المقفل | التنقل السريع | التواريخ والأوقات الدقيقة | أصوات المحادثات | تنبيهات الكتابة | تنبيهات الاتصال بالإنترنت | تعطيل المكالمات |
| bg | Медиен център | Заключена папка | Бърза навигация | Точни дати и часове | Звуци на разговорите | Известия за писане | Известия при влизане онлайн | Изключване на обажданията |
| bn | মিডিয়া কেন্দ্র | লক করা ফোল্ডার | দ্রুত নেভিগেশন | সঠিক তারিখ ও সময় | কথোপকথনের শব্দ | লেখার সতর্কতা | অনলাইন সতর্কতা | কল বন্ধ করুন |
| cs | Centrum médií | Uzamčená složka | Rychlá navigace | Přesná data a časy | Zvuky konverzací | Upozornění na psaní | Upozornění na stav online | Vypnout hovory |
| da | Mediecenter | Låst mappe | Hurtig navigation | Præcise datoer og tider | Samtalelyde | Skrivenotifikationer | Onlinenotifikationer | Slå opkald fra |
| de | Mediencenter | Gesperrter Ordner | Schnellnavigation | Genaue Daten und Uhrzeiten | Unterhaltungstöne | Tipp-Hinweise | Online-Hinweise | Anrufe deaktivieren |
| el | Κέντρο πολυμέσων | Κλειδωμένος φάκελος | Γρήγορη πλοήγηση | Ακριβείς ημερομηνίες και ώρες | Ήχοι συνομιλιών | Ειδοποιήσεις πληκτρολόγησης | Ειδοποιήσεις σύνδεσης | Απενεργοποίηση κλήσεων |
| es | Centro multimedia | Carpeta bloqueada | Navegación rápida | Fechas y horas exactas | Sonidos de conversaciones | Avisos de escritura | Avisos de conexión | Desactivar llamadas |
| fa | مرکز رسانه | پوشهٔ قفل‌شده | پیمایش سریع | تاریخ و زمان دقیق | صداهای گفتگو | هشدارهای نوشتن | هشدارهای آنلاین‌شدن | غیرفعال‌کردن تماس‌ها |
| fi | Mediakeskus | Lukittu kansio | Pikasiirtyminen | Tarkat päivämäärät ja ajat | Keskustelujen äänet | Kirjoitusilmoitukset | Aktiivisuusilmoitukset | Poista puhelut käytöstä |
| fr | Centre multimédia | Dossier verrouillé | Navigation rapide | Dates et heures exactes | Sons des conversations | Alertes de saisie | Alertes de connexion | Désactiver les appels |
| gu | મીડિયા કેન્દ્ર | લૉક કરેલું ફોલ્ડર | ઝડપી નેવિગેશન | ચોક્કસ તારીખ અને સમય | વાતચીતના અવાજ | ટાઇપિંગ ચેતવણી | ઑનલાઇન ચેતવણી | કૉલ બંધ કરો |
| he | מרכז המדיה | תיקייה נעולה | ניווט מהיר | תאריכים ושעות מדויקים | צלילי שיחות | התראות הקלדה | התראות חיבור | כיבוי שיחות |
| hi | मीडिया केंद्र | लॉक किया गया फ़ोल्डर | त्वरित नेविगेशन | सटीक तारीख और समय | बातचीत के साउंड | टाइपिंग अलर्ट | ऑनलाइन अलर्ट | कॉल बंद करें |
| hr | Medijski centar | Zaključana mapa | Brza navigacija | Točan datum i vrijeme | Zvukovi razgovora | Obavijesti o tipkanju | Obavijesti o dolasku na mrežu | Onemogućiti pozive |
| hu | Médiaközpont | Zárolt mappa | Gyors navigáció | Pontos dátumok és időpontok | Beszélgetések hangjai | Gépelési értesítések | Online értesítések | Hívások kikapcsolása |
| id | Pusat Media | Folder terkunci | Navigasi cepat | Tanggal dan waktu yang tepat | Suara percakapan | Peringatan mengetik | Peringatan online | Nonaktifkan panggilan |
| it | Centro multimediale | Cartella protetta | Navigazione rapida | Date e ore esatte | Suoni delle conversazioni | Avvisi di digitazione | Avvisi di connessione | Disattiva chiamate |
| ja | メディアセンター | ロックされたフォルダー | クイックナビゲーション | 正確な日付と時刻 | 会話ごとの通知音 | 入力中の通知 | オンラインの通知 | 通話を無効にする |
| kn | ಮಾಧ್ಯಮ ಕೇಂದ್ರ | ಲಾಕ್ ಮಾಡಿದ ಫೋಲ್ಡರ್ | ತ್ವರಿತ ನ್ಯಾವಿಗೇಶನ್ | ನಿಖರ ದಿನಾಂಕ ಮತ್ತು ಸಮಯ | ಸಂಭಾಷಣೆ ಧ್ವನಿಗಳು | ಟೈಪಿಂಗ್ ಎಚ್ಚರಿಕೆಗಳು | ಆನ್‌ಲೈನ್ ಎಚ್ಚರಿಕೆಗಳು | ಕರೆಗಳನ್ನು ಆಫ್ ಮಾಡಿ |
| ko | 미디어 센터 | 잠긴 폴더 | 빠른 탐색 | 정확한 날짜와 시간 | 대화 알림 소리 | 입력 중 알림 | 온라인 알림 | 통화 끄기 |
| mr | मीडिया केंद्र | लॉक केलेला फोल्डर | जलद नेव्हिगेशन | अचूक तारीख आणि वेळ | संभाषणांचे आवाज | टायपिंग सूचना | ऑनलाइन सूचना | कॉल बंद करा |
| ms | Pusat Media | Folder berkunci | Navigasi pantas | Tarikh dan masa tepat | Bunyi perbualan | Makluman menaip | Makluman dalam talian | Lumpuhkan panggilan |
| nb | Mediesenter | Låst mappe | Hurtignavigering | Nøyaktige datoer og tider | Samtalelyder | Skrivevarsler | Onlinevarsler | Slå av anrop |
| nl | Mediacentrum | Vergrendelde map | Snelle navigatie | Exacte datums en tijden | Gespreksgeluiden | Typmeldingen | Online-meldingen | Bellen uitschakelen |
| pl | Centrum multimediów | Folder zablokowany | Szybka nawigacja | Dokładne daty i godziny | Dźwięki rozmów | Alerty o pisaniu | Alerty o aktywności | Wyłącz połączenia |
| pt-BR | Central de mídia | Pasta trancada | Navegação rápida | Datas e horários exatos | Sons das conversas | Alertas de digitação | Alertas de status online | Desativar chamadas |
| pt-PT | Media Center | Ocultos | Navegação rápida | Datas e horas exatas | Sons das conversas | Alertas de escrita | Alertas online | Desativar chamadas |
| ro | Centrul media | Dosar blocat | Navigare rapidă | Date și ore exacte | Sunetele conversațiilor | Alerte de tastare | Alerte de conectare | Dezactivează apelurile |
| ru | Медиацентр | Личная папка | Быстрая навигация | Точные дата и время | Звуки чатов | Оповещения о наборе | Оповещения о входе в сеть | Отключить звонки |
| sk | Centrum médií | Uzamknutý priečinok | Rýchla navigácia | Presné dátumy a časy | Zvuky konverzácií | Upozornenia na písanie | Upozornenia na stav online | Vypnúť hovory |
| sr | Медијски центар | Закључан фолдер | Брза навигација | Тачан датум и време | Звуци разговора | Обавештења о куцању | Обавештења о доласку на мрежу | Онемогући позиве |
| sv | Mediecenter | Låst mapp | Snabbnavigering | Exakta datum och tider | Konversationsljud | Skrivaviseringar | Onlineaviseringar | Stäng av samtal |
| ta | மீடியா மையம் | பூட்டிய கோப்புறை | விரைவு வழிசெலுத்தல் | துல்லியமான தேதிகளும் நேரங்களும் | உரையாடல் ஒலிகள் | தட்டச்சு அறிவிப்புகள் | ஆன்லைன் அறிவிப்புகள் | அழைப்புகளை முடக்கு |
| te | మీడియా కేంద్రం | లాక్ చేసిన ఫోల్డర్ | త్వరిత నావిగేషన్ | ఖచ్చిత తేదీలు, సమయాలు | సంభాషణ సౌండ్‌లు | టైపింగ్ అలర్ట్‌లు | ఆన్‌లైన్ అలర్ట్‌లు | కాల్‌లను ఆఫ్ చేయండి |
| th | ศูนย์สื่อ | โฟลเดอร์ที่ล็อก | การนำทางด่วน | วันที่และเวลาแบบเจาะจง | เสียงการสนทนา | แจ้งเตือนการพิมพ์ | แจ้งเตือนการออนไลน์ | ปิดการโทร |
| tl | Sentro ng media | Naka-lock na folder | Mabilis na nabigasyon | Eksaktong petsa at oras | Tunog ng pag-uusap | Alerto sa pagta-type | Alerto sa pag-online | I-off ang mga tawag |
| tr | Medya Merkezi | Kilitli Klasör | Hızlı gezinme | Kesin tarih ve saatler | Sohbet sesleri | Yazma uyarıları | Çevrimiçi uyarıları | Aramaları kapat |
| uk | Медіацентр | Заблокована папка | Швидка навігація | Точні дати й час | Звуки розмов | Сповіщення про набір | Сповіщення про появу в мережі | Вимкнути дзвінки |
| vi | Trung tâm đa phương tiện | Thư mục khóa | Điều hướng nhanh | Ngày giờ chính xác | Âm báo trò chuyện | Báo đang nhập | Báo trực tuyến | Tắt cuộc gọi |
| zh-CN | 媒体中心 | 锁定的文件夹 | 快速导航 | 精确日期和时间 | 对话提示音 | 输入提醒 | 上线提醒 | 停用通话 |
| zh-HK | 媒體中心 | 已上鎖的資料夾 | 快速導覽 | 精確日期和時間 | 對話音效 | 輸入提醒 | 上線提醒 | 停用通話 |
| zh-TW | 媒體中心 | 已上鎖的資料夾 | 快速導覽 | 精確日期和時間 | 對話音效 | 輸入提醒 | 上線提醒 | 停用通話 |

## Checks

`tools/Translations.ps1 -Command validate` passed 50/50 at 3,376/3,376 entries. A separate script confirmed for all 50 files: valid JSON and header, key set and order equal to `en.json`, identical named placeholders per entry, plural categories as each catalogue already uses them, line-break counts equal to English, no literal backslash-n, identity copies equal to their base, every translation outside the delta unchanged, label pairs equal (Typing alerts, Online alerts, Conversation sounds, Media Center, Locked folder, Date format), quoted labels present in the help texts that name them (Notification sound, the two highlight actions, Exact dates and times), and `en`, `pt-PT` and `context.json` byte-equal to the app. Revisions: locales 8, en/pt-PT 11. Packs and `index.json` prepared with `prepare` (defaults unchanged); every index entry matches its file's size, SHA-256 and source.

Not checked: rendering on a phone in each language (UI fit unverified on device). Android's own names for “Open supported links” and “Open by default” were matched against AOSP Settings translations for nb, sv, fi, hu, hi, mr, gu, bn, kn, ta and te; the other locales use the reviewers' wording. Reviewers looked up Google Photos' Locked Folder name (help pages, guides and articles) for it, es, pt-BR, cs, sk, hr, sr, bg, ru, ja and zh-TW; the others are natural renderings, unverified. Native-speaker review remains pending, as for earlier rounds.
