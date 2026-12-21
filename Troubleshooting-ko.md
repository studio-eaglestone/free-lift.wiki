# 문제 해결

**언어:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · 한국어 · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## "패키지가 기존 패키지와 충돌하여 앱이 설치되지 않음"

이 오류는 설치된 FreeLift 앱과 내려받은 APK의 서명 키가 다르다는 뜻입니다. 주로 휴대폰에 예전 디버그 빌드가 설치되어 있을 때 생깁니다. 정식 릴리스 APK는 모든 버전에 같은 릴리스 서명 키를 쓰므로 릴리스 버전끼리는 정상적으로 업데이트됩니다.

1. 설치된 FreeLift 앱을 열고 JSON 백업을 내보냅니다(**설정 > 백업 > JSON 내보내기**).
2. 예전 FreeLift 앱을 삭제합니다. 앱을 삭제하면 기기 데이터도 지워지므로 먼저 백업을 내보내세요.
3. [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest)에서 최신 `FreeLift-v<version>.apk`를 내려받아 설치합니다.
4. FreeLift를 엽니다. 환영 화면에서 **건너뛰고 그냥 시작하기**를 누릅니다. **설정 > 백업 > 기록 가져오기**를 열고 백업 파일을 고릅니다. 운동 기록, 직접 만든 프로그램, 언어, 무게 단위, 기본 휴식 시간, 웜업 표시, 운동 피드백 스위치, 회복 주기와 실패 규칙, 운동마다 증가량, 운동별 증가량, 운동 알림 설정이 복원됩니다. 내려받은 언어 팩은 백업에 포함되지 않으며, 저장된 언어 팩이 설치되어 있지 않으면 앱은 시스템 언어를 따릅니다. 예전 버전 백업에는 설정이 없으므로 가져와도 현재 설정이 유지됩니다.

디버그 빌드는 애플리케이션 ID `com.studioeaglestone.freelift.debug`, 앱 이름 `FreeLift Debug`, 버전 이름 접미사 `-debug`를 씁니다. 별도 앱으로 설치되며 릴리스 업데이트를 막지 않습니다.

## 다른 설치 문제

Android가 설치를 막거나 다른 설치 문제가 있으면 [설치](https://github.com/studio-eaglestone/free-lift/wiki/Install-ko) 또는 [자주 묻는 질문](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ko)을 보세요.

---

[홈으로 돌아가기](https://github.com/studio-eaglestone/free-lift/wiki/Home-ko)
