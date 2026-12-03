# frame!t

[English](#english) · [한국어](#한국어) · [日本語](#日本語)

<!-- Add app screenshots here after placing them in images/. -->

## English

**frame!t** is an iPhone photo diary for capturing one everyday moment and leaving a short note about it.

### How it works

1. Choose the hours when you’re usually free to take a photo. The app opens a capture window at a random time within those hours.
2. Take one photo within two minutes. If you miss the first window, a second opportunity can open later within the same recording hours.
3. Save a note within one minute of taking the photo. When that minute ends, the photo is saved with an empty note if you haven’t saved one.
4. Revisit your photos in Recent Records or the Calendar. If you enabled capture location, the entry detail can show where the photo was taken on an Apple map.

### Features

- One photo entry per recording day, with an optional short note
- On-device diary storage and configurable local reminders
- Calendar browsing, full record list, and individual entry deletion
- Optional capture location and a map in entry details
- Korean, Japanese, and English, with System, Light, and Dark appearance options

### Project setup

The app uses SwiftUI, SwiftData, UserNotifications, Core Location, and MapKit. Install Xcode and XcodeGen, then run these commands from the repository root.

```sh
xcodegen generate
open frameit.xcodeproj
```

Select the `frameit` scheme. Use an iPhone to check camera capture and notification delivery.

### Support and privacy

For support, email **[dailynihongo2026@gmail.com]** with your device model, iOS version, and app version. See the [Privacy Policy](PRIVACY.md#english).

## 한국어

**frame!t**는 일상의 한 장면을 사진으로 찍고 짧은 메모를 남기는 iPhone 사진 일기 앱입니다.

### 사용 방법

1. 평소 사진을 찍기 편한 시간대를 설정합니다. 그 안에서 무작위로 촬영할 수 있는 시간이 열립니다.
2. 2분 안에 사진 한 장을 찍습니다. 첫 기회를 놓치면 같은 시간대 안에서 촬영 기회가 한 번 더 열릴 수 있습니다.
3. 촬영 후 1분 안에 메모를 저장합니다. 메모를 저장하기 전에 시간이 끝나면 사진만 저장됩니다.
4. 최근 기록이나 캘린더에서 지난 사진을 다시 봅니다. 촬영 위치 저장을 켰다면 기록 상세에서 촬영 장소를 Apple 지도에 표시할 수 있습니다.

### 주요 기능

- 기록일마다 사진 한 장과 선택적 한 줄 메모
- 기기 내 기록 저장과 사용자가 설정하는 로컬 알림
- 캘린더, 전체 기록 목록, 개별 기록 삭제
- 선택적 촬영 위치 저장과 기록 상세 지도
- 한국어·일본어·영어 및 시스템 설정·라이트·다크 테마 지원

### 프로젝트 실행

SwiftUI, SwiftData, UserNotifications, Core Location, MapKit을 사용합니다. Xcode와 XcodeGen을 설치한 뒤 저장소 루트에서 아래 명령을 실행합니다.

```sh
xcodegen generate
open frameit.xcodeproj
```

`frameit` 스킴을 선택합니다. 실제 카메라 촬영과 알림 수신은 iPhone에서 확인할 수 있습니다.

### 문의 및 개인정보

앱 사용 문의는 **[문의 이메일]**로 보내주세요. 기기 모델, iOS 버전, 앱 버전을 함께 적어주시면 확인에 도움이 됩니다. [개인정보 처리방침](PRIVACY.md#한국어)을 참고해 주세요.

## 日本語

**frame!t** は、日常のひとコマを写真に撮り、短いメモを添えて残す iPhone 向けの写真日記アプリです。

### 使い方

1. 写真を撮りやすい時間帯を設定します。その時間帯の中で、ランダムな時刻に撮影できるようになります。
2. 2分以内に写真を1枚撮ります。最初の機会を逃した場合は、同じ設定時間帯の中でもう一度撮影できることがあります。
3. 撮影から1分以内にメモを保存します。時間内にメモを保存しなかった場合は、写真だけが残ります。
4. 最近の記録やカレンダーで写真を振り返れます。撮影場所の保存をオンにした場合は、記録の詳細で撮影場所を Apple の地図に表示できます。

### 主な機能

- 記録日ごとに写真1枚と任意のひとことメモ
- 端末内への記録の保存と、設定した時間帯のローカル通知
- カレンダー、全記録の一覧、記録ごとの削除
- 任意の撮影場所の保存と、詳細画面での地図表示
- 日本語・韓国語・英語、システム設定・ライト・ダークの表示モード

### プロジェクトの実行

SwiftUI、SwiftData、UserNotifications、Core Location、MapKit を使用しています。Xcode と XcodeGen をインストールし、リポジトリのルートで以下を実行します。

```sh
xcodegen generate
open frameit.xcodeproj
```

`frameit` スキームを選択してください。カメラでの撮影と通知の受信は iPhone 実機で確認できます。

### お問い合わせとプライバシー

アプリに関するお問い合わせは **[問い合わせ先メールアドレス]** までお寄せください。端末の機種、iOS のバージョン、アプリのバージョンを添えていただけると確認がスムーズです。[プライバシーポリシー](PRIVACY.md#日本語)もご覧ください。
