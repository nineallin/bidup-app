# VELOURA (벨루라) — Android APK

C2C 경매 미니앱(`mini-apps/bidup-test/index.html`)을 Capacitor 6 기반 Android 앱으로 감싼 저장소입니다.

- `www/index.html` — 미니앱 웹 자산 (Pickle 앱 셸 전용 `#glyph-*` 아이콘을 위해 인라인 SVG `<symbol>` 세트 포함)
- `capacitor.config.json` — appId `com.bidup.app`, appName `VELOURA`
- `.github/workflows/build-apk.yml` — push 시 디버그 APK를 자동 빌드해 `bidup-debug-apk` 아티팩트로 업로드

## 설치
빌드된 `app-debug.apk`를 안드로이드 폰으로 옮겨 설치하세요. 설정에서 "출처를 알 수 없는 앱 설치 허용"이 필요할 수 있습니다.
