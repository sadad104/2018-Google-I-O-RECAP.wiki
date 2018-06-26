# 빠르고 세련된 Android 개발 - Android Jetpack & Android Studio

- 2008 : 안드로이드 시작
- 2018 : 현재.. 10년 지남

## 발전과정
- 2008 : 1.0
- 2013 : Android Studio
- 2014 : ART, RecyclerView

- 2017 : Constraint Layout, Kotlin, Arch Components, Studio Profilers, KTX, Paging

## Android Then & Now

- Examine View hierarchy -> Layout Inspactor

### Profile your code (성능 분석)
- Trace view : 심한 오버헤드 / DDMS
- Now : Android Studio 내에 탑재, 샘플링 모드

### Memory Tracking
- 기존 : 시간이 오래 걸림, 분석 시간도 오래 걸림
- Now : 실시간으로 확인가능, gc 현황도 확인 가능

### Layout Design
- 기존 : XML
- Now : Constraint Layout, 효율이 좋다

### Runtime & Language

- Dalvik : Optimized for size
    - JIT optimizations not as powerful
    - Allocation/collection slow
    - Heap fragmentation
    - enum을 자제하라..

- Android Runtime (ART) : Optimized for performance

- JIT + AOT
    - Faster allocation/collection
    - Heap defragmentation
    - Large object heap
    - enum도 자유롭게 사용해도 됨

- Java Programming Language
    - Started with the Java 1.5
    - Extremely popular
    - Great tools
    - Slow adaption of new versions

- Kotlin
    - Official support in 2017
    - Close collaboration with Jetbrains
    - Many great features that make code more enjoyable to write & read
    - Android project can contain both Kotlin & Java
    - Lint checks in Android Studio
    - Java -> Kotlin conversion
    - Android Kotlin extension
    - Style * Interop guide

### Librarys & API

- Layouts
    - LinearLayout
    - FrameLayout
    - Relative Layout -> ConstraintLayout

- AdapterViews
    - RecyclerView

- Fragments
    - Support Library Fragments

- Activities
    - Use single activities when possible (One per entry point)

- Architecture
    - Architecture Component Library

- Handling Android Lifecycle
    - Lifecycle

- Views and Data
    - View, ViewModel

- Data
    - Room
    - LiveData integration

### things
- Android Jetpack
- AndroidX
    - Finer-grained artifacts
    - Refined versioning
    - Updated packaging

### AAR & JAR
- Jetifier: binary migration tool
