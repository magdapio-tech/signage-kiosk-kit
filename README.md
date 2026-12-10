# signage-kiosk-kit

> Touchscreen digital signage: a web player for TVs and tablets, a content manager with schedules and publishing, and an Android kiosk app.

[English](#english) · [日本語](#日本語)

![Interactive garden map on the kiosk, in Japanese](docs/4-map-ja.png)

> 🔒 Source code is private. **Available to prospective clients on request.** Contact me through [Magdapio Technology Solutions on GitHub](https://github.com/magdapio-tech).

---

## English

### The problem

Museums, gardens, hotels, shops and offices put up screens and touch kiosks, then struggle to keep them current. Content is copied onto each device by hand, a change goes live by accident before it is checked, nobody knows which screen is broken until a visitor complains, and a lost Wi-Fi connection leaves a black screen. Visitors from abroad can't read the information.

### The solution

**Signage Kiosk Kit** runs every screen from one web-based content manager. Staff edit pages, pictures, videos and maps, see exactly what will change, and publish to all screens at once, or roll back in one click. Schedules play different content in the evening, at weekends or during an event, per screen or per location. Visitors touch the screen to explore in English, Japanese, Chinese or Korean, and it resets itself for the next person. Every screen reports what it is showing, and keeps working when the network drops. An Android app turns an ordinary tablet into a locked kiosk.

### Features

- **Touch kiosk player:** attract loop with slow zoom and cross-fades, menu of pages, interactive map with numbered points, video, swipeable gallery; "Are you still there?" warning and automatic reset
- **Four visitor languages** (English, 日本語, 中文, 한국어) with English as the fallback; the CMS flags missing translations before publishing
- **Pair a screen in seconds:** the screen shows a code and a QR code; no passwords on the device
- **Publish with confidence:** draft vs. live, a list of changes and warnings before publishing, numbered release history, one-click rollback
- **Schedules:** by weekday, time (including overnight), date range, priority, and screen or tag (e.g. all `entrance` screens); week view per screen
- **Live dashboard:** online/offline, what each screen is showing right now, release and language, device and app version; **Identify** and **Reload** remote commands
- **Works offline:** pictures, videos and the last release are stored on each screen
- **Page editor** with live preview, map editor (click to add points, drag to move), icon and colour picker
- **Android kiosk app:** full screen, always on, pinned to the app, starts at boot, recovers from crashes and lost networks, hidden PIN-protected staff exit
- **Landscape and portrait** screens; content manager in English and Japanese

### Screenshots

| Attract loop (plays until someone touches the screen) | Menu |
|---|---|
| ![Attract loop](docs/2-attract.png) | ![Home](docs/3-home.png) |

| Content manager: live screens | Page editor with map points and live preview |
|---|---|
| ![Screens](docs/6-screens.png) | ![Page editor](docs/7-page-editor.png) |

| Schedule week view | Publish: changes, warnings and history |
|---|---|
| ![Schedule](docs/8-schedule.png) | ![Publish](docs/9-publish.png) |

| Portrait screen in Korean | Pairing a new screen |
|---|---|
| ![Portrait](docs/5-portrait-ko.png) | ![Pairing](docs/1-pairing.png) |

| Android kiosk app on a tablet | "Identify" sent from the dashboard |
|---|---|
| ![Android](docs/12-android-app.png) | ![Identify](docs/11-identify.png) |

| Content manager in Japanese |
|---|
| ![Japanese](docs/10-screens-ja.png) |

_Fictional garden. All pictures, the map and the video are drawn by code for this demo._

### How it works

```
  Staff (PC / phone)                                   Screens (TV, tablet, Android app)
  content manager                                      web player, full screen
  edit draft ──▶ publish ──┐                      ┌──▶ attract loop · menu · map · video
                           ▼                      │    stores media + last release offline
              ┌──────────────────────────────┐    │
              │ Firebase                     │────┘ live: new release, commands
              │  Auth (staff roles, devices) │◀──── heartbeat: online, what is shown
              │  Firestore + security rules  │
              │  Storage (pictures, video)   │
              └──────────────────────────────┘
```

Editors change a draft; publishing freezes it into a numbered release that every screen follows live. Each screen is its own anonymous device account that can only read published content and report its own status, which Firebase's security rules check on every read and write. Screens download everything they need, so they keep playing without a network. The Android app is a thin native shell that keeps the player on screen and locked.

### Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS · Firebase (Auth, Firestore, Storage, Admin SDK) · IndexedDB · Service Worker · Kotlin / Android WebView · Vitest · Firebase Emulator Suite

### My role

Sole developer: requirements, data model, security rules and their automated tests, kiosk UX, content manager, multilingual content, offline support, Android kiosk app, procedural sample artwork, deployment setup.

### Need something like this?

I build digital signage, touch kiosks and visitor information systems for museums, attractions, hotels, retail and offices, including the content manager your staff use and the device setup. I can adapt this kit to your screens, content, languages and schedules.
**Get in touch:** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

## 日本語

### 課題

美術館、庭園、ホテル、店舗、オフィスでは、ディスプレイやタッチ式の案内端末を設置したあと、内容を最新に保つのが大変です。端末ごとに手作業でコンテンツを入れ替え、確認前の変更がうっかり公開され、故障した画面には来場者に言われるまで気づかず、Wi-Fiが切れると画面が真っ暗になります。海外からの来場者は案内を読めません。

### 解決策

**Signage Kiosk Kit** は、すべての画面をWebの管理画面1つで運用します。スタッフはページ、写真、動画、マップを編集し、何が変わるかを確認してから全画面に一括公開。ワンクリックで前の版に戻せます。スケジュール機能で、夜間・週末・イベント期間に、画面や設置場所ごとに異なるコンテンツを流せます。来場者は画面にタッチして英語・日本語・中国語・韓国語で案内を見られ、一定時間操作がなければ次の人のために自動で初期画面に戻ります。各画面は表示中の内容を報告し、ネットワークが切れても表示を続けます。Androidアプリを使えば、市販のタブレットをロックされたキオスク端末にできます。

### 主な機能

- **タッチ式キオスク**：ゆっくりズームしながら切り替わる待機画面、メニュー、番号付きポイントのあるインタラクティブマップ、動画、スワイプできるギャラリー。「操作を続けますか？」の確認と自動リセット
- **来場者向け4言語**（英語・日本語・中国語・韓国語）。未翻訳は英語で表示し、公開前に管理画面で警告
- **数秒で画面を登録**：画面に表示されるコードまたはQRコードで登録。端末にパスワードは不要
- **安心の公開フロー**：下書きと公開版を分離、公開前に変更点と警告を表示、番号付きの公開履歴、ワンクリックで差し戻し
- **スケジュール**：曜日、時間帯（深夜をまたぐ設定も可）、期間、優先度、画面またはタグ（例：`entrance` の全画面）で指定。画面ごとの週間表示
- **リアルタイム監視**：オンライン状態、各画面の現在の表示内容、公開版と言語、端末とアプリのバージョン。**画面確認（Identify）**と**再読み込み**を遠隔操作
- **オフライン対応**：写真、動画、最新の公開版を各画面に保存
- **ページエディター**：ライブプレビュー、マップ編集（クリックでポイント追加、ドラッグで移動）、アイコンと色の選択
- **Androidキオスクアプリ**：全画面表示、画面常時点灯、アプリ固定、起動時に自動起動、クラッシュや通信断から自動復旧、PIN付きのスタッフ用隠しメニュー
- **横向き・縦向き**の画面に対応。管理画面は日本語／英語

### 仕組み

スタッフが下書きを編集して公開すると、番号付きの公開版として固定され、すべての画面がリアルタイムに追従します。各画面は匿名の端末アカウントで、読めるのは公開済みコンテンツだけ、書き込めるのは自分の状態報告だけです。これをFirebaseのセキュリティルールがすべての読み書きで検査します。画面は必要なデータをすべて保存するため、通信が切れても表示を続けます。Androidアプリは、プレーヤーを画面に固定して表示し続けるための軽量なネイティブアプリです。

### 技術スタック

Next.js 16 · React 19 · TypeScript · Tailwind CSS · Firebase（Auth、Firestore、Storage、Admin SDK） · IndexedDB · Service Worker · Kotlin / Android WebView · Vitest · Firebase Emulator Suite

### 担当

単独で開発（要件定義、データ設計、セキュリティルールと自動テスト、キオスクのUX、管理画面、多言語コンテンツ、オフライン対応、Androidキオスクアプリ、サンプル画像のプログラム生成、デプロイ設定）。

### ご相談ください

美術館、観光施設、ホテル、小売店、オフィス向けに、デジタルサイネージ、タッチ式キオスク、来場者案内システムを開発します。スタッフが使う管理画面から端末の設定まで対応し、画面構成、コンテンツ、言語、スケジュールに合わせて構築します。
**ご連絡はこちら：** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

© 2026 Jay Arre Toque. All rights reserved. See [LICENSE](LICENSE).
