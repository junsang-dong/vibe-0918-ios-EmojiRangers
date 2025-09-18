# Emoji Rangers: Supporting Live Activities, interactivity, and animations

Offer Live Activities, controls, animate data updates, and add interactivity to widgets.

## Overview

이 샘플 프로젝트는 iOS의 최신 위젯 및 Live Activities 기능을 시연하는 게임 앱입니다. 6명의 이모지 캐릭터(Power Panda 🐼, Egghead 🦄, Spouty 🐳, Mr. Spook 💀, Cake 🎂, Octo 🐙)를 관리하며, 각 캐릭터의 체력 회복을 실시간으로 추적할 수 있습니다.

**관련 WWDC23 세션:**
- [Meet ActivityKit](https://developer.apple.com/wwdc23/10184/) (10184)
- [Update live activities with push notifications](https://developer.apple.com/wwdc23/10185/) (10185)
- [Bring widgets to new places](https://developer.apple.com/wwdc23/10027/) (10027)
- [Bring widgets to life](https://developer.apple.com/wwdc23/10028/) (10028)

## 주요 기능

### 🎮 게임 기능
- **캐릭터 관리**: 6명의 고유한 이모지 캐릭터, 각각 다른 체력 회복률과 특성
- **실시간 체력 시스템**: 시간에 따른 자동 체력 회복 메커니즘
- **캐릭터 상세 정보**: 레벨, 경험치, 바이오그래피 등 상세 정보 제공
- **리더보드**: 캐릭터들의 체력 순위 표시

### 📱 iOS 최신 기능
- **Live Activities**: ActivityKit을 사용한 실시간 활동 추적
- **Interactive Widgets**: 위젯에서 직접 상호작용 가능
- **Widget Animations**: 부드러운 애니메이션과 데이터 업데이트
- **App Intents**: Siri 및 Shortcuts 앱과의 통합
- **Deep Linking**: URL 스킴을 통한 특정 캐릭터로 직접 이동

### 🔧 기술적 특징
- **SwiftUI**: 모던한 UI 프레임워크 사용
- **WidgetKit**: 홈 화면 위젯 지원
- **ActivityKit**: Dynamic Island 및 Lock Screen Live Activities
- **App Groups**: 앱과 위젯 간 데이터 공유
- **UserDefaults**: 캐릭터 선택 상태 저장

## 프로젝트 구조

```
Emoji Rangers/
├── Emoji Rangers/                    # 메인 iOS 앱
│   ├── ContentView.swift            # 캐릭터 목록 화면
│   ├── Game Status/                 # 게임 상태 관련 뷰
│   └── Shared/                      # 공유 컴포넌트
│       ├── Data/EmojiRanger.swift   # 캐릭터 데이터 모델
│       └── Views/                   # 공통 뷰 컴포넌트
├── EmojiRangerWidgetExtension/      # 위젯 확장
│   ├── EmojiRangersWidget.swift     # 메인 위젯
│   ├── LeaderboardWidget.swift      # 리더보드 위젯
│   └── AdventureActivityConfiguration.swift # Live Activity 설정
├── EmojiRangersWatchApp/            # Apple Watch 앱
├── EmojiRangersWidgetWatch/         # Watch 위젯
└── App Intent/                      # App Intents 구현
```

## 빌드 및 실행

### 시스템 요구사항
- **Xcode**: 15.0 이상
- **iOS**: 18.0 이상
- **macOS**: Sonoma 이상 (개발 환경)

### 빌드 과정
1. **프로젝트 타겟 확인**:
   ```bash
   xcodebuild -list -project "Emoji Rangers.xcodeproj"
   ```

2. **시뮬레이터 빌드**:
   ```bash
   xcodebuild -project "Emoji Rangers.xcodeproj" \
              -scheme "Emoji Rangers" \
              -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
              build
   ```

3. **시뮬레이터 설치 및 실행**:
   ```bash
   # 앱 설치
   xcrun simctl install "iPhone 16 Pro" "/path/to/Emoji Rangers.app"
   
   # 앱 실행
   xcrun simctl launch "iPhone 16 Pro" "com.example.apple-samplecode.Emoji-Rangers"
   ```

### 빌드 결과
- ✅ **메인 앱**: Emoji Rangers.app
- ✅ **위젯 확장**: EmojiRangerWidgetExtension.appex
- ✅ **Watch 앱**: EmojiRangersWatchApp (포함)
- ✅ **코드 서명**: "Sign to Run Locally"로 성공적으로 서명됨

### 실행 확인
프로젝트가 iPhone 16 Pro 시뮬레이터에서 성공적으로 실행되었습니다:
- **프로세스 ID**: 20463
- **번들 ID**: com.example.apple-samplecode.Emoji-Rangers
- **실행 상태**: 정상 작동 확인

## 학습 포인트

이 샘플 프로젝트를 통해 다음을 학습할 수 있습니다:

1. **ActivityKit 구현**: Live Activities를 통한 실시간 정보 표시
2. **Widget 상호작용**: 위젯에서 직접 액션 수행
3. **데이터 동기화**: 앱과 위젯 간 실시간 데이터 공유
4. **애니메이션**: SwiftUI를 활용한 부드러운 UI 애니메이션
5. **App Intents**: Siri 및 Shortcuts와의 통합 방법

## 참고사항

- **App Group 설정**: 실제 배포 시 `<App Group Here>` 부분을 실제 App Group ID로 변경 필요
- **Push Notifications**: Live Activities 업데이트를 위한 푸시 알림 구현 가능
- **Watch 연동**: Apple Watch에서도 캐릭터 정보 확인 가능
