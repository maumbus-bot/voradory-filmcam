# VORADORY FilmCam — Android APK

갤럭시 Z 폴드7용 후지필름 감성 실시간 필름 시뮬레이션 카메라 앱 (debug 빌드).

## 다운로드

다운로드 페이지: https://maumbus-bot.github.io/voradory-filmcam/

APK 직접 링크: https://maumbus-bot.github.io/voradory-filmcam/VORADORY-FilmCam-debug.apk

GitHub Raw: https://github.com/maumbus-bot/voradory-filmcam/raw/main/VORADORY-FilmCam-debug.apk

## v1.2 변경 사항

- 뷰파인더를 검게 덮던 반투명 검은 레이어 버그 수정: `AspectFrameLayout.onMeasure()`가 모든 자식을 뷰파인더 전체 크기로 강제 측정하던 문제를 `super.onMeasure(EXACTLY w, EXACTLY h)` 호출로 교체 — 이제 배지·EV 패널·포커스 링·BEFORE 배지·진행 표시가 각자 크기대로 배치됨
- 프리뷰 전용 저조도 암부 리프트 강도 완화(`PREVIEW_SHADOW_LIFT` 0.85 → 0.40) — 검은 레이어가 사라진 상태에 맞춘 자연스러운 밝기
- 기본 EV 0.0EV, 원탭 [필터 ON / 원본] 토글은 그대로 유지
- versionCode 3 · versionName 1.2

### 이전 v1.1 변경 사항

- 저조도 실내에서 뷰파인더(프리뷰)가 지나치게 어둡게 죽던 문제 수정: 기본 EV 0.0EV, 셰이더 암부 크러시 방지, 프리뷰 전용 저조도 암부 리프트
- VD 04 Velvia Vivid · VD 01 Classic Negative 노출/대비/블랙 수치 완화
- 뷰파인더 우측 상단 원탭 [필터 ON / 원본] 토글 추가

## 사양

패키지 `com.voradory.filmcam` · v1.2 (versionCode 3) · Android 8.0+ (minSdk 26) · targetSdk 35 · 6.9 MB (7,129,782 bytes) · debug 서명 · MD5 `630bf567240fef6a2a00f4ae5f6f15ca`

## 필름 프리셋 5종

VD 01 Classic Negative · VD 02 Classic Chrome · VD 03 Portra 400 · VD 04 Velvia · VD 05 ACROS

## 설치

APK를 폰 크롬에서 내려받아 누른 뒤, 처음 설치 시 '출처를 알 수 없는 앱 허용'을 한 번 켜고 카메라 권한을 허용하면 바로 촬영할 수 있습니다.

이전 버전(v1.0·v1.1)이 설치돼 있으면 새 디버그 서명이 달라 덮어쓰기 설치가 거부됩니다. 기존 앱을 삭제한 뒤 설치하세요(사진은 Pictures/VORADORY FilmCam에 그대로 남습니다).
