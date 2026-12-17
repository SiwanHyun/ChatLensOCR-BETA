# ChatLensOCR-BETA

ChatLens OCR 무료 공개 테스트판(Beta)의 **공개 배포 저장소**입니다.

## 다운로드

| 용도 | 주소 |
| --- | --- |
| 고정 주소 (항상 최신 무료판) | https://github.com/SiwanHyun/ChatLensOCR-BETA/releases/tag/chatlens-beta |
| 버전 고정 주소 | https://github.com/SiwanHyun/ChatLensOCR-BETA/releases/tag/chatlens-v0.5.1 |

## 현재 무료 공개판

- v0.5.1 (2026-12-15), Windows x64, 개발자 2bornot
- 단독 실행파일 `ChatLensOCR.exe` — Python 설치, AI API 키, 유료 구독 없이 사용
- 문자 인식은 사용자 PC 안에서 이루어지며 이미지와 대화 내용을 외부 인식 서버로 보내지 않습니다.

## 이 저장소의 역할

- 무료 공개 테스트판의 실행파일과 검증 자료만 배포합니다.
- 개발, 회귀 검증, 비공개 테스트 자료는 비공개 저장소에서 관리합니다.
- 유료 버전은 아직 개발되지 않았습니다.

## 검증

`chatlens-beta`와 `chatlens-v0.5.1` 태그는 같은 커밋을 가리키며 두 릴리스의 자산 목록이 같아야 합니다. `.github/workflows/chatlens-public-download-check.yml`이 매일 로그인 없이 접근해 해시와 무결성을 확인합니다.

`SHA256SUMS-LATEST.txt`의 값은 릴리스 자산의 GitHub SHA256 다이제스트와 대조할 수 있습니다.
