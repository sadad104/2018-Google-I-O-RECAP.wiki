# 새로운 모듈 Android App Bundle로 앱 개발하기

## File targeting
- 타겟팅 하는 사용자, 기기가 무엇인지

## Assets targeting [NEW]
- assets/<name>#<key>_<value>/
- ex) assets/strings#lang_fr/

## Serving

- Split APKs  
- Split APK Format - 같은 패키지, 같은 서명, 같은 버전 코드

- App Bundle -> Base (res, assets, strings, etc)  
ex) Pixel 2 XMl : en & fr, arm64, 560dpi <— server auto select

- Split : min version - Lolipop

- App Bundle -> Pre L, Post L를 알아서 해준다.

## Size Savings

- APK size 20% down

## Build the Android Bundle

## Signed and ready for publishing
## Splites : No configuration necessary

- Publishing the Android App bundle

## Bundle Explorer

- 어떤 효과가 있었는지 보여준다

## Publishing API
 
 - App Bundle 업로드 지원

## How to test an Android App Bundle

- Play Console에서 테스트한다.

## Bundletool

- Local Test
- build-apks (command) -> APK set Archive(.apks) -> install-apks

> $bundletool build-apks \—bundle=myapp.aab \ —output=myapp.apks \ —device-pixel2.json \ —ks=

> Your Project -> Buildtool -> Android App 버킷

## Dynamic Feature

### Modularization

- 부분별로 사용할 수 있도록 한다.

### Create Dynamic Feature

- split = “vr_viewer”

#### SplitCampat Library

> Android App Bundle + Dynamic Delivery

- 기기가 업데이트 되면 해당 Split만 따로 받는다.

> 모든 자원에 대한 모든 리소스를 다 만들어야 하는가?
- 모든 리소스를 모든 화질에 대해 다 준비하라.


