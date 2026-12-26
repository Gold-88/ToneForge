<div align="center">

<img src="Docs/banner.svg" alt="ToneForge — музична кузня / music forge" width="100%">

<br>

![Brave / Chrome](https://img.shields.io/badge/Brave-Chrome-46e08c?style=flat-square)
![UI](https://img.shields.io/badge/UI-UA%20%2F%20EN-a78bfa?style=flat-square)
![engine](https://img.shields.io/badge/engine-Rust%20%E2%86%92%20WASM-ff7a1a?style=flat-square)
![telemetry](https://img.shields.io/badge/telemetry-none-46e08c?style=flat-square)
![price](https://img.shields.io/badge/price-free-ffc233?style=flat-square)
[![stars](https://img.shields.io/github/stars/Gold-88/ToneForge?style=flat-square&color=ffc233)](https://github.com/Gold-88/ToneForge/stargazers)

🇺🇦 [Українська](#ua) · 🇬🇧 [English](#en)

Педалборд із 10 модулів для музики в браузері.<br>
A 10-module pedalboard for music in your browser.

</div>

## 📸 Скріншоти / Screenshots

<!-- Поклади у папку docs/screenshots/ три файли:
     popup-uk.png    — попап українською на тлі YouTube Music, спектр «до/після» живий
     pedalboard.png  — педалборд великим планом, частина педалей вимкнена, видно LED-стан
     popup-en.png    — той самий попап після перемикання на EN -->

<table>
  <tr>
    <td align="center"><img src="Docs/screenshots/popup-uk.png" width="270" alt="ToneForge popup — Ukrainian UI"></td>
    <td align="center"><img src="Docs/screenshots/pedalboard.png" width="270" alt="ToneForge pedalboard"></td>
    <td align="center"><img src="Docs/screenshots/popup-en.png" width="270" alt="ToneForge popup — English UI"></td>
  </tr>
  <tr>
    <td align="center"><sub>🇺🇦 Спектр «до / після»</sub></td>
    <td align="center"><sub>🎛 Педалборд, кожна педаль окремо</sub></td>
    <td align="center"><sub>🇬🇧 English interface</sub></td>
  </tr>
</table>

<a id="ua"></a>
## 🇺🇦 Українська

### Що це

ToneForge — розширення для Brave та Chrome, яке робить музику в браузері живою: чистий верх, щільний низ, повернута атака ударних і рівна гучність без відчуття «плоскості».

Усередині — педалборд із 10 модулів, як у гітариста. Кожна педаль вмикається й вимикається окремо, одним кліком, тож ти чуєш, що саме змінює звук.

Рушій обробки написаний на Rust і скомпільований у WASM. Уся робота відбувається локально на твоєму пристрої, у реальному часі. Жодних хмар, жодної телеметрії, жодних мережевих запитів — звук нікуди не надсилається й не записується.

**Безкоштовно. Без реклами. Без підписок.**

### Можливості

- 🎛 10 модулів-педалей — кожна вмикається незалежно, з LED-станом
- 📊 Живий спектр «до / після» — різницю не лише чути, а й видно
- 🎚 9 готових пресетів під жанри та задачу + власні, що запам'ятовуються між сесіями
- ⚖️ A/B без обману гучності — порівнюєш тембр, а не «гучніше = краще»
- 🔬 48 або 96 кГц і оверсемплінг 2× для нелінійних модулів
- 🛡 True-peak лімітер із 4× вимірюванням піків — без кліпінгу й хрипу
- 💾 Експорт пресета в JSON
- 🌐 24 мови інтерфейсу — вибір у шапці, перемикання миттєве, без перезавантаження
- 🔇 Плавне вимкнення — звук вкладки повертається без клацання
- 🔒 Працює через захоплення вкладки, а не через елемент плеєра — не залежить від того, як сайт виводить звук

### Встановлення

1. Завантаж `ToneForge.zip` зі сторінки [Releases](https://github.com/Gold-88/ToneForge/releases).
2. Розпакуй у постійну папку (наприклад `E:\ToneForge`) — браузер працюватиме прямо з неї, тому не видаляй її.
3. Відкрий `brave://extensions` або `chrome://extensions`.
4. Увімкни «Режим розробника».
5. Натисни «Завантажити розпаковане розширення» й вибери розпаковану папку.
6. Закріпи іконку ToneForge на панелі (пазл 🧩 → 📌).

Розширення поширюється готовим пакунком — збирати нічого не потрібно.
Скоро — у Chrome Web Store, тоді встановлення буде в один клік.

### Користування

1. Відкрий вкладку з музикою чи відео.
2. Клікни іконку ToneForge → «Увімкнути».
3. Обери пресет або вмикай педалі по одній — зміни чути одразу.
4. Свої налаштування збережи як пресет (назва + 💾). Останній стан і вибраний профіль запам'ятовуються автоматично.
5. A/B — миттєве порівняння з оригіналом, вирівняне за гучністю.

### Як обробляється звук

<img src="Docs/chain.svg" alt="Ланцюжок обробки ToneForge" width="100%">

Інфраниз прибирається, атака ударних повертається, тембр правиться трьома смугами й нахилом спектра, бруд у зоні 120–600 Гц знімається динамічно, верхні гармоніки синтезуються для прозорості, лампове насичення додає тіла, сцена вирівнюється й бас іде в моно, клей збирає мікс докупи, а true-peak лімітер тримає стелю.

Важливо й чесно: втрати в MP3/AAC незворотні. ToneForge не перетворює lossy на FLAC і не обіцяє повернути викинуті дані. Він синтезує верхні гармоніки, повертає атаку й прибирає бруд — це перцептивне покращення, яке чути одразу.

### Модулі

| Педаль | Що робить |
| --- | --- |
| SUB | зріз інфранизу, який забиває низ і хода колонок |
| PUNCH | повертає атаку ударних, яку з'їли лімітери гучних мастерів |
| TONE | три смуги: низька полиця, presence-дзвін, верхня полиця |
| TILT | нахил спектра одним повзунком: більше тіла або більше повітря |
| MUD | динамічно прибирає мутність лише коли в зоні справді тісно |
| AIR | синтез верхніх гармонік — прозорість і дзвінкість втрачених верхів |
| WARM | м'яке лампове насичення: тіло й щільність без агресії |
| FIELD | ширина сцени та бас у моно для реальної акустики |
| GLUE | повільний компресор-клей, що збирає мікс докупи |
| LIMIT | true-peak лімітер із 4× вимірюванням піків: стеля без кліпінгу |

### Параметри

| Модуль | Параметр | Діапазон |
| --- | --- | --- |
| SUB | зріз інфранизу | 5–120 Гц |
| TONE | низькі / середина / високі | −12…+12 дБ |
| TONE | полиця низу | 40–250 Гц |
| TONE | центр смуги | 200–5000 Гц |
| TONE | ширина смуги (Q) | 0.3–3.0 |
| TONE | полиця верху | 3–14 кГц |
| TILT | нахил бас ↔ верх | −6…+6 дБ |
| MUD | прибрати бруд | 0–100 % |
| MUD | зона бруду | 120–600 Гц |
| AIR | прозорість | 0–100 % |
| AIR | від частоти | 2–9 кГц |
| WARM | насичення | 0–100 % |
| WARM | підміс | 0–100 % |
| PUNCH | атака | 0–100 % |
| FIELD | ширина сцени | 0–200 % |
| FIELD | бас у моно | увімк / вимк |
| FIELD | моно нижче | 40–300 Гц |
| GLUE | поріг клею | −36…0 дБ |
| GLUE | стиснення | 1–4 :1 |
| GLUE | відновлення | 60–600 мс |
| GLUE | компенсація | 0–12 дБ |
| LIMIT | стеля | −12…0 дБ |
| LIMIT | відновлення | 20–400 мс |
| — | частота дискретизації | 48 / 96 кГц |
| — | оверсемплінг | 2× |
| — | A/B | увімк / вимк |

### Пресети

9 готових пресетів під жанри та задачу — від прозорого покращення до відновлення звучання втратних MP3/AAC. Плюс власні: зберігаються під своєю назвою й переживають закриття браузера. Будь-який пресет можна вивантажити в JSON.

<!-- За бажанням додай сюди таблицю з назвами своїх 9 пресетів. -->

### Приватність

ToneForge не збирає, не зберігає на серверах і не передає третім сторонам жодних даних. Аудіо обробляється локально в пам'яті пристрою й не записується. У локальному сховищі браузера лишаються тільки твої параметри, пресети, вибраний профіль, мова та частота дискретизації — їх можна видалити разом із розширенням.

Мережевих запитів розширення не виконує. Host-дозволи не запитуються. Віддалений код не використовується: уся логіка й WASM-модуль запаковані всередину. Посилання на сайт автора та на підтримку відкриваються лише за явним натисканням.

Дозволи: `tabCapture` (отримати звук вкладки після натискання кнопки), `offscreen` (аудіоконтекст не може жити у фоновому service worker у Manifest V3), `activeTab` (визначити поточну вкладку в момент кліку), `storage` (зберегти налаштування локально).

### Що далі

- [ ] Публікація в Chrome Web Store
- [ ] Автопресет на кожен сайт
- [ ] Гарячі клавіші для A/B і пресетів
- [ ] Імпорт пресетів і обмін ними

<a id="en"></a>
## 🇬🇧 English

### What it is

ToneForge is a Brave / Chrome extension that makes music in your browser feel alive: clean top, solid low end, restored drum attack and even loudness without flatness.

Inside is a 10-module pedalboard, like a guitarist's. Every pedal switches on and off independently with one click, so you hear exactly what changes the sound.

The processing engine is written in Rust and compiled to WASM. Everything runs locally on your device, in real time. No cloud, no telemetry, no network requests — your audio is never uploaded or recorded.

**Free. No ads. No subscriptions.**

### Features

- 🎛 10 pedal modules — each switches independently, with an LED state
- 📊 Live before / after spectrum — hear the difference and see it
- 🎚 9 built-in presets by genre and task, plus your own, remembered between sessions
- ⚖️ Level-honest A/B — compare timbre, not “louder = better”
- 🔬 48 or 96 kHz sample rate and 2× oversampling for nonlinear modules
- 🛡 True-peak limiter with 4× peak measurement — no clipping, no harshness
- 💾 Preset export to JSON
- 🌐 24 interface languages — pick in the header, switches instantly, no reload
- 🔇 Smooth stop — tab audio returns with no click
- 🔒 Works by capturing the tab, not the player element — independent of how a site outputs sound

### Install

1. Download `ToneForge.zip` from the [Releases](https://github.com/Gold-88/ToneForge/releases) page.
2. Unpack it into a permanent folder (for example `E:\ToneForge`) — the browser runs it from there, so keep the folder.
3. Open `brave://extensions` or `chrome://extensions`.
4. Enable Developer mode.
5. Click Load unpacked and select the unpacked folder.
6. Pin the ToneForge icon to the toolbar (puzzle 🧩 → 📌).

The extension ships as a ready-made package — nothing to build.
Coming to the Chrome Web Store soon, then it will be a one-click install.

### Usage

1. Open a tab with music or video.
2. Click the ToneForge icon → Enable.
3. Pick a preset or switch pedals on one at a time — changes are audible immediately.
4. Save your own profile (name + 💾). The last state and the applied preset are remembered automatically.
5. A/B gives an instant, level-matched comparison against the original.

### How the sound is processed

<img src="Docs/chain.svg" alt="ToneForge signal chain" width="100%">

Subsonic rumble is removed, drum attack is restored, tone is shaped by three bands and a spectral tilt, mud in the 120–600 Hz zone is cleared dynamically, upper harmonics are synthesized for clarity, tube-style saturation adds body, the stage is aligned and bass goes mono, glue holds the mix together, and the true-peak limiter keeps the ceiling.

An honest note: MP3/AAC losses are irreversible. ToneForge does not turn lossy audio into FLAC and does not claim to recover discarded data. It synthesizes upper harmonics, restores attack and clears mud — a perceptual improvement you hear immediately.

### Modules

| Pedal | What it does |
| --- | --- |
| SUB | subsonic cut that frees the low end and speaker excursion |
| PUNCH | restores drum attack eaten by loud-master limiters |
| TONE | three bands: low shelf, presence bell, high shelf |
| TILT | spectral tilt with one slider: more body or more air |
| MUD | clears mud dynamically, only when the zone really gets crowded |
| AIR | upper harmonic synthesis — clarity and sparkle of lost highs |
| WARM | gentle tube saturation: body and density without aggression |
| FIELD | stereo width and mono bass for real speakers |
| GLUE | slow glue compressor that holds the mix together |
| LIMIT | true-peak limiter with 4× peak measurement: a ceiling without clipping |

### Parameters

| Module | Parameter | Range |
| --- | --- | --- |
| SUB | subsonic cut | 5–120 Hz |
| TONE | low / mid / high | −12…+12 dB |
| TONE | low shelf | 40–250 Hz |
| TONE | band center | 200–5000 Hz |
| TONE | band width (Q) | 0.3–3.0 |
| TONE | high shelf | 3–14 kHz |
| TILT | tilt bass ↔ top | −6…+6 dB |
| MUD | mud removal | 0–100 % |
| MUD | mud zone | 120–600 Hz |
| AIR | clarity | 0–100 % |
| AIR | from frequency | 2–9 kHz |
| WARM | drive | 0–100 % |
| WARM | mix | 0–100 % |
| PUNCH | attack | 0–100 % |
| FIELD | stereo width | 0–200 % |
| FIELD | mono bass | on / off |
| FIELD | mono below | 40–300 Hz |
| GLUE | glue threshold | −36…0 dB |
| GLUE | ratio | 1–4 :1 |
| GLUE | release | 60–600 ms |
| GLUE | makeup | 0–12 dB |
| LIMIT | ceiling | −12…0 dB |
| LIMIT | release | 20–400 ms |
| — | sample rate | 48 / 96 kHz |
| — | oversampling | 2× |
| — | A/B | on / off |

### Presets

9 built-in presets by genre and task — from transparent enhancement to restoring the feel of lossy MP3/AAC. Plus your own: saved under a name and surviving a browser restart. Any preset can be exported to JSON.

### Privacy

ToneForge does not collect, store on servers, or share any personal data. Audio is processed locally in device memory and never recorded. Only your parameters, presets, applied profile, interface language and sample rate are kept in the browser's local storage — they disappear when you remove the extension.

The extension makes no network requests. No host permissions are requested. No remote code is used: all logic and the WASM module are packed inside. Author and support links open only on an explicit user click.

Permissions: `tabCapture` (get the tab's audio after you press the button), `offscreen` (an audio context cannot live in a Manifest V3 background service worker), `activeTab` (identify the current tab at click time), `storage` (keep your settings locally).

### What's next

- [ ] Chrome Web Store release
- [ ] Per-site automatic presets
- [ ] Hotkeys for A/B and presets
- [ ] Preset import and sharing

<div align="center">

<h2>☕ Підтримати проєкт / Support the project</h2>

<img src="Docs/icon.svg" width="72" alt="ToneForge">

ToneForge нічого не коштує і нічого не продає.<br>
ToneForge costs nothing and sells nothing.

Це просто безкоштовна річ, зроблена для себе й для людей. Якщо вона зробила твою музику кращою — кава буде дуже доречі 😉<br>
It is simply a free thing made for myself and for people. If it made your music better — a coffee is always welcome 😉

<table>
  <tr>
    <td align="center" width="50%">
      <b>₿ Bitcoin (BTC)</b><br><br>
      <img src="extension/btc.png" width="210" alt="Bitcoin (BTC) QR"><br>
      <code>3NoUjHyCrVTspf5VNjb3vPMC8N9tJ1A9zY</code>
    </td>
    <td align="center" width="50%">
      <b>🏦 Monobank</b><br><br>
      <img src="extension/qr-code_banka.png" width="210" alt="Monobank QR"><br>
      <a href="https://send.monobank.ua/jar/31JuRGNfjW"><b>Відкрити банку / Open the jar ↗</b></a><br><br>
      <code>4874 1000 3677 5800</code>
    </td>
  </tr>
</table>

[![Codeberg](https://img.shields.io/badge/Codeberg-gold88-46e08c?style=flat-square&logo=codeberg&logoColor=white)](https://codeberg.org/gold88/)
[![GitHub](https://img.shields.io/badge/GitHub-Gold--88%2FToneForge-ffb347?style=flat-square&logo=github&logoColor=black)](https://github.com/Gold-88/ToneForge)

<sub>Дякую за підтримку · Thanks for your support 🔥</sub><br>
<sub>© 2026 Gold-88 · Безкоштовно / Free</sub>

</div>
