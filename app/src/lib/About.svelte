<script lang="ts">
  // Trang Giới thiệu / Giấy phép (UC-U37): ghi công, cơ sở của từng loại thông tin, nguồn dữ liệu, giấy phép.
  // Văn bản dài nên để ở đây (song ngữ) thay vì i18n.svelte.ts. Đường dẫn chỉ hiện dạng chữ (app không mở mạng).
  import { APP_NAME, t, ui } from "./i18n.svelte";
  import type { DbStatus, Source } from "./types";
  import Badge from "./Badge.svelte";
  import { APP_STORE_URL, PLAY_STORE_URL, DESKTOP_DOWNLOAD, MAC_DOWNLOAD, DESKTOP_RELEASES, DMG_SIZE, IS_ANDROID, IS_IOS, IS_NATIVE, IS_WEB, SETUP_SIZE, SITE_HOME, devicePlatform, openExternalUrl } from "./platform";
  import Icon from "./Icon.svelte";

  let { sources, status, logo }: { sources: Source[]; status: DbStatus; logo: string } = $props();

  const AUTHOR_EN = "Le Nguyen Nhu Anh";
  const AUTHOR_VI = "Lê Nguyễn Như Anh";
  const CONTACT = "https://edtechcorner.com/contact";
  const YEAR = "2026";
  // nhóm và ô của máy đang dùng đứng đầu, có nhãn "Máy của bạn" (UC-W16, thay cách trình bày của UC-W09/UC-I13/UC-A13):
  // Android → Google Play, iPhone/iPad → App Store, Mac → .dmg, Windows → .exe
  const plat = devicePlatform();
  const onMac = plat === "mac";
  const onIos = plat === "ios";
  const onAndroid = plat === "android";
  const onWinOnly = plat === "windows"; // máy khác (Linux…) không gắn nhãn "Máy của bạn" (UC-W16)
  const mobileFirst = onIos || onAndroid;
  // QR để quét bằng điện thoại chỉ hiện trên máy tính (UC-W16); màn hẹp còn ẩn thêm bằng CSS
  const SHOW_QR = !mobileFirst;

  type Card = { id: string; title: string; body: string[]; from: string };
  const C = {
    en: {
      tagline: "English–English · English–Vietnamese · Vietnamese–English",
      intro:
        "An offline learner's dictionary for Vietnamese learners and teachers of English. The page layout follows modern advanced learner's dictionaries, but all of the content comes from open data or was newly written for this dictionary and labelled AI.",
      appVer: "App version",
      dataVer: "Data version",
      built: "built",
      nav: ["Credits", "How the content is made", "Data sources", "Licence"],
      dl: {
        nav: "Apps",
        title: "Apps for Windows, macOS, iPhone, iPad and Android (work offline)",
        lead: "Look words up without an Internet connection. The apps have every feature of this web version with the dictionary data built in, and they have no Google Analytics. Free, no ads, no account.",
        mobile: "Phones and tablets",
        desktop: "Computers",
        yours: "Your device",
        scan: "Scan with your phone",
        ios: "iPhone and iPad",
        iosMeta: "iOS and iPadOS 15 or later",
        iosText: "History and word lists stay on your device; make a backup file in Settings.",
        iosAlt: "Download on the App Store",
        and: "Android",
        andMeta: "Android 7.0 or later · phones and tablets",
        andText: "Read-aloud uses the text-to-speech voices on your phone. History and word lists stay on your device; make a backup file in Settings.",
        andAlt: "Get it on Google Play",
        win: "Windows",
        winBtn: "Download for Windows",
        winMeta: "Windows 10/11, 64-bit · about {size}",
        winFile: "On the download page, choose the file ending in _x64-setup.exe. Installs for your user account, no administrator rights needed.",
        winHow: "How to install · if Windows blocks it",
        winSteps: "Run the file → Next → Install. The installer includes WebView2, so it also installs offline. Installing a new version over the old one keeps your history and word lists. Uninstall from Settings › Apps.",
        winNote: "The installer is not code-signed yet, so Windows may show \"Windows protected your PC\". Click **More info**, then **Run anyway**.",
        mac: "macOS",
        macBtn: "Download for macOS",
        macMeta: "macOS 10.13 or later · Apple silicon and Intel · about {size}",
        macFile: "On the download page, choose the file ending in _universal.dmg.",
        macHow: "How to install · if macOS blocks it",
        macSteps: "Open the .dmg → drag EC Advanced Learners’ Dictionary into Applications. Read-aloud uses the voices installed on your Mac. Uninstall: drag the app to the Trash.",
        macNote: "The app is not signed with an Apple Developer ID yet, so macOS blocks it the first time. Click **Done**, open **System Settings › Privacy & Security**, scroll down and click **Open Anyway**. You only need to do this once.",
        macDamaged: "If macOS says the app \"is damaged and can't be opened\", run this in Terminal, then open the app again:",
        notes: "Release notes, SHA-256 checksums and earlier versions",
        tm: "Apple, the Apple logo, iPhone and iPad are trademarks of Apple Inc., registered in the U.S. and other countries. App Store is a service mark of Apple Inc. Google Play and the Google Play logo are trademarks of Google LLC.",
      },
      creditsTitle: "Credits",
      createdBy: "Created by",
      author: AUTHOR_EN,
      contactTitle: "Contact the author (opens in your web browser)",
      authorRole: "Founder, Edtech Corner · concept, editorial direction and design",
      thanksTitle: "With thanks to",
      thanks: [
        "the contributors to Wiktionary (English and Vietnamese editions);",
        "Tatu Ylonen and the Wiktextract / kaikki.org project;",
        "the Open English WordNet team;",
        "Tono Laboratory, Tokyo University of Foreign Studies (CEFR-J), and Octanove Labs;",
        "the contributors to Tatoeba;",
        "the contributors to English and Simple English Wikipedia;",
        "skywind3000 (ECDICT).",
      ],
      toolsTitle: "AI tools",
      tools:
        "The learner layer was drafted by Google Gemini 3.8 Flash. The software was built with the help of Claude (Anthropic).",
      glance: "At a glance",
      glanceItems: [
        ["headwords", "English headwords"],
        ["entries", "entries (word + part of speech)"],
        ["entries_ai", "entries with an AI learner layer"],
        ["vi_headwords", "Vietnamese headwords"],
      ],
      howTitle: "How the content is made",
      howIntro:
        "Each kind of information has its own basis. Content marked AI was generated by a model and checked automatically, not by a human editor.",
      from: "Source",
      cards: [
        {
          id: "words",
          title: "Word list and frequency",
          body: [
            "Headwords, phrasal verbs and idioms come from English Wiktionary.",
            "Words are ranked by frequency using the British National Corpus (BNC) and COCA ranks in ECDICT; the better of the two ranks is used.",
            "The 20,000 most frequent words form the core set that gets the full learner treatment. The Top 3000 and Top 5000 badges come from the same ranking. They are not the Oxford 3000/5000 lists.",
          ],
          from: "Wiktionary · ECDICT (BNC/COCA ranks)",
        },
        {
          id: "defs",
          title: "Definitions",
          body: [
            "Learner layer (core words): new definitions in simple English, plus guidewords, grammar codes and register labels. They were drafted by AI from the Wiktionary senses. The AI was told to keep only the senses learners need, put the most common senses first, and never copy wording from commercial dictionaries. Marked AI.",
            "Full layer: every Wiktionary sense, unchanged. AI content never replaces it; you can switch between the two layers.",
          ],
          from: "Wiktionary · Gemini (AI)",
        },
        {
          id: "cefr",
          title: "CEFR levels",
          body: [
            "Word level (badge next to the headword): taken from the CEFR-J Vocabulary Profile 1.5 (A1–B2) and the Octanove Vocabulary Profile (C1–C2). Matching uses the word and its part of speech. If a word is listed at more than one level, the lowest is kept. Words not in these lists have no word level.",
            "Sense level (badge next to a meaning): an AI estimate for that meaning, marked AI. Treat it as guidance only.",
            "The English Vocabulary Profile and the Oxford 3000/5000 lists are not used.",
          ],
          from: "CEFR-J · Octanove · Gemini (AI)",
        },
        {
          id: "ipa",
          title: "Pronunciation",
          body: [
            "IPA comes from Wiktionary: UK = Received Pronunciation, US = General American. If Wiktionary has no UK transcription, the one from ECDICT is converted to IPA and shown as UK (ECDICT transcriptions are British-style, so they are never shown as US).",
            "Audio uses the text-to-speech voices installed on your computer (Windows or macOS); the dictionary has no audio recordings. If no British voice is installed, the UK button uses an American voice.",
          ],
          from: "Wiktionary · ECDICT · computer voices",
        },
        {
          id: "vi",
          title: "Vietnamese meanings",
          body: [
            "Vietnamese meanings are chosen in this order: (1) an AI translation for each learner sense, marked AI, which uses Vietnamese Wiktionary glosses as hints when they match; (2) English Wiktionary translation tables, attached to the closest sense; (3) blocks of meanings by part of speech from Vietnamese Wiktionary.",
          ],
          from: "Wiktionary (EN, VI) · Gemini (AI)",
        },
        {
          id: "vien",
          title: "Vietnamese–English",
          body: [
            "Vietnamese entries come from English Wiktionary. A reverse index is built from all the Vietnamese meanings above. Searching works with or without diacritics.",
          ],
          from: "Wiktionary · reverse index",
        },
        {
          id: "ex",
          title: "Examples",
          body: [
            "There are three kinds of example: short examples from Wiktionary (not literary quotations); original examples written by AI, with Vietnamese translations, marked AI; and real English–Vietnamese sentence pairs from Tatoeba, translated by people.",
          ],
          from: "Wiktionary · Gemini (AI) · Tatoeba",
        },
        {
          id: "usage",
          title: "Prepositions, collocations and examples by position",
          body: [
            "These come from about 10 million real English sentences: Tatoeba, Simple English Wikipedia and a sample of English Wikipedia (2 of its 66 dump parts). Each sentence was parsed automatically (spaCy) to find which prepositions follow a word (depend on, responsible for), which words it combines with (make / reach a decision) and where the word stands in the sentence (subject, object, after a preposition, passive…).",
            "A preposition is listed when it follows the word often and much more often than it follows other words of the same part of speech. Collocations are ranked by a strength score (logDice). Example sentences are chosen by a quality score: complete, mostly common words, 5–35 words; sentences with offensive content or personal details are removed, and sentences about violence or with many names are used only when nothing better exists.",
            "Nothing here is written by AI. The analysis is automatic, so a few sentences may be tagged with the wrong position, especially for rare words.",
          ],
          from: "Tatoeba · Wikipedia · spaCy (analysis only)",
        },
        {
          id: "thes",
          title: "Synonyms, opposites and word family",
          body: [
            "Synonym sets and opposites come from Open English WordNet. The word family and related phrases come from the derived terms in Wiktionary.",
          ],
          from: "Open English WordNet · Wiktionary",
        },
        {
          id: "origin",
          title: "Word origin and usage notes",
          body: ["These come from Wiktionary etymologies and usage notes, shortened for display."],
          from: "Wiktionary",
        },
        {
          id: "forms",
          title: "Word forms and spelling help",
          body: [
            "Inflected forms such as went → go come from the Wiktionary form tables.",
            "Spelling suggestions are worked out on your computer by comparing letters (edit distance); no other data is used.",
          ],
          from: "Wiktionary · built-in",
        },
        {
          id: "ai",
          title: "About the AI content",
          body: [
            "Model: Google Gemini 3.8 Flash. The model received the Wiktionary senses and the Vietnamese Wiktionary glosses as its input.",
            "Each answer is checked automatically for structure, and every sense it returns must point back to a real Wiktionary sense. Answers that fail the check are discarded and run again.",
            "Every AI line carries the AI label and is stored separately from the source data. AI content can contain mistakes; compare it with the full Wiktionary layer when in doubt.",
          ],
          from: "Gemini (AI)",
        },
      ] as Card[],
      srcTitle: "Data sources",
      srcIntro: "Only these sources are used. Each is downloaded with a recorded checksum so the data can be rebuilt exactly.",
      th: ["Source", "Licence", "Attribution", "Retrieved"],
      licTitle: "Licence",
      appLicTitle: "The app: free licence",
      appLic: [
        `© ${YEAR} ${AUTHOR_EN}, Edtech Corner. ${APP_NAME} is free of charge.`,
        "You may install and use it free of charge for personal study, for teaching and within your organisation.",
        "You may give copies of the unmodified installer to others, free of charge, and you may read and build the source code for your own use.",
        "You may not sell the app or charge for it, remove its credits or notices, or distribute modified versions without the author's written permission.",
        "The app is provided “as is”, without warranty of any kind. The author is not liable for any loss arising from its use or from errors in the content.",
        "The name and the logo belong to Edtech Corner.",
      ],
      dataLicTitle: "The dictionary data: CC BY-SA 4.0",
      dataLic: [
        "The dictionary database is licensed under Creative Commons Attribution-ShareAlike 4.0 (creativecommons.org/licenses/by-sa/4.0), because most of its source data uses that licence. You may reuse it if you credit the sources and share your work under the same licence.",
        "Other sources keep their own licences (see the table above): Tatoeba sentences CC BY 2.0 FR, Wikipedia sentences CC BY-SA 4.0, Open English WordNet CC BY 4.0, ECDICT MIT, CEFR-J free with citation.",
        "The app licence above does not limit any right you have under these data licences.",
      ],
      swTitle: "Third-party software",
      sw: [
        "Tauri (MIT / Apache-2.0)",
        "Svelte and SvelteKit (MIT)",
        "SQLite (public domain), rusqlite (MIT)",
        "Microsoft Edge WebView2 Runtime (Microsoft licence terms)",
      ],
      privacy: "Privacy: the app works fully offline and never sends your searches, word lists or settings anywhere.",
      // bản web (UC-W09)
      introWeb:
        "A learner's dictionary for Vietnamese learners and teachers of English. The page layout follows modern advanced learner's dictionaries, but all of the content comes from open data or was newly written for this dictionary and labelled AI.",
      ipaWeb: [
        "IPA comes from Wiktionary: UK = Received Pronunciation, US = General American. If Wiktionary has no UK transcription, the one from ECDICT is converted to IPA and shown as UK (ECDICT transcriptions are British-style, so they are never shown as US).",
        "Audio uses the text-to-speech voices on your device; the dictionary has no audio recordings. If your device has no suitable voice, the browser's online voices are used; you can turn them off in Settings.",
      ],
      webPrivacyTitle: "Privacy (web version)",
      webPrivacy: [
        "This page only downloads the dictionary's own files from dictionary.edtechcorner.com: the page itself and small data files for the words you look up.",
        "No account, no advertising. The word you look up stays after the “#” in the address, so it is not sent to the server; the server only sees which data file was downloaded, and each file covers dozens of words.",
        "The site uses Google Analytics only to count page visits (anonymous statistics such as country, device and browser). The dictionary removes the “#…” part of the address before anything reaches Google and sends no events for lookups, word lists or settings, so Google Analytics does not learn which words you look up. Google Analytics sets its own cookies; you can block it in your browser settings or with an ad blocker, and the dictionary works the same.",
        "Your history, word lists and settings are stored only in this browser on this device. Use Settings › Download backup to keep a copy or to move them to another device.",
        "Read-aloud uses the voices on your device first. Online voices are on by default: when one is used, the text being read is sent to the browser maker's server (for example Google for Chrome, Microsoft for Edge). To use only the voices on your device, turn off Settings › Online voices.",
      ],
      desktopLead: "Want to use the dictionary without internet?",
      // app Android (UC-A07)
      introAndroid:
        "An offline learner's dictionary for Vietnamese learners and teachers of English. The page layout follows modern advanced learner's dictionaries, but all of the content comes from open data or was newly written for this dictionary and labelled AI.",
      ipaAndroid: [
        "IPA comes from Wiktionary: UK = Received Pronunciation, US = General American. If Wiktionary has no UK transcription, the one from ECDICT is converted to IPA and shown as UK (ECDICT transcriptions are British-style, so they are never shown as US).",
        "Audio uses the text-to-speech voices installed on your phone (for example Speech Services by Google); the dictionary has no audio recordings.",
      ],
      androidPrivacyTitle: "Privacy (Android app)",
      androidPrivacy: [
        "The whole dictionary is inside the app: looking up words needs no internet connection, and the app does not have permission to use the internet.",
        "No account, no advertising, no analytics. The app does not collect or share any data.",
        "Your history, word lists and settings are stored only inside the app on this phone. The app does not use Android's automatic backup, so uninstalling the app deletes them — use Settings › Backup to keep a copy.",
        "Read-aloud uses the text-to-speech engine of your phone; that engine (for example Speech Services by Google) follows its own privacy terms.",
        "Text you select or share from another app to look it up stays on this phone. Like any lookup, it is added to your history.",
        "Links to websites (edtechcorner.com, data sources, licences) open in your phone's browser.",
      ],
      swAndroid: [
        "Capacitor and its plugins (MIT)",
        "Svelte and SvelteKit (MIT)",
        "Android System WebView (Google, Android terms)",
      ],
      // app iOS (UC-I07)
      ipaIos: [
        "IPA comes from Wiktionary: UK = Received Pronunciation, US = General American. If Wiktionary has no UK transcription, the one from ECDICT is converted to IPA and shown as UK (ECDICT transcriptions are British-style, so they are never shown as US).",
        "Audio uses the voices built into your iPhone or iPad (Settings › Accessibility › Spoken Content › Voices); the dictionary has no audio recordings.",
      ],
      iosPrivacyTitle: "Privacy (iOS app)",
      iosPrivacy: [
        "The whole dictionary is inside the app: looking up words needs no internet connection, and the app does not connect to the internet by itself.",
        "No account, no advertising, no analytics, no tracking. The app does not collect or share any data.",
        "Your history, word lists and settings are stored only inside the app on this device. Deleting the app deletes them — use Settings › Backup to keep a copy.",
        "Read-aloud uses the voices built into your device.",
        "Links to websites (edtechcorner.com, data sources, licences) open in Safari.",
      ],
      swIos: [
        "Capacitor and its plugins (MIT)",
        "Svelte and SvelteKit (MIT)",
        "WebKit (Apple)",
      ],
    },
    vi: {
      tagline: "Anh–Anh · Anh–Việt · Việt–Anh",
      intro:
        "Từ điển offline cho người Việt học và dạy tiếng Anh. Bố cục mục từ theo kiểu từ điển người học nâng cao hiện đại. Toàn bộ nội dung lấy từ dữ liệu mở, hoặc được viết mới cho từ điển này và gắn nhãn AI.",
      appVer: "Phiên bản app",
      dataVer: "Phiên bản dữ liệu",
      built: "dựng ngày",
      nav: ["Ghi công", "Cơ sở nội dung", "Nguồn dữ liệu", "Giấy phép"],
      dl: {
        nav: "Tải app",
        title: "App cho Windows, macOS, iPhone, iPad và Android (dùng không cần mạng)",
        lead: "Tra từ cả khi không có Internet. Các app có đủ chức năng của bản web, dữ liệu từ điển có sẵn trong app và không dùng Google Analytics. Miễn phí, không quảng cáo, không cần tài khoản.",
        mobile: "Điện thoại và máy tính bảng",
        desktop: "Máy tính",
        yours: "Máy của bạn",
        scan: "Quét bằng điện thoại",
        ios: "iPhone và iPad",
        iosMeta: "iOS và iPadOS 15 trở lên",
        iosText: "Lịch sử và danh sách từ nằm trên máy của bạn; tạo file sao lưu trong Cài đặt.",
        iosAlt: "Tải về trên App Store",
        and: "Android",
        andMeta: "Android 7.0 trở lên · điện thoại và máy tính bảng",
        andText: "Đọc to dùng giọng đọc văn bản có sẵn trên điện thoại. Lịch sử và danh sách từ nằm trên máy của bạn; tạo file sao lưu trong Cài đặt.",
        andAlt: "Tải về trên Google Play",
        win: "Windows",
        winBtn: "Tải cho Windows",
        winMeta: "Windows 10/11, 64-bit · khoảng {size}",
        winFile: "Ở trang tải, chọn file có đuôi _x64-setup.exe. Cài cho tài khoản đang dùng, không cần quyền quản trị.",
        winHow: "Cách cài · khi Windows chặn",
        winSteps: "Chạy file → Next → Install. Bộ cài có sẵn WebView2 nên cài được cả khi không có mạng. Cài bản mới đè lên bản cũ vẫn giữ lịch sử và danh sách từ. Gỡ trong Settings › Apps.",
        winNote: "Bộ cài chưa có chữ ký số, nên Windows có thể hiện \"Windows protected your PC\". Bấm **More info** rồi **Run anyway** để cài.",
        mac: "macOS",
        macBtn: "Tải cho macOS",
        macMeta: "macOS 10.13 trở lên · Mac chip Apple và Intel · khoảng {size}",
        macFile: "Ở trang tải, chọn file có đuôi _universal.dmg.",
        macHow: "Cách cài · khi macOS chặn",
        macSteps: "Mở file .dmg → kéo EC Advanced Learners’ Dictionary vào thư mục Applications. Đọc to dùng giọng đọc có sẵn trên Mac. Gỡ: kéo app vào Thùng rác.",
        macNote: "App chưa được ký bằng Apple Developer ID, nên lần đầu macOS sẽ chặn. Bấm **Done**, vào **Cài đặt hệ thống › Quyền riêng tư & Bảo mật**, kéo xuống và bấm **Vẫn mở** (Open Anyway). Chỉ cần làm một lần.",
        macDamaged: "Nếu macOS báo app \"bị hỏng\" (is damaged), mở Terminal, chạy lệnh dưới rồi mở lại app:",
        notes: "Ghi chú phát hành, mã SHA-256 và các bản trước",
        tm: "Apple, logo Apple, iPhone và iPad là nhãn hiệu của Apple Inc., đã đăng ký tại Hoa Kỳ và các nước khác. App Store là nhãn hiệu dịch vụ của Apple Inc. Google Play và logo Google Play là nhãn hiệu của Google LLC.",
      },
      creditsTitle: "Ghi công",
      createdBy: "Tác giả",
      author: AUTHOR_VI,
      contactTitle: "Liên hệ tác giả (mở bằng trình duyệt web)",
      authorRole: "Nhà sáng lập Edtech Corner · ý tưởng, định hướng biên soạn và thiết kế",
      thanksTitle: "Xin cảm ơn",
      thanks: [
        "những người đóng góp cho Wiktionary (bản tiếng Anh và tiếng Việt);",
        "Tatu Ylonen và dự án Wiktextract / kaikki.org;",
        "nhóm Open English WordNet;",
        "Phòng nghiên cứu Tono, Đại học Ngoại ngữ Tokyo (CEFR-J), và Octanove Labs;",
        "những người đóng góp cho Tatoeba;",
        "những người đóng góp cho Wikipedia tiếng Anh và Simple English Wikipedia;",
        "skywind3000 (ECDICT).",
      ],
      toolsTitle: "Công cụ AI",
      tools: "Lớp người học do Google Gemini 3.8 Flash soạn nháp. Phần mềm được xây dựng với sự hỗ trợ của Claude (Anthropic).",
      glance: "Số liệu",
      glanceItems: [
        ["headwords", "từ đầu mục tiếng Anh"],
        ["entries", "mục từ (từ + từ loại)"],
        ["entries_ai", "mục từ có lớp người học (AI)"],
        ["vi_headwords", "từ đầu mục tiếng Việt"],
      ],
      howTitle: "Cơ sở nội dung",
      howIntro:
        "Mỗi loại thông tin dựa trên một cơ sở riêng. Nội dung gắn nhãn AI do mô hình sinh ra và chỉ được kiểm tra tự động, chưa qua người biên tập.",
      from: "Nguồn",
      cards: [
        {
          id: "words",
          title: "Danh sách từ và tần suất",
          body: [
            "Từ đầu mục, cụm động từ và thành ngữ lấy từ Wiktionary tiếng Anh.",
            "Từ được xếp hạng tần suất theo thứ hạng BNC (Kho ngữ liệu quốc gia Anh) và COCA có trong ECDICT; lấy thứ hạng cao hơn trong hai.",
            "20.000 từ thông dụng nhất là bộ lõi, được biên soạn đầy đủ cho người học. Nhãn Top 3000 và Top 5000 cũng tính theo thứ hạng này, không phải danh sách Oxford 3000/5000.",
          ],
          from: "Wiktionary · ECDICT (thứ hạng BNC/COCA)",
        },
        {
          id: "defs",
          title: "Định nghĩa",
          body: [
            "Lớp người học (bộ từ lõi) gồm định nghĩa mới bằng tiếng Anh đơn giản, từ gợi ý nghĩa, mã ngữ pháp và nhãn văn phong. AI soạn nháp lớp này từ các nghĩa Wiktionary. AI được yêu cầu chỉ giữ nghĩa cần cho người học, xếp nghĩa phổ biến lên trước và không chép câu chữ của từ điển thương mại. Có nhãn AI.",
            "Lớp đầy đủ là mọi nghĩa Wiktionary, giữ nguyên. Nội dung AI không bao giờ thay thế lớp này, và bạn chuyển qua lại được giữa hai lớp.",
          ],
          from: "Wiktionary · Gemini (AI)",
        },
        {
          id: "cefr",
          title: "Cấp độ CEFR",
          body: [
            "Cấp độ của từ (nhãn cạnh từ đầu mục) lấy từ CEFR-J Vocabulary Profile 1.5 (A1–B2) và Octanove Vocabulary Profile (C1–C2), so khớp theo từ và từ loại. Nếu một từ có nhiều cấp độ thì giữ cấp thấp nhất. Từ không có trong hai bộ này thì không có cấp độ từ.",
            "Cấp độ của nghĩa (nhãn cạnh từng nghĩa) là ước lượng của AI cho riêng nghĩa đó, có nhãn AI. Chỉ nên dùng để tham khảo.",
            "Từ điển không dùng English Vocabulary Profile hay danh sách Oxford 3000/5000.",
          ],
          from: "CEFR-J · Octanove · Gemini (AI)",
        },
        {
          id: "ipa",
          title: "Phát âm",
          body: [
            "Phiên âm IPA lấy từ Wiktionary: UK theo giọng chuẩn Anh (RP), US theo giọng Mỹ phổ thông (GA). Khi Wiktionary không có phiên âm UK thì dùng phiên âm của ECDICT, đổi sang ký hiệu IPA và chỉ ghi là UK (phiên âm ECDICT theo kiểu Anh nên không bao giờ ghi là US).",
            "Âm thanh dùng giọng đọc máy (TTS) cài sẵn trên máy tính (Windows hoặc macOS); từ điển không có file ghi âm. Nếu máy chưa cài giọng Anh-Anh, nút UK sẽ đọc bằng giọng Mỹ.",
          ],
          from: "Wiktionary · ECDICT · giọng đọc của máy",
        },
        {
          id: "vi",
          title: "Nghĩa tiếng Việt",
          body: [
            "Nghĩa tiếng Việt được chọn theo thứ tự ưu tiên: (1) bản dịch của AI cho từng nghĩa trong lớp người học, có nhãn AI, dùng nghĩa Wiktionary tiếng Việt làm gợi ý khi khớp; (2) bảng dịch của Wiktionary tiếng Anh, gắn vào nghĩa gần nhất; (3) khối nghĩa theo từ loại của Wiktionary tiếng Việt.",
          ],
          from: "Wiktionary (Anh, Việt) · Gemini (AI)",
        },
        {
          id: "vien",
          title: "Việt–Anh",
          body: [
            "Mục từ tiếng Việt lấy từ Wiktionary tiếng Anh, cộng với chỉ mục đảo ngược dựng từ mọi nghĩa tiếng Việt ở trên. Có thể tra có dấu hoặc không dấu.",
          ],
          from: "Wiktionary · chỉ mục đảo ngược",
        },
        {
          id: "ex",
          title: "Ví dụ",
          body: [
            "Có ba loại ví dụ: câu ví dụ ngắn của Wiktionary (không lấy trích dẫn văn chương); câu ví dụ do AI viết mới, kèm bản dịch tiếng Việt, có nhãn AI; và cặp câu Anh–Việt thật từ Tatoeba, do người dịch.",
          ],
          from: "Wiktionary · Gemini (AI) · Tatoeba",
        },
        {
          id: "usage",
          title: "Giới từ, kết hợp từ và ví dụ theo vị trí",
          body: [
            "Phần này rút từ khoảng 10 triệu câu tiếng Anh thật: Tatoeba, Simple English Wikipedia và một phần English Wikipedia (2 trong 66 phần của bản xuất). Mỗi câu được máy phân tích cú pháp (spaCy) để tìm giới từ đi sau từ (depend on, responsible for), những từ hay đi cùng (make / reach a decision) và vị trí của từ trong câu (chủ ngữ, tân ngữ, sau giới từ, bị động…).",
            "Một giới từ được ghi khi nó hay đi sau từ đó và đi sau từ đó nhiều hơn hẳn so với các từ cùng từ loại. Cụm kết hợp xếp theo điểm gắn kết (logDice). Câu ví dụ được chọn theo điểm chất lượng: câu trọn vẹn, phần lớn là từ thông dụng, 5–35 từ; câu có nội dung xúc phạm hoặc thông tin cá nhân bị loại, câu nói về bạo lực hay có nhiều tên riêng chỉ dùng khi không có câu tốt hơn.",
            "Phần này không do AI viết. Việc phân tích là tự động nên một số ít câu có thể bị xếp sai vị trí, nhất là với từ hiếm.",
          ],
          from: "Tatoeba · Wikipedia · spaCy (chỉ để phân tích)",
        },
        {
          id: "thes",
          title: "Đồng nghĩa, trái nghĩa, họ từ",
          body: [
            "Nhóm đồng nghĩa và từ trái nghĩa lấy từ Open English WordNet. Họ từ và cụm từ liên quan lấy từ phần từ phái sinh của Wiktionary.",
          ],
          from: "Open English WordNet · Wiktionary",
        },
        {
          id: "origin",
          title: "Nguồn gốc từ và ghi chú cách dùng",
          body: ["Lấy từ phần từ nguyên và ghi chú cách dùng của Wiktionary, rút gọn khi hiển thị."],
          from: "Wiktionary",
        },
        {
          id: "forms",
          title: "Dạng từ và gợi ý chính tả",
          body: [
            "Dạng biến đổi (ví dụ went → go) lấy từ bảng biến cách của Wiktionary.",
            "Gợi ý chính tả do app tự tính trên máy bằng cách so sánh từng chữ cái (khoảng cách sửa); không dùng thêm dữ liệu nào.",
          ],
          from: "Wiktionary · tính sẵn trong app",
        },
        {
          id: "ai",
          title: "Về nội dung AI",
          body: [
            "Mô hình là Google Gemini 3.8 Flash. Đầu vào là các nghĩa Wiktionary và nghĩa gợi ý từ Wiktionary tiếng Việt.",
            "Mỗi câu trả lời được kiểm tra tự động về cấu trúc, và mỗi nghĩa trả về phải trỏ đúng một nghĩa Wiktionary có thật. Câu trả lời không đạt bị loại và chạy lại.",
            "Mọi dòng AI đều có nhãn AI và lưu riêng, không ghi đè dữ liệu nguồn. Nội dung AI có thể sai; khi nghi ngờ, hãy so với lớp Wiktionary đầy đủ.",
          ],
          from: "Gemini (AI)",
        },
      ] as Card[],
      srcTitle: "Nguồn dữ liệu",
      srcIntro: "Từ điển chỉ dùng các nguồn dưới đây. Mỗi nguồn khi tải về đều được ghi mã kiểm tra, để có thể dựng lại đúng dữ liệu.",
      th: ["Nguồn", "Giấy phép", "Ghi công", "Lấy ngày"],
      licTitle: "Giấy phép",
      appLicTitle: "Ứng dụng: giấy phép miễn phí",
      appLic: [
        `© ${YEAR} ${AUTHOR_VI}, Edtech Corner. ${APP_NAME} được cung cấp miễn phí.`,
        "Bạn được cài đặt và sử dụng miễn phí để tự học, giảng dạy và dùng trong tổ chức của mình.",
        "Bạn được chia sẻ miễn phí bản cài đặt nguyên vẹn cho người khác, và được đọc, build mã nguồn để dùng riêng.",
        "Bạn không được bán hay thu phí cho ứng dụng, gỡ bỏ phần ghi công hoặc thông báo bản quyền, hay phát hành bản đã sửa đổi khi chưa có sự đồng ý bằng văn bản của tác giả.",
        "Ứng dụng được cung cấp “nguyên trạng”, không kèm bất kỳ bảo đảm nào. Tác giả không chịu trách nhiệm về thiệt hại phát sinh từ việc sử dụng hay từ sai sót trong nội dung.",
        "Tên và logo thuộc về Edtech Corner.",
      ],
      dataLicTitle: "Dữ liệu từ điển: CC BY-SA 4.0",
      dataLic: [
        "Cơ sở dữ liệu từ điển phát hành theo giấy phép Creative Commons Ghi công – Chia sẻ tương tự 4.0 (creativecommons.org/licenses/by-sa/4.0), vì phần lớn dữ liệu nguồn dùng giấy phép này. Bạn được dùng lại dữ liệu nếu ghi công nguồn và chia sẻ sản phẩm theo cùng giấy phép.",
        "Các nguồn khác giữ giấy phép riêng (xem bảng trên): câu Tatoeba theo CC BY 2.0 FR, câu Wikipedia theo CC BY-SA 4.0, Open English WordNet theo CC BY 4.0, ECDICT theo MIT, CEFR-J miễn phí và bắt buộc trích dẫn.",
        "Giấy phép ứng dụng ở trên không hạn chế bất kỳ quyền nào bạn có theo các giấy phép dữ liệu này.",
      ],
      swTitle: "Phần mềm bên thứ ba",
      sw: [
        "Tauri (MIT / Apache-2.0)",
        "Svelte và SvelteKit (MIT)",
        "SQLite (phạm vi công cộng), rusqlite (MIT)",
        "Microsoft Edge WebView2 Runtime (điều khoản của Microsoft)",
      ],
      privacy: "Quyền riêng tư: ứng dụng chạy hoàn toàn offline, không gửi từ đã tra, danh sách từ hay cài đặt của bạn đi đâu cả.",
      introWeb:
        "Từ điển cho người Việt học và dạy tiếng Anh. Bố cục mục từ theo kiểu từ điển người học nâng cao hiện đại. Toàn bộ nội dung lấy từ dữ liệu mở, hoặc được viết mới cho từ điển này và gắn nhãn AI.",
      ipaWeb: [
        "Phiên âm IPA lấy từ Wiktionary: UK theo giọng chuẩn Anh (RP), US theo giọng Mỹ phổ thông (GA). Khi Wiktionary không có phiên âm UK thì dùng phiên âm của ECDICT, đổi sang ký hiệu IPA và chỉ ghi là UK (phiên âm ECDICT theo kiểu Anh nên không bao giờ ghi là US).",
        "Âm thanh dùng giọng đọc máy có sẵn trên thiết bị của bạn; từ điển không có file ghi âm. Khi thiết bị không có giọng phù hợp, trang dùng giọng đọc trực tuyến của trình duyệt; bạn có thể tắt trong Cài đặt.",
      ],
      webPrivacyTitle: "Quyền riêng tư (bản web)",
      webPrivacy: [
        "Trang chỉ tải các file của chính từ điển từ dictionary.edtechcorner.com: bản thân trang và các file dữ liệu nhỏ chứa từ bạn tra.",
        "Không tài khoản, không quảng cáo. Từ bạn tra nằm sau dấu “#” trên địa chỉ nên không được gửi lên máy chủ; máy chủ chỉ thấy file dữ liệu nào được tải, mỗi file chứa vài chục từ.",
        "Trang dùng Google Analytics chỉ để đếm lượt mở trang (thống kê ẩn danh như quốc gia, thiết bị, trình duyệt). Từ điển bỏ phần “#…” của địa chỉ trước khi gửi cho Google và không gửi sự kiện nào khi bạn tra từ, lưu từ hay đổi cài đặt, nên Google Analytics không biết bạn tra từ gì. Google Analytics dùng cookie riêng; bạn có thể chặn bằng cài đặt trình duyệt hoặc trình chặn quảng cáo, từ điển vẫn chạy bình thường.",
        "Lịch sử, danh sách từ và cài đặt chỉ lưu trong trình duyệt này trên thiết bị này. Dùng Cài đặt › Tải file sao lưu để giữ một bản hoặc chuyển sang thiết bị khác.",
        "Đọc to ưu tiên giọng đọc trên thiết bị. Giọng đọc trực tuyến mặc định bật: khi được dùng, chữ cần đọc sẽ gửi tới máy chủ của hãng trình duyệt (ví dụ Google với Chrome, Microsoft với Edge). Muốn chỉ dùng giọng trên thiết bị, tắt Cài đặt › Giọng đọc trực tuyến.",
      ],
      desktopLead: "Muốn dùng từ điển khi không có mạng?",
      introAndroid:
        "Từ điển offline cho người Việt học và dạy tiếng Anh. Bố cục mục từ theo kiểu từ điển người học nâng cao hiện đại. Toàn bộ nội dung lấy từ dữ liệu mở, hoặc được viết mới cho từ điển này và gắn nhãn AI.",
      ipaAndroid: [
        "Phiên âm IPA lấy từ Wiktionary: UK theo giọng chuẩn Anh (RP), US theo giọng Mỹ phổ thông (GA). Khi Wiktionary không có phiên âm UK thì dùng phiên âm của ECDICT, đổi sang ký hiệu IPA và chỉ ghi là UK (phiên âm ECDICT theo kiểu Anh nên không bao giờ ghi là US).",
        "Âm thanh dùng giọng đọc máy cài trên điện thoại (ví dụ Speech Services by Google); từ điển không có file ghi âm.",
      ],
      androidPrivacyTitle: "Quyền riêng tư (app Android)",
      androidPrivacy: [
        "Toàn bộ từ điển nằm sẵn trong app: tra từ không cần mạng, và app không có quyền dùng Internet.",
        "Không tài khoản, không quảng cáo, không thống kê. App không thu thập và không chia sẻ dữ liệu nào.",
        "Lịch sử, danh sách từ và cài đặt chỉ lưu trong app trên điện thoại này. App không dùng sao lưu tự động của Android, nên gỡ app là mất — hãy dùng Cài đặt › Sao lưu để giữ một bản.",
        "Đọc to dùng bộ đọc văn bản của điện thoại; bộ đọc đó (ví dụ Speech Services by Google) theo điều khoản quyền riêng tư của nó.",
        "Chữ bạn bôi đen hoặc chia sẻ từ app khác để tra chỉ nằm trên điện thoại này. Như mọi lần tra, nó được ghi vào lịch sử.",
        "Liên kết tới trang web (edtechcorner.com, nguồn dữ liệu, giấy phép) mở bằng trình duyệt của điện thoại.",
      ],
      swAndroid: [
        "Capacitor và các plugin (MIT)",
        "Svelte và SvelteKit (MIT)",
        "Android System WebView (Google, điều khoản Android)",
      ],
      ipaIos: [
        "Phiên âm IPA lấy từ Wiktionary: UK theo giọng chuẩn Anh (RP), US theo giọng Mỹ phổ thông (GA). Khi Wiktionary không có phiên âm UK thì dùng phiên âm của ECDICT, đổi sang ký hiệu IPA và chỉ ghi là UK (phiên âm ECDICT theo kiểu Anh nên không bao giờ ghi là US).",
        "Âm thanh dùng giọng đọc có sẵn trên iPhone, iPad (Cài đặt › Trợ năng › Nội dung được đọc › Giọng nói); từ điển không có file ghi âm.",
      ],
      iosPrivacyTitle: "Quyền riêng tư (app iOS)",
      iosPrivacy: [
        "Toàn bộ từ điển nằm sẵn trong app: tra từ không cần mạng, và app không tự kết nối Internet.",
        "Không tài khoản, không quảng cáo, không thống kê, không theo dõi. App không thu thập và không chia sẻ dữ liệu nào.",
        "Lịch sử, danh sách từ và cài đặt chỉ lưu trong app trên máy này. Xoá app là mất — hãy dùng Cài đặt › Sao lưu để giữ một bản.",
        "Đọc to dùng giọng đọc có sẵn trên máy.",
        "Liên kết tới trang web (edtechcorner.com, nguồn dữ liệu, giấy phép) mở bằng Safari.",
      ],
      swIos: [
        "Capacitor và các plugin (MIT)",
        "Svelte và SvelteKit (MIT)",
        "WebKit (Apple)",
      ],
    },
  };

  // Tên/giấy phép nguồn trong DB viết bằng tiếng Việt; giao diện English dùng bản dịch theo id nguồn.
  const SRC_EN: Record<string, [string, string?]> = {
    kaikki_en: ["English Wiktionary, English entries (Wiktextract, kaikki.org)"],
    kaikki_vi: ["English Wiktionary, Vietnamese entries (Wiktextract, kaikki.org)"],
    viwikt: ["Vietnamese Wiktionary, full dump (Wiktextract, kaikki.org)"],
    oewn: ["Open English WordNet 2025", "CC BY 4.0 (based on the Princeton WordNet licence)"],
    cefrj: ["CEFR-J Vocabulary Profile 1.5", "Free for research and commercial use; citation required"],
    octanove: ["Octanove Vocabulary Profile C1/C2 1.0"],
    tatoeba_eng: ["Tatoeba, English sentences"],
    tatoeba_vie: ["Tatoeba, Vietnamese sentences"],
    tatoeba_links: ["Tatoeba, Vietnamese–English sentence links"],
    ecdict: ["ECDICT (BNC/COCA frequency ranks and fallback IPA only)"],
    simplewiki: ["Simple English Wikipedia, article text (Wikimedia CirrusSearch dump)"],
    enwiki_p0: ["English Wikipedia, article text, part 1 of 66 (Wikimedia CirrusSearch dump)"],
    enwiki_p1: ["English Wikipedia, article text, part 2 of 66 (Wikimedia CirrusSearch dump)"],
    gemini: ["Gemini 3.8 Flash (via Antigravity CLI)", "AI-generated content, labelled AI"],
  };

  const c = $derived(C[ui.lang]);
  const fmt = (n: number | undefined) => (n ?? 0).toLocaleString(ui.lang === "vi" ? "vi-VN" : "en-GB");
  let sectionEls: HTMLElement[] = $state([]);
  // Liên kết ngoài: mở bằng trình duyệt mặc định (app không tự kết nối mạng, không điều hướng cửa sổ app).
  function openExternal(e: MouseEvent, url: string) {
    e.preventDefault();
    openExternalUrl(url).catch(() => {});
  }
  const jump = (i: number) => sectionEls[i]?.scrollIntoView({ behavior: "smooth", block: "start" });
  // Thẻ tải app (UC-W09 2026-10-23, UC-I13 + UC-A13 2026-11-25): chỉ bản web; neo #/about/download.
  const SHOW_DL = IS_WEB && !IS_NATIVE;
  const MAC_APP = "/Applications/EC Advanced Learners’ Dictionary.app";
  let dlEl: HTMLElement | undefined = $state();
  const jumpDl = () => dlEl?.scrollIntoView({ behavior: "smooth", block: "start" });
  const bold = (s: string) => s.replace(/\*\*(.+?)\*\*/g, "<strong>$1</strong>");
</script>

<section class="about">
  <header class="hero">
    <img src={logo} alt="" width="72" height="72" />
    <div>
      <h1>{APP_NAME}</h1>
      <div class="tag">{c.tagline}</div>
      <div class="vers">
        <span>{c.appVer} <b>{status.app_version ?? "—"}</b></span>
        <span>{c.dataVer} <b>{status.meta.data_version ?? "—"}</b>{#if status.meta.build_date}{" · "}{c.built} {status.meta.build_date.slice(0, 10)}{/if}</span>
      </div>
    </div>
  </header>
  {#if IS_WEB && !IS_NATIVE}
    <div class="hero-links">
      {#if SHOW_DL}<button class="btn primary" onclick={jumpDl}><Icon name="download" size={16} /> {t("downloadApps")}</button>{/if}
      <a class="btn" href={SITE_HOME} target="_blank" rel="noopener"><Icon name="home" size={16} /> {t("goSite")}</a>
    </div>
  {/if}
  <p class="intro">{IS_NATIVE ? c.introAndroid : IS_WEB ? c.introWeb : c.intro}</p>

  <nav class="toc">
    {#if SHOW_DL}<button onclick={jumpDl}>{c.dl.nav}</button>{/if}
    {#each c.nav as label, i}<button onclick={() => jump(i)}>{label}</button>{/each}
  </nav>

  {#if SHOW_DL}
    <!-- Thẻ tải (UC-W16): hai nhóm, mỗi app một ô cùng khuôn; nhóm và ô của máy đang dùng đứng đầu. Windows/macOS cùng trỏ
         Release mới nhất (tên file có số phiên bản nên không có link tải thẳng cố định); App Store/Google Play dùng huy hiệu chính thức. -->
    <section class="card dl-card" id="download" bind:this={dlEl} aria-labelledby="dl-title">
      <h2 id="dl-title">{c.dl.title}</h2>
      <p class="dl-lead">{c.dl.lead}</p>
      <div class="dl-groups">
        <div class="dl-group">
          <h3 class="group-title"><Icon name="phone" size={16} /> {c.dl.mobile}</h3>
          <div class="apps">
            <article class="app store" class:mine={onIos}>
              <div class="app-body">
                <div class="app-head"><h4>{c.dl.ios}</h4>{#if onIos}<span class="mine-tag">{c.dl.yours}</span>{/if}</div>
                <p class="meta">{c.dl.iosMeta}</p>
                <a class="badge" href={APP_STORE_URL} target="_blank" rel="noopener"><img src="/badges/app-store.webp" alt={c.dl.iosAlt} width="132" height="44" /></a>
                <p class="small">{c.dl.iosText}</p>
              </div>
              {#if SHOW_QR}<figure class="qr"><img src="/badges/qr-app-store.svg" alt="" width="88" height="88" /><figcaption>{c.dl.scan}</figcaption></figure>{/if}
            </article>
            <article class="app store" class:mine={onAndroid} class:first={onAndroid}>
              <div class="app-body">
                <div class="app-head"><h4>{c.dl.and}</h4>{#if onAndroid}<span class="mine-tag">{c.dl.yours}</span>{/if}</div>
                <p class="meta">{c.dl.andMeta}</p>
                <a class="badge" href={PLAY_STORE_URL} target="_blank" rel="noopener"><img src="/badges/google-play.webp" alt={c.dl.andAlt} width="148" height="44" /></a>
                <p class="small">{c.dl.andText}</p>
              </div>
              {#if SHOW_QR}<figure class="qr"><img src="/badges/qr-google-play.svg" alt="" width="88" height="88" /><figcaption>{c.dl.scan}</figcaption></figure>{/if}
            </article>
          </div>
        </div>
        <div class="dl-group" class:first={!mobileFirst}>
          <h3 class="group-title"><Icon name="laptop" size={16} /> {c.dl.desktop}</h3>
          <div class="apps">
            <article class="app" class:mine={onWinOnly}>
              <div class="app-body">
                <div class="app-head"><h4>{c.dl.win}</h4>{#if onWinOnly}<span class="mine-tag">{c.dl.yours}</span>{/if}</div>
                <p class="meta">{c.dl.winMeta.replace("{size}", SETUP_SIZE)}</p>
                <a class="btn primary get" href={DESKTOP_DOWNLOAD} target="_blank" rel="noopener"><Icon name="download" size={16} /> {c.dl.winBtn}</a>
                <p class="small">{c.dl.winFile}</p>
                <details class="how">
                  <summary>{c.dl.winHow}</summary>
                  <p class="small">{c.dl.winSteps}</p>
                  <p class="small note">{@html bold(c.dl.winNote)}</p>
                </details>
              </div>
            </article>
            <article class="app" class:mine={onMac} class:first={onMac}>
              <div class="app-body">
                <div class="app-head"><h4>{c.dl.mac}</h4>{#if onMac}<span class="mine-tag">{c.dl.yours}</span>{/if}</div>
                <p class="meta">{c.dl.macMeta.replace("{size}", DMG_SIZE)}</p>
                <a class="btn primary get" href={MAC_DOWNLOAD} target="_blank" rel="noopener"><Icon name="download" size={16} /> {c.dl.macBtn}</a>
                <p class="small">{c.dl.macFile}</p>
                <details class="how">
                  <summary>{c.dl.macHow}</summary>
                  <p class="small">{c.dl.macSteps}</p>
                  <p class="small note">{@html bold(c.dl.macNote)}</p>
                  <p class="small">{c.dl.macDamaged}</p>
                  <code class="cmd">xattr -dr com.apple.quarantine "{MAC_APP}"</code>
                </details>
              </div>
            </article>
          </div>
          <p class="small rel"><a href={DESKTOP_RELEASES} target="_blank" rel="noopener">{c.dl.notes} ↗</a></p>
        </div>
      </div>
      <p class="tm">{c.dl.tm}</p>
    </section>
  {/if}

  <h2 bind:this={sectionEls[0]}>{c.creditsTitle}</h2>
  <div class="credit-grid">
    <div class="card author">
      <div class="k">{c.createdBy}</div>
      <a class="name" href={CONTACT} title={c.contactTitle} onclick={(e) => openExternal(e, CONTACT)}>{c.author}</a>
      <a class="contact" href={CONTACT} title={c.contactTitle} onclick={(e) => openExternal(e, CONTACT)}>{CONTACT.replace("https://", "")}</a>
      <div class="role">{c.authorRole}</div>
      <div class="k sub">{c.toolsTitle}</div>
      <p>{c.tools}</p>
    </div>
    <div class="card">
      <div class="k">{c.thanksTitle}</div>
      <ul>{#each c.thanks as x}<li>{x}</li>{/each}</ul>
    </div>
  </div>
  <div class="glance">
    {#each c.glanceItems as [key, label]}
      <div><b>{fmt(status.counts[key])}</b><span>{label}</span></div>
    {/each}
  </div>

  <h2 bind:this={sectionEls[1]}>{c.howTitle}</h2>
  <p class="muted">{c.howIntro}</p>
  <div class="cards">
    {#each c.cards as card (card.id)}
      <article class="card how" class:wide={card.id === "ai"}>
        <h3>{card.title}{#if card.id === "ai"} <Badge kind="ai" text="AI" />{/if}</h3>
        {#each IS_WEB && card.id === "ipa" ? (IS_IOS ? c.ipaIos : IS_ANDROID ? c.ipaAndroid : c.ipaWeb) : card.body as p}<p>{p}</p>{/each}
        <div class="from"><span>{c.from}:</span> {card.from}</div>
      </article>
    {/each}
  </div>

  <h2 bind:this={sectionEls[2]}>{c.srcTitle}</h2>
  <p class="muted">{c.srcIntro}</p>
  <div class="tbl">
    <table>
      <thead><tr>{#each c.th as h}<th>{h}</th>{/each}</tr></thead>
      <tbody>
        {#each sources as s (s.id)}
          {@const tr = ui.lang === "en" ? SRC_EN[s.id] : undefined}
          <tr>
            <td>{tr?.[0] ?? s.name}{#if s.url}<div class="url">{s.url.replace(/^https?:\/\//, "").split("/").slice(0, 3).join("/")}</div>{/if}</td>
            <td>{tr?.[1] ?? s.license}</td>
            <td>{s.attribution ?? ""}</td>
            <td class="nowrap">{s.retrieved_at?.slice(0, 10) ?? ""}</td>
          </tr>
        {/each}
      </tbody>
    </table>
  </div>

  <h2 bind:this={sectionEls[3]}>{c.licTitle}</h2>
  <div class="card lic">
    <h3>{c.appLicTitle}</h3>
    <ul>{#each c.appLic as x}<li>{x}</li>{/each}</ul>
  </div>
  <div class="card lic">
    <h3>{c.dataLicTitle}</h3>
    {#each c.dataLic as x}<p>{x}</p>{/each}
  </div>
  <div class="card lic">
    <h3>{c.swTitle}</h3>
    <ul>{#each IS_IOS ? c.swIos : IS_ANDROID ? c.swAndroid : c.sw as x}<li>{x}</li>{/each}</ul>
  </div>
  {#if IS_NATIVE}
    <div class="card lic">
      <h3>{IS_IOS ? c.iosPrivacyTitle : c.androidPrivacyTitle}</h3>
      <ul>{#each IS_IOS ? c.iosPrivacy : c.androidPrivacy as x}<li>{x}</li>{/each}</ul>
      <p class="dl"><a href={DESKTOP_DOWNLOAD} target="_blank" rel="noopener">{t("downloadDesktop")}</a></p>
    </div>
  {:else if IS_WEB}
    <div class="card lic">
      <h3>{c.webPrivacyTitle}</h3>
      <ul>{#each c.webPrivacy as x}<li>{x}</li>{/each}</ul>
      <p class="dl">{c.desktopLead} <a href={DESKTOP_DOWNLOAD} target="_blank" rel="noopener">{t("downloadDesktop")}</a></p>
    </div>
  {:else}
    <p class="muted foot">{c.privacy}</p>
  {/if}
</section>

<style>
  .about {
    max-width: 920px;
  }
  .hero {
    display: flex;
    gap: 18px;
    align-items: center;
    padding: 18px 20px;
    border-radius: 12px;
    background: var(--brand-bg);
    color: var(--brand-ink);
    box-shadow: var(--shadow);
  }
  .hero img {
    border-radius: 16px;
    background: #fff;
    flex: none;
  }
  .hero h1 {
    font-family: var(--serif);
    margin: 0 0 2px;
    font-size: 1.6rem;
    line-height: 1.2;
  }
  .tag {
    opacity: 0.9;
    font-size: 0.92rem;
  }
  .vers {
    margin-top: 8px;
    display: flex;
    flex-wrap: wrap;
    gap: 6px 18px;
    font-size: 0.82rem;
    opacity: 0.92;
  }
  .hero-links {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 14px 0 0;
  }
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 8px 14px;
    border-radius: 8px;
    border: 1px solid var(--line);
    background: var(--surface);
    color: var(--accent);
    font-weight: 600;
    font-size: 0.92rem;
    text-decoration: none;
  }
  .btn.primary {
    background: var(--accent);
    border-color: var(--accent);
    color: var(--surface); /* trắng ở giao diện sáng; nền tối ở giao diện tối (nút xanh nhạt, chữ trắng khó đọc) */
  }
  .hero-links button.btn {
    font: inherit;
    font-weight: 600;
    font-size: 0.92rem;
    cursor: pointer;
  }
  /* Thẻ tải (UC-W16) */
  .dl-card {
    margin: 14px 0 4px;
    padding: 20px 22px 16px;
    scroll-margin-top: 12px;
    background: linear-gradient(160deg, var(--accent-soft), var(--surface) 55%);
  }
  .dl-card h2 {
    margin: 0 0 6px;
    padding: 0;
    border: 0;
    font-size: 1.25rem;
  }
  .dl-card .dl-lead {
    margin: 0;
    max-width: 68ch;
    color: var(--ink-2);
  }
  .dl-groups {
    display: flex;
    flex-direction: column;
    gap: 22px;
    margin: 18px 0 12px;
  }
  .dl-group.first {
    order: -1;
  }
  .group-title {
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 0 0 10px;
    font-family: inherit;
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.07em;
    text-transform: uppercase;
    color: var(--ink-3);
  }
  .apps {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 14px;
  }
  .app {
    display: flex;
    gap: 16px;
    align-items: flex-start;
    min-width: 0;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 16px 18px;
    box-shadow: var(--shadow);
  }
  .app.first {
    order: -1;
  }
  .app.mine {
    border-color: var(--accent);
    box-shadow: 0 0 0 1px var(--accent), var(--shadow);
  }
  .app-body {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
  }
  .app-head {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .app h4 {
    margin: 0;
    font-size: 1.08rem;
  }
  .mine-tag {
    font-size: 0.72rem;
    font-weight: 700;
    color: var(--accent);
    background: var(--accent-soft);
    border-radius: 999px;
    padding: 2px 9px;
    white-space: nowrap;
  }
  .dl-card .meta {
    margin: 2px 0 12px;
    color: var(--ink-3);
    font-size: 0.85rem;
  }
  .dl-card .small {
    font-size: 0.86rem;
    line-height: 1.5;
  }
  .app .small {
    margin: 10px 0 0;
  }
  .badge {
    display: inline-block;
    border-radius: 9px;
  }
  .badge img {
    display: block;
    height: 44px;
    width: auto;
  }
  .badge:hover img {
    filter: brightness(1.15);
  }
  .btn.get {
    padding: 0 18px;
    min-height: 44px;
    border-radius: 9px;
  }
  .qr {
    margin: 0;
    flex: none;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    width: 104px;
    color: var(--ink-3);
    font-size: 0.72rem;
    text-align: center;
    line-height: 1.3;
  }
  .qr img {
    box-sizing: content-box;
    display: block;
    background: #fff;
    padding: 7px;
    border: 1px solid var(--line);
    border-radius: 10px;
  }
  .how {
    margin-top: 10px;
    width: 100%;
    font-size: 0.86rem;
  }
  .how summary {
    cursor: pointer;
    color: var(--accent);
    font-weight: 600;
    width: fit-content;
  }
  .how[open] summary {
    margin-bottom: 4px;
  }
  .dl-card .note {
    background: var(--accent-soft);
    border-radius: 8px;
    padding: 8px 10px;
  }
  .dl-card .rel {
    margin: 10px 0 0;
  }
  .dl-card .tm {
    margin: 14px 0 0;
    padding-top: 10px;
    border-top: 1px solid var(--line);
    font-size: 0.72rem;
    line-height: 1.45;
    color: var(--ink-3);
  }
  @media (max-width: 560px) {
    .dl-card {
      padding: 16px 14px 12px;
    }
    .apps {
      grid-template-columns: minmax(0, 1fr);
    }
    .app {
      padding: 14px;
    }
    .qr {
      display: none;
    }
  }
  .dl-card .cmd {
    display: block;
    max-width: 100%;
    box-sizing: border-box;
    white-space: normal; /* code toàn cục là nowrap: dòng lệnh dài sẽ nới cột lưới của cả trang */
    overflow-wrap: anywhere;
    font-family: var(--mono);
    font-size: 0.8rem;
    background: var(--surface-2);
    border: 1px solid var(--line);
    border-radius: 6px;
    padding: 6px 8px;
    user-select: all;
  }
  .intro {
    margin: 16px 0 10px;
    line-height: 1.6;
  }
  .toc {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 8px 0 6px;
  }
  .toc button {
    border: 1px solid var(--line);
    background: var(--surface);
    color: var(--accent);
    border-radius: 999px;
    padding: 5px 12px;
    font: inherit;
    font-size: 0.85rem;
    cursor: pointer;
  }
  .toc button:hover {
    background: var(--accent-soft);
  }
  h2 {
    font-family: var(--serif);
    font-size: 1.3rem;
    margin: 28px 0 8px;
    padding-bottom: 6px;
    border-bottom: 2px solid var(--accent-soft);
    scroll-margin-top: 12px;
  }
  h3 {
    margin: 0 0 6px;
    font-size: 1rem;
    color: var(--accent);
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 14px 16px;
    box-shadow: var(--shadow);
  }
  .card p {
    margin: 0 0 8px;
    line-height: 1.55;
  }
  .card ul {
    margin: 0;
    padding-left: 18px;
    line-height: 1.6;
  }
  .credit-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }
  .k {
    font-size: 0.72rem;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--ink-3);
    font-weight: 600;
    margin-bottom: 4px;
  }
  .k.sub {
    margin-top: 14px;
  }
  .author .name {
    font-family: var(--serif);
    font-size: 1.35rem;
    font-weight: 700;
    color: var(--ink);
  }
  .author a.name {
    display: inline-block;
    text-decoration: none;
  }
  .author a.name:hover {
    color: var(--accent);
    text-decoration: underline;
  }
  .author .contact {
    display: block;
    width: fit-content;
    font-size: 0.8rem;
    color: var(--accent);
    margin-bottom: 4px;
  }
  .author .role {
    color: var(--ink-2);
    font-size: 0.9rem;
  }
  .glance {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin-top: 12px;
  }
  .glance div {
    background: var(--surface-2);
    border-radius: 10px;
    padding: 10px 12px;
    display: flex;
    flex-direction: column;
  }
  .glance b {
    font-size: 1.25rem;
    color: var(--accent);
  }
  .glance span {
    font-size: 0.8rem;
    color: var(--ink-2);
  }
  .cards {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }
  .how {
    display: flex;
    flex-direction: column;
  }
  .how.wide {
    grid-column: 1 / -1;
  }
  .how p {
    font-size: 0.92rem;
  }
  .from {
    margin-top: auto;
    padding-top: 6px;
    border-top: 1px dashed var(--line);
    font-size: 0.8rem;
    color: var(--gw);
  }
  .from span {
    color: var(--ink-3);
  }
  .tbl {
    overflow-x: auto;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.88rem;
    background: var(--surface);
    border: 1px solid var(--line);
  }
  th,
  td {
    text-align: left;
    padding: 8px 10px;
    border-bottom: 1px solid var(--line);
    vertical-align: top;
  }
  th {
    background: var(--surface-2);
    font-weight: 600;
  }
  .url {
    font-family: var(--mono);
    font-size: 0.74rem;
    color: var(--ink-3);
    word-break: break-all;
    user-select: text;
  }
  .nowrap {
    white-space: nowrap;
  }
  .lic {
    margin-bottom: 12px;
  }
  .muted {
    color: var(--ink-3);
    font-size: 0.9rem;
  }
  .foot {
    margin: 6px 0 24px;
  }
  .dl {
    margin: 10px 0 0;
  }
  .dl a {
    color: var(--accent);
    font-weight: 600;
  }
  @media (max-width: 760px) {
    .credit-grid,
    .cards {
      grid-template-columns: 1fr;
    }
    .glance {
      grid-template-columns: 1fr 1fr;
    }
  }
</style>
