<p align="center">

  <a href="README.md"><img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-555555?style=flat-square" alt="Tiếng Việt" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/Language-English-0067C0?style=flat-square" alt="English" /></a>
</p>

# TelKey™ v4.5.2 — Set It & Forget It Bilingual Telex Companion (100% Offline Local)

> **v4.5.2:** Clean Vietnamese-first defaults (`sex → sẽ`, `cow → cơ`), cleaner self-pruning habit learning, suggestion-only slip rescue (`[Tab]`), and broader late-Space rollover recovery (`cuarm ình → của mình`, `cuart ao → của tao`, `truownfgh owpj → trường hợp`).

[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078D4?logo=windows)](https://github.com/HugoNguyenAn/TelKey/releases/latest)
[![Offline](https://img.shields.io/badge/Network-0%20Connections%20(Offline)-107C10)](#100-offline-proof--zero-telemetry)
[![License](https://img.shields.io/badge/License-Freeware%20EULA%20(%C2%A9%20HugoNguyenAn)-blue)](LICENSE.txt)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/hugonguyenan)

**TelKey™** is **the only IME you can truly set it & forget it — a companion that understands you.** Type for just **3 days** so TelKey learns your habits offline, and stop worrying about switching to `EN` or wrong diacritics — **clean English even while Vietnamese (`V`) mode stays active**, smart `[Tab]` chips, **local Typing Insights & 12-week Heatmap**, **Vietnamese Tet 2027 theme**, and **100% offline privacy**.

> [!NOTE]
> **TelKey™** is free for personal, educational, and everyday use by **HugoNguyenAn** (see [`LICENSE.txt`](LICENSE.txt)). If you find it helpful, feel free to buy a coffee below!

> [!WARNING]
> **SOLE OFFICIAL DOWNLOAD SOURCE: [`github.com/HugoNguyenAn/TelKey/releases`](https://github.com/HugoNguyenAn/TelKey/releases)**
> **TelKey™ has NO standalone download website anywhere** (no `.com`, `.vn`, `.net`, `.io`, landing page, or third-party mirror). Any other source offering TelKey™ is unauthorized and may be counterfeit or contain malware.
> 🚨 Found a fake site? **[Report it fast on GitHub](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** · **[Anti-Fake & Takedown Protocol (`docs/FAKE_SITE_PROTOCOL.md`)](docs/FAKE_SITE_PROTOCOL.md)**

---

## Interface Preview & Live Demo (Full HD)

![TelKey v4.5.2 Showcase Hero (Full HD)](docs/showcase-hero.png)

### Side-by-Side Bilingual Typing Preview (ref. UniKey 4.6 RC2)

![Live Demo illustrating bilingual typing](docs/showcase-live-demo.gif)

*Full interactive demo (virtual mechanical keyboard, dark/light toggle, key sounds, 6 scenarios, radar chart): download/open [`TelKey_Showcase.html`](TelKey_Showcase.html) locally (100% offline, zero external CDNs).*

---

## Signature Feature: Seamless Bilingual Typing & Local Habit Learning

[![Bilingual Typing & Smart Local Learning — Full HD](docs/showcase-autolearn.png)](docs/showcase-autolearn.png)

> **Stay in `V` mode and still type clean English.** Whether you mix Vietnamese with English at work (`đang review code xong deploy`), write variable names, or chat fast, TelKey reads surrounding context to preserve English words naturally — **dramatically reducing `V ↔ E` switching**.

| Mechanism | Everyday Experience (100% On Your PC) |
|---|---|
| 🌐 **Seamless bilingual typing** | Keep `V` mode on and type English or technical terms cleanly without mangled accents. |
| 🧠 **Personal phrase memory** | Remembers your favorite phrases locally; **Pin / Review / Delete** and back up via **`.telkeydb`**. |
| ✨ **Accent restore & 2–3 word fixes** | Fast accentless typing or minor slips are restored naturally from sentence context. |
| ⌨️ **`[Tab]` Chip & Backspace companion** | Fixing a word with Backspace or hitting an ambiguous pair pops a subtle suggestion chip (**5 frequency levels**). |
| 🎛️ **One-tap presets & per-app rules** | Switch between Balanced, Minimal, Chat, Office, and Developer presets; customize rules per application. |
| 🛡️ **Privacy filter & gentle decay** | Automatically skips passwords, URLs, emails, and numbers; unused items fade out cleanly. |
| 🧩 **Smart punctuation context reset (`.` / `,`)** | Understands clause and sentence boundaries to **stop wrong diacritics from spilling across an entire sentence**, with flicker-free English typing and **ALL-CAPS** Vietnamese protection. |

---

### Real Windows UI v4.2.0 (Light, Dark & Vietnamese Tet · Typing Insights & Heatmap · 0-Connection Audit)

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/app-general-dark.png"><img src="docs/app-general-dark.png" alt="TelKey v4.2.0 Dark Mode" width="100%" /></a><br/>
      <sub><b>General — Dark Mode</b> · <b>Quick Setup</b> right at the top</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/app-general-light.png"><img src="docs/app-general-light.png" alt="TelKey v4.2.0 Light Mode" width="100%" /></a><br/>
      <sub><b>General — Light Mode</b> · Click image for Full HD</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/app-habits-dark.jpg"><img src="docs/app-habits-dark.jpg" alt="TelKey v4.2.0 Learning &amp; Habits Tab" width="100%" /></a><br/>
      <sub><b>Learning &amp; Habits (sample data):</b> Presets, <code>[Tab]</code> Chip frequency, Personal Memory &amp; <code>.telkeydb</code></sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/app-privacy-dark.png"><img src="docs/app-privacy-dark.png" alt="Live Network Audit: 0 active connections" width="100%" /></a><br/>
      <sub><b>About &amp; Privacy:</b> Live OS audit confirms <b>0 TCP/UDP connections</b> + SHA-256 + password protection</sub>
    </td>
  </tr>
</table>

### v4.2.0 Technical Benchmark (642 Cases & Win32 SendInput — ref. UniKey 4.6 RC2)

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/showcase-benchmark.png"><img src="docs/showcase-benchmark.png" alt="Benchmark v4.2.0 & 7-Axis Radar Chart" width="100%" /></a><br/>
      <sub><b>642-Case Benchmark (v4.2.0): 87.56/100</b> (+8.25 vs UniKey-Simple 79.31 · Core VN <b>40/40</b> · <b>57%</b> fewer manual fixes: 49 → 21)</sub>
    </td>
    <td align="center" width="50%">
      <a href="docs/showcase-matrix.png"><img src="docs/showcase-matrix.png" alt="Feature Comparison & Live RAM v4.2.0" width="100%" /></a><br/>
      <sub><b>Feature Overview &amp; Live RAM:</b> <code>SendInput</code> live <b>46/54 (85.2%)</b> · ref. UniKeyNT.exe <b>14/54 (25.9%)</b> · Tray idle: ~39–52 MB WS (trimmed ~33.2 MB) · Settings open: <b>193.4 MB</b> (CPU 0.1%, Net 0 Mbps)</sub>
    </td>
  </tr>
</table>

| Benchmark (Dec 30, 2026) | Ref. UniKey 4.6 RC2 *(Build 230919)* | **TelKey v4.2.0** | Transparent Note |
|---|---:|---:|---|
| **642-Case Production Engine Score** | 79.31 / 100 | **87.56 / 100** *(+8.25)* | Up from 86.86 in v2.10 (`Default`: 87.46) |
| **Live Win32 `SendInput` (54 Cases)** | 14 / 54 *(25.9%)* | **46 / 54 *(85.2%)*** | Sequential live runs on the same real PC (no conflicting hooks) |
| **English Words in `V` Mode** | 427/469 *(91.0%)* | **450/469 *(95.9%)*** | **18/19** remaining misses offer a `[Tab]` chip |
| **Core Vietnamese (`aaa/eee/ooo/ddd`...)** | 37/40 model *(live passes 4 escapes)* | **40/40 *(100%)*** | Up from 37/40 in v2.10 |
| **Manual Corrections Needed (811 units)** | 49 | **21 *(−57%)*** | Down from 24 in v2.10 |
| **EN Plural `-s` & Pattern-Aware** | 12/23 *(52.2%)* | **20/23 *(87.0%)*** | Protects `rests`, `resets`, `hers`, `rusts` |
| **2–3 Word Compound Auto-Fix** | 6/40 *(15%)* | **14/40 *(35%)*** | 1-key `Backspace` undo |
| **Full-Hook Latency / Live Idle RAM** | **14.9 MB WS / 3.0 MB Priv** | avg **18.89 µs/key** · idle **31.0 MB WS / 49.4 MB Priv** | Settings UI open: ~147–209 MB |

#### 17,849-Word Bilingual Benchmark (v4.2.0 — Dec 30, 2026 vs Open-Source IME Reference)

> **1,937/1,937 unit tests PASS** · `TinyAI v2`: **39.7 ns/lookup** · `TinyAI v3`: **1.11 µs/call** · 17,849 words: **99.69%** *(**7 fewer errors** vs v4.0.0: `62 → 55` · **`−32.9%` errors** vs reference `82`)*

| Suite (words) | **TelKey v4.2.0** | Open-Source Bilingual IME *(ref.)* | Accuracy Δ |
|---|---:|---:|---:|
| `vi_standard_spoken` (4,713) | **99.98%** *(1 wrong)* | 99.92% *(4 wrong)* | **+0.06%** |
| `en_single_words` (2,998) | **99.83%** *(5 wrong)* | 99.37% *(19 wrong)* | **+0.46%** |
| `hard_cs_stress` (336) | **98.81%** *(4 wrong)* | 98.81% *(4 wrong)* | **0.00%** |
| `vsec_real_vi` (6,120) | **99.44%** *(34 wrong)* | 99.36% *(39 wrong)* | **+0.08%** |
| `community_telex` (177) | **96.05%** *(7 wrong)* | 92.09% *(14 wrong)* | **+3.96%** |
| `mixed_anh_viet_heldout` (1,087) | **99.72%** *(3 wrong)* | 99.91% *(1 wrong)* | −0.19% |
| `en_sentences` (2,418) | **99.96%** *(1 wrong)* | 99.96% *(1 wrong)* | **0.00%** |
| **TOTAL (17,849 words)** | **99.69% *(55 wrong · 3.08/1k)*** | 99.54% *(82 wrong · 4.59/1k)* | **−32.9% errors** |

> **Scope & methodology:** `1,458` test items (`17,849` words: 2–21 word sentences with punctuation/proper nouns, real-world VSEC corpus, EN–VI code-switching & community edge cases), run as a **deterministic pass (fixed seed, clean context reset per item)** directly against the Windows 64-bit production engine on the same PC. Sample prompts: *“tôi vừa deploy server mới lên cloud xong”*, *“anh cho em xin deadline của Teams với”*, *“lúc 10:30, bà cụ và ca sĩ gói 25 bộ ấm chén… ở Bình Định”*. *(`vi_standard_spoken` combines `240` standard + `242` conversational Vietnamese sentences = `4,713` words, `1` error.)*

> *Note:* **UniKey** (by **Phạm Kim Long**, `unikey.org`) is native C++ so it uses significantly less RAM — both tools target different scopes. TelKey is independent, unaffiliated, and does not replace the UniKey brand.

---

## One-Click Install

[![Download TelKeySetup v4.5.2](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_TelKeySetup--v4.5.2.exe-0067C0?style=for-the-badge)](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/TelKeySetup-v4.5.2.exe)

1. Click the blue button above to download **`TelKeySetup-v4.5.2.exe`** directly (no extraction required).
2. Double-click the downloaded installer.
   > [!IMPORTANT]
   > **If Windows SmartScreen appears ("Windows protected your PC"):** Because community builds are unsigned (no commercial EV code-signing certificate yet), verify the SHA-256 hash below, then click **More info → Run anyway**.
3. Keep the default options (Start Menu shortcut, launch with Windows) → click **Install** → **Launch TelKey now**.

---

## Portable Build & SHA-256 Verification

- **Portable (`.zip`, includes 1-click auto-updater):** [`TelKey-v4.5.2-full-win64.zip`](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/TelKey-v4.5.2-full-win64.zip)
- **All Releases:** [github.com/HugoNguyenAn/TelKey/releases](https://github.com/HugoNguyenAn/TelKey/releases)
- **Integrity Checksums:** [`SHA256SUMS.txt`](https://github.com/HugoNguyenAn/TelKey/releases/latest/download/SHA256SUMS.txt)

Verify integrity in PowerShell before running:

```powershell
Get-FileHash .\TelKeySetup-v4.5.2.exe -Algorithm SHA256
# Compare directly against SHA256SUMS.txt on the Release page
```

---

## 💬 Feedback & Bug Reports

- 👉 **[Submit Feedback / Bug Report via Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfDXeFNISxD6xQRvgOCSa7WI3XZI6mOh6XFr5U9irfyv3cuYg/viewform)**
- 👉 **[Open a GitHub Issue (Bug / Feature)](https://github.com/HugoNguyenAn/TelKey/issues/new/choose)**
- 🚨 **[Report Fake / Impersonation Site Fast](https://github.com/HugoNguyenAn/TelKey/issues/new?template=fake-site-report.yml)** · full protocol in **[`docs/FAKE_SITE_PROTOCOL.md`](docs/FAKE_SITE_PROTOCOL.md)**
- 🔒 **Private Security / DMCA Reports:** see [`SECURITY.md`](SECURITY.md)

*Tip:* Inside TelKey → **About & Privacy**, click **Copy & Open Feedback Form** to quickly copy your Windows/TelKey version (zero keystrokes included).

---

## ☕ Buy Me a Coffee

TelKey™ is released **free** for personal use. If it saves you time and frustration, feel free to support **HugoNguyenAn**:

<table>
  <tr>
    <td align="center" width="220">
      <img src="docs/donate_qr.jpg" alt="QR Support TelKey (Vietnam)" width="170" /><br/>
      <sub><b>Vietnam:</b> Scan QR to tip any amount!</sub>
    </td>
    <td valign="top">
      <p><b>International Users:</b> Support via PayPal / card:</p>
      <p>
        <a href="https://ko-fi.com/hugonguyenan" target="_blank">
          <img src="https://img.shields.io/badge/Ko--fi-Support%20Hugo%20Nguyen%20An-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
        </a>
      </p>
      <p><i>Direct link: <a href="https://ko-fi.com/hugonguyenan">ko-fi.com/hugonguyenan</a> — Thank you for fueling future TelKey updates &amp; upcoming apps!</i></p>
    </td>
  </tr>
</table>

---

## Key Highlights in TelKey™ v4.5.2

- **🇻🇳 Clean Vietnamese-First Defaults (`v4.5.2`):** Unlearned ambiguous pairs default cleanly to Vietnamese (`sex → sẽ`, `cow → cơ`, `car → cả`), with instant `[Tab]` toggle to English anytime; high-frequency English words colliding with rare Vietnamese syllables (`air`, `host`, `her`, `SaaS`) stay intact.

- **🧠 Cleaner, Self-Pruning Habit Learning (`v4.5.2`):** Immediate Backspace within 3 seconds cancels passive learning so typos never stick; stale learning entries cool down over active typing; repeatedly ignored `[Tab]` suggestions stop nagging; rejected typos stay blocked.

- **🛡️ Safe Slip Rescue & Late-Space Recovery (`v4.5.2`):** Slip suggestions are strictly optional `[Tab]` chips (never silent rewrites), with broader late-Space recovery (`cuarm ình → của mình`, `cuart ao → của tao`, `truownfgh owpj → trường hợp`, `vojngh ay → vọng hay`) and out-of-order `chwo → chơ`, `thwo → thơ`, `nhwo → nhơ`, `trwo → trơ`.

- **⚡ Sub-Second Keyboard Capture Recovery (`v4.4.10`):** Detects and reconnects in under 1 second (previously 8–23 seconds) if the OS temporarily pauses keyboard capture — eliminating long streaks of raw English mid-sentence. Verifies live state before reconnecting so active words are never cut off, and cleanly drops incomplete drafts instead of merging them half-way.

- **🛡️ No More Silent Rewrites (`v4.4.9`):** Fast-typing suggestions now appear only as an optional `[Tab]` chip. Correct words such as `được`, `chứ`, `gõ`, and `lại` are never auto-replaced with `uược`, `hứ`, `gox`, or `laji` when pressing `Space`.

- **⌨️ Stable Typing, No More On-and-Off Capture (`v4.4.9`):** The keyboard capture is optimized so it is no longer skipped mid-sentence during fast typing; common words such as `không`, `gõ`, `nguyễn`, `chẳng`, `gì`, and `được` are handled consistently.

- **🇻🇳 Clear Telex Stays Intact (`v4.4.7`):** `chaa → châ`, `chaajm → chậm`, and `CHAAJM → CHẬM` are preserved even after pressing `Space`, instead of being rewritten to `cha`, `chà`, `chân`… Older habits can no longer override an unambiguous Telex sequence, while useful fast-typing fixes such as `hieju → hiệu` still work.

- **⌨️ Adjacent `c↔x` & `f↔d` Slip Absorption with 2-Way `[Tab]` Revert (`v4.4.6`):** Brushing a neighboring key while typing fast no longer flashes broken raw text (`goxc/gocx → gõ`, `hojcx/hojxc → học`, `mafd/madf → mà`, `bafd → bà`, `gafd → gà`, `vafd → và`, `lafmd → làm`, `chuwcx → chữ`, `sawnxc → sẵn`, `truwowcsx → trước`, `giowfd → giờ`), and **`[Tab]`** always toggles back and forth to the raw text anytime.

- **🇻🇳 Out-of-Order `gi + w + o → giơ` & Non-Destructive Space-Miss Splitting (`v4.4.6`):** Both `giowis`/`giowsi` and `giwois`/`giwosi` output **`giới`** (`giwof → giờ`, `giwor → giở`, `giwox → giỡ`, `giwoj → giợ`, `giwoif/giwofi → giời`). Prioritizes splitting over deleting a letter (`dduowjck → được k`, `dudowjck → được k`, `dduowjck o → được ko`, `dduowjcko → được ko`), rescues late-Space rollover (`cuarm ình → của mình`, reversible via `[Tab]`), and enables fast-typing slip rescue inside Antigravity chat (also enabled by default in VS Code/Terminals).

- **🔄 Fixed `[Tab]` Continuation & `Esc` Reset (`v4.4.3`):** Switching a word from Vietnamese to English via `[Tab]` (e.g. `mã → max`) now keeps English locked as you keep typing (`max+TAB+imum → maximum`, no more `mãimum` or scrambled letters). Pressing `Esc` to dismiss cleanly resets the typing buffer.

- **🇻🇳 Out-of-Order `ua + w → ưa` & Missed-Space Splitting (`v4.4.3`):** Both `chuwa` and `chuaw` output **`chưa`** (`muaw→mưa`, `xuaw→xưa`, `dduaw→đưa`, keeping `quawng→quăng`). Automatically splits accidental missed-Space joins after accented Vietnamese syllables (`dduowjcko → được ko`, `dudowjcko → được ko`, `dduowjckhoong → được không`, `dduowcjchuwa → được chưa`, `dduowcjdc → được đc`) without touching English words (`black`, `check`, `tokyo`). Hardens keyboard hook stability against brief CPU hiccups and blocks risky 2-char auto-retypes (`oc → có`).

- **🇻🇳 Smooth `-uêch` & `-uych` Typing (`v4.4.2`):** Fixes Vietnamese syllables ending in `-uêch` and `-uych` (`nguệch ngoạc`, `tuếch`, `khuếch`, `huếch`, `chuệch`, `xuệch`, `quếch`, `huỵch`, `uỵch`, `huých`, `quých`...) across every keystroke order (`ngueecjh`, `ngueejch`, `ngueechj`, `nguejech`, `nguechej`...) while keeping English words (`tycoon`, `mycroft`, `sycamore`, `guest`, `dude`, `queue`) 100% intact.

- **🤝 Zero-Surprise `[Tab]` & Safe Telex Shorthand (`v4.4.3`):** Short plain-ASCII words (`agy`, `obj`, `ast`, `lofi`...) are never silently overwritten — optional `[Tab]` chip only, always respecting words you choose to keep raw. Prevents tone un-application during Backspace/click back-editing (`trươnfng`), restores natural `chow→chơ`, tightens passive learning against bad slips, and adds safe deterministic shorthand: `nhw→như`, `nhwng→nhưng`, `nhwxng`/`nhwngx→những`, `twngf→từng`, `cxng→cũng` (keeping `two`, `twitter`, `with`, `cx` intact).

- **🛡️ Systemic Clean Self-Learning Guard (`v4.3.6`):** Stops accidental fast-typing slips from auto-creating keep-English rules or drifting ambiguous pair scores toward English. Protects common Vietnamese words (`bản`, `là`, `đã`, `mà`, `hệ`, `trường`, `mã`, `sét`, `bút`...), automatically prunes polluted learned entries on startup, and preserves all preset/vault preferences on save.

- **🔤 Fixed Uppercase `DD`→`Đ` & Stronger Vietnamese-First Bilingual Guard (`v4.3.5`):** Pure uppercase Telex pairs (`DD`→`Đ`, `AA`→`Â`, `EE`→`Ê`, `OO`→`Ô`, `UW`→`Ư`) and late-Shift `dD`→`đ` now convert cleanly even at sentence start or with CapsLock on, while preventing preceding English/tech words (like `git push`) from overriding common Vietnamese words (`có`, `gì`, `sẽ`, `bên`, `thêm`, `tên`, `quên`, `cả`, `cơ`, `thê`, `hán`...) and stopping runaway auto-English count drift when skipping `[Tab]`.

- **🧠 First-Try Accuracy for Pure English Anchors (`v4.3.4`):** Fixed `have bên` / `has bên` / `had bên` caused by global Vietnamese counts (`bên trái`, `bên dưới`) overriding a strong English anchor — now outputs `have been`, `has been`, `had been` on the very first try while preserving `nhiều bên` and standalone `bên`.

- **🔁 Delayed Circumflex & Cross-Word Back-Editing (`v4.3.4`):** Typing straight through or stepping back to an earlier word after typing word 2 now works cleanly across 2-letter Vietnamese codas `ng`/`nh`/`ch` (e.g., `khongo→không`, `khong lam` + step back + `o→không lam`, `khongso→khống`, `benhe→bênh`, `vanga→vâng`, `lechej→lệch`), supports non-adjacent `d→đ` after clicking back (`dong|` + `d→đong`), preserves prior word history after auto-fix/`Tab`, and never corrupts characters right of the caret.
- **🇻🇳 Vietnamese-First Defaults for Common Names & Words (`v4.3.2`):** Familiar Vietnamese words/names (`lê`, `thê`, `hán`, `ngó`) default to Vietnamese standalone and in Vietnamese sentences (with `Tab` to flip to English anytime), and learned context applies immediately on `Space`.
- **✨ Smarter Slip Rescue & Multi-Word Navigation (`v4.3.0–v4.3.1`):** Improved 1-way `Tab` slip suggestions without interfering with valid English words.

- **🧧 Vietnamese Tet Theme (Year of the Goat 2027):** Click the **`(i)`** badge on the *Happy New Year 2027!* card to toggle the royal crimson lacquer & imperial apricot gold theme instantly.
- **📊 Local Typing Insights & 12-Week Heatmap:** Daily words, `[Tab]` accept count, Top 8 words, streak counter, and an 84-day activity heatmap (toggleable ON/OFF; 100% offline, skips password fields, emails, URLs, and pure numbers).
- **🛡️ Asymmetric Vietnamese-First Guard (`quên/queen`, `tên/teen`, `bên/been`...):** Prevents stray English cues from hijacking everyday Vietnamese words (dropping 17,849-word benchmark errors from `62` to **`55` — `99.69%`**, **`−32.9%` vs ref.**!). Flipping to English via `[Tab]` remains effortless.
- **🧩 Smart Clause & Sentence Awareness (`.` / `,`):** Automatically refreshes context at commas (`,`) and sentence endings (`.` / `!` / `?`) so wrong accents or language context never bleed into the next sentence.
- **⚡ Ultra-Fast Context Switching & Flicker-Free Typing (100% Offline):** Mix Vietnamese and English naturally without distracting accent flicker mid-word — runs instantaneously on your PC.
- **🔠 ALL-CAPS Vietnamese Protection & Natural Accent Restoration:** Keeps uppercase Vietnamese phrases (e.g. `ĐANG VIẾT HOA NÓ`) accurate instead of treating them as English acronyms, and restores fast accentless phrases naturally from context.

- **Smart `[Tab]` Chips for Typical EN–VI Pairs & Plural `-s` Protection (v4.2.0):** Common collisions like **`rest ↔ rét`**, **`reset ↔ rết`**, **`es ↔ é`**, **`test ↔ tét`**, **`der ↔ dẻ`**, **`her ↔ hẻ`**, **`air ↔ ải`**, **`vis ↔ ví`**, **`list ↔ lít`**, **`most ↔ mót`**, **`cost ↔ cót`**, **`room ↔ rôm`**, **`seen ↔ sên`**, **`sense ↔ sến`**, **`tree ↔ trê`**, **`host ↔ hót`**, **`chips ↔ chíp`**, **`bits ↔ bít`** and any real Vietnamese word collision now show the **`[Tab]` chip** even in *Smart / Moderate / Minimal* modes (only non-word syllables like `să`/`ră`/`lă` stay hidden unless set to *Always*); keeps the chip alive after **`Space`** and learns when you press **`Tab`**; distinguishes English keystroke patterns (`reset` `e-s-e`) from Vietnamese (`reest`/`reets` → `rết`, `chân rết`); protects English `-s` plurals (`rests`, `resets`, `hers`, `rusts`).
- **Streamlined Sidebar, 1.2× Simple Mode Scaling & 2027 Year of the Goat Card (v3.2.1):** Moved **Full / Simple** onto the same row as **Light/Dark** and **VI/EN** (order: **Find settings / added words (`Ctrl+F`)** → **`Light/Dark` | `Full/Simple` | `VI/EN`** → **`Guide` | `Update`**); bumped **Full Mode** text scale to `1.06×` and integrated **scroll-wheel Zoom `100%–150%` (2% steps)** remembered independently for both **Full** (`100%`) and **Simple** (`112%`) directly on the toggle button; redesigned the **New Year 2027 card** in emerald green & gold foil with crisp vector **lucky envelope & goat** plus subtle **glare-free cursor glow**; synced update-checker version with the main app.
- **Bilingual Focus & Habit Learning Visuals (v3.1.7):** Added the Full HD `showcase-autolearn.png` diagram and a clean demo screenshot of *Learning & Habits*, fixed **`Ctrl + Shift`** assignment & switching across all toggle slots (`#1`, `#2`, `#3`) including direct key capture, moved **Quick Setup** to the top of *General*, restored labels for the 3 habit checkboxes, simplified friendly wording, and bundled built-in assets more compactly (**~1.0 MB**).
- **Anti-Fake Warning & Quick Report (v3.1.3):** Prominent **GitHub-only official source warnings (no standalone download site)** across the app, installer, Quick Setup, README & docs; added an in-app **Quick Fake-Site Report** box (zero background telemetry), the **`fake-site-report.yml`** Issue Form, and a full takedown protocol in [`docs/FAKE_SITE_PROTOCOL.md`](docs/FAKE_SITE_PROTOCOL.md).

- **Smart Telex Companion:** Learns your typing habits offline, handles flexible Vietnamese tone placement, and intelligently preserves English/technical words.
- **5 Scenario Presets + Composable *"Occasional Coding"* & *"Standard Orthography"* toggles:** Switch smoothly between fast chat, formal writing, coding, and bilingual typing.
- **5 `[Tab]` Chip Frequency Levels & Smart Backspace Companion:** When deleting back to fix a word or fighting rigid IME rules, TelKey offers an instant `[Tab]` suggestion chip.
- **Live Memory Footprint & Ko-fi (v3.1.x–v4.2.0):** Compacts memory after dictionary load (live idle tray: **39–52 MB WS / 47–64 MB Private**, trimmed **~33.2 MB WS / 46.4 MB Private**); **real Task Manager reading with Settings open**: **193.4 MB RAM** (WS 251.5 / Priv 246.6 MB), **CPU 0.1%**, **Disk 0 MB/s**, **Network 0 Mbps**. *(Live `UniKeyNT.exe` baseline: 14.9 MB WS / 3.0 MB Private.)* Includes a zero-keystroke feedback button and the official Ko-fi support page.
- **Windows 11 Fluent UI (Light/Dark & Per-Monitor DPI v2):** Automatically follows Windows light/dark theme and stays razor-sharp at high DPI scaling.

---

## 100% Offline Proof & Zero Telemetry

All keyboard hooking and dictionary scoring happen locally on your PC — **zero keystrokes or personal data ever leave your device**:

- **Built-in Live OS Socket Audit:** Open **About & Privacy** to inspect live TCP/UDP sockets owned by `TelKey.exe` (**0 active network connections**).
- **Zero-Network Toggle:** Hard-blocks all application networking (including update checks).
- **Password Guard:** Automatically suspends typing intervention and learning inside password fields.
- **Independent Verification:** Double-check with Windows Resource Monitor (`resmon`), Windows Firewall, `netstat`, or read [`docs/PRIVACY_VERIFICATION.md`](docs/PRIVACY_VERIFICATION.md) and [`docs/GUIDE.md`](docs/GUIDE.md).

---

## Copyright, Trademarks & Timestamp Proof

- **Ownership & Copyright:** **`Copyright © 2026 HugoNguyenAn. All Rights Reserved.`** (`TelKey™` — Proprietary Freeware, **not** open-source).
- **Full Bilingual EULA (VI–EN):** [`LICENSE.txt`](LICENSE.txt) — free for personal, educational, and ordinary office typing; prohibits resale, commercial bundling, unauthorized mirroring/repacking, reverse engineering, stripping attribution, or impersonation.
- **Third-Party Attribution:** [`NOTICE.txt`](NOTICE.txt) · **Security & DMCA Reporting:** [`SECURITY.md`](SECURITY.md).
- **Cryptographic Timestamp Proofs (0-cost):** [`proof/`](proof/) — independently verifiable **RFC 3161** (DigiCert & FreeTSA) and **OpenTimestamps** (Bitcoin) proofs with zero source code disclosed.

---

## Frequently Asked Questions (FAQ)

- **Is there a macOS version?**
  TelKey currently supports **Windows 10/11 (64-bit)** because it relies on a Win32 low-level keyboard hook (`WH_KEYBOARD_LL`) and WPF/WinForms. A native macOS version requires a separate Swift rewrite and an Apple Developer certificate, planned once community support makes it feasible.
- **How is TelKey built?**
  Built with **AI-assisted / vibe-coding** workflows, verified by **1,937 automated unit tests**, audited for **0 live network connections** on Windows, and dogfooded daily on real machines.

---

<sub>🌐 Xem bản Tiếng Việt đầy đủ tại **[`README.md`](README.md)**.</sub>
