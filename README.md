# ChatLensOCR-BETA

ChatLens OCR 무료 공개 테스트판(Beta)의 **공개 배포 저장소**입니다.

## 다운로드

| 용도 | 주소 |
| --- | --- |
| 고정 주소 (항상 최신 무료판) | https://github.com/SiwanHyun/ChatLensOCR-BETA/releases/tag/chatlens-beta |
| 버전 고정 주소 (현재 v0.5.11) | https://github.com/SiwanHyun/ChatLensOCR-BETA/releases/tag/chatlens-v0.5.11 |

## 현재 무료 공개판

- v0.5.11 (2027-01-01), Windows x64, 개발자 2bornot
- 단독 실행파일 `ChatLensOCR.exe` — Python 설치, AI API 키, 유료 구독 없이 사용
- 문자 인식은 사용자 PC 안에서 이루어지며 이미지와 대화 내용을 외부 인식 서버로 보내지 않습니다.

### 최근 개선

- v0.5.8 — 쇼핑몰 카드 행 경계를 버튼 위치가 아닌 텍스트 픽셀 간격으로 교정
- v0.5.9 — 세로 웹페이지에서 누락되던 긴 본문을 픽셀 증거로 복구
- v0.5.10 — Tesseract가 여백에 만들어 넣던 가상 공백을 글자 좌표로 제거
- v0.5.11 — 주문 상세 2열(개요 / 배달 주소) 읽기 순서 교정
- 개인 검증 166장(143장 FULL) 공식 문자 오류율 **41.9857%**, 144장 동결 대조 악화 0장

## 이 저장소의 역할

- 무료 공개 테스트판의 실행파일과 검증 자료만 배포합니다.
- 개발, 회귀 검증, 비공개 테스트 자료는 비공개 저장소에서 관리합니다.
- 유료 버전은 아직 개발되지 않았습니다.

## 검증

`chatlens-beta`와 `chatlens-v0.5.11` 태그는 같은 커밋(`c5291110`)을 가리키며, 두 릴리스의 자산 목록·크기·SHA256 다이제스트가 같아야 합니다. `.github/workflows/chatlens-public-download-check.yml`이 매일 로그인 없이 접근해 해시와 무결성을 확인합니다.

`SHA256SUMS-LATEST.txt`의 값은 릴리스 자산의 GitHub SHA256 다이제스트와 대조할 수 있고, `RELEASE_VERIFICATION.json`에 공식 GT166·144장 대조·단위 테스트 근거가 함께 기록돼 있습니다.
