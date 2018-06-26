# 안드로이드 P 최신 기능 소개

> Preview : 3월  
> Q3 : 가을쯤 최종버전 예정

### P의 핵심 : Intelligent(AI, ML(Machine Learning))

## Adaptive Battery

- 머신러닝으로 디바이스의 성능 향상
- 롤리팝 이후로 시작 된 배터리 향상 작업
- 디바이스가 최대한 대기 모드에 있을 수 있도록 한다 (Doze 모드)
- 명시적인 배터리 세이버 외에 사용하지 않는 앱의 배터리 사용 안하기..
- App Standby Buckets
    - 앱 들을 4가지 Bucket으로 나눠서 관리
        - Active
        - Working Set
        - Frequent
        - Rare
    - 개발자 문서 참고하면 된다
    - Rare에 걸려 있으면 High Priority FCM도 일반으로 처리되어 차단될 수 있다
    - Android vitals
        - ANR rates
        - Crash rates
        - <b>Excessive wakeups</b>
        - <b>Stuck partial wake locks</b>

## Adaptive Action

- 머신러닝으로 사용자에게 더 나은 경혐
- Android App -> App Actions
    - Deep link
- Google Search App
- All Apps
- Play Store Re-engage and discover apps
- Built-in Intents : 앱들이 어떤 일을 하는지 알 수 없어서 생겼음
    - intent filter를 통해
    - 현재는 필터링이 제한되어 있으므로 연말까지 기다리길..
- actins.xml
    - <actions intentName … >

## Slices

- Embedding rich & interactive UI
    - RemoteView is so 2008! (App widget)
- RemoteView가 사용하기 어려워서 새로 나왔다.
- Templated : Rich and flexible layouts
- Interactive : actions, toggles, sliders, scrolling content
- Updatable : Part of SupportLib, enabling
- Builder 방식으로 개발 진행

> Slices + Actions = Action Prediction

## Notification

- MessagingStyle (Improved functionality)
    - Supporting images/stickers
    - People focused messages with individual avatars
- Smart Replies (Faster way to reply to messages)
    - Using existing API on Remoteinput: setChoices
    - Supported for all notification styles
- Notification Blocking (Simplified design focused on blocking)
    - Introducing blocking helper
    - Automatic suggestions to block
    - Based on user behavior
    - Not showing for MIN Importance channels!

## Display Cutout

- Cutouts in the Ecosystem
- Hard-Coding Status Bar
    - 높이를 고정으로 두면 안된다.
    - 컨텐츠 영역이 올바르게 나오지 않을 수 있다.
    - 풀스크린은 Display cutout 영역은 잘려서 나오지 않게 한다.

## Private API 사용 금지
## Google Play Target SDK Rules
- 8월부터는 신규 앱 등록시 Target SDK 26 부터 등록 가능함

## ChromeOS : Android Studio on ChromeOS! (예정)
