# download-apk

안드로이드 APK 파일을 배포하기 위한 정적 웹 페이지입니다.
`download/` 폴더에 APK 파일을 넣으면, 스크립트가 자동으로 `index.html` 다운로드 목록을 생성합니다.

## 프로젝트 구조

```
download-apk/
├── index.html              # APK 다운로드 웹 페이지
├── logo.svg                # 헤더 로고 이미지
├── download/               # APK 파일 저장 폴더
│   └── .gitkeep
└── scripts/
    ├── config.js           # 앱 이름, 파일 접두어 등 설정
    ├── update.js           # download/ 폴더를 스캔하여 index.html 갱신
    ├── run.sh              # update.js 실행 + 로그 기록 (cron용)
    └── delete_log.sh       # cron.log 정리 스크립트
```

## 시작하기

### 1. APK 파일 추가

`download/` 폴더에 APK 파일을 넣습니다. 파일명은 다음 규칙을 따라야 합니다:

```
{PREFIX}_{env}_{YYYYMMDD}_c{빌드번호}_v{버전}_release.apk
```

- **PREFIX**: `config.js`에 설정된 접두어 (기본값: `OFFOUT`)
- **env**: `dev` (개발) 또는 `stg` (스테이징)
- **YYYYMMDD**: 출시 날짜
- **빌드번호**: 빌드 넘버 (숫자)
- **버전**: 시맨틱 버전 (예: `1.2.0`)

예시:
```
OFFOUT_dev_20260206_c132_v1.2.000_release.apk
OFFOUT_stg_20251208_c88_v1.1.58_release.apk
```

### 2. index.html 갱신

APK 파일을 추가한 후, 다운로드 목록을 업데이트합니다:

```bash
node scripts/update.js
```

스크립트가 `download/` 폴더의 APK 파일을 스캔하여 `index.html`의 DEV/STG 목록을 자동으로 갱신합니다.
날짜와 빌드번호 기준으로 내림차순 정렬되며, 각 환경의 첫 번째 항목이 "최신 버전"으로 표시됩니다.

### 3. 웹 서버에 배포

`index.html`, `logo.svg`, `download/` 폴더를 웹 서버에 배포합니다.
정적 파일만으로 구성되어 있어 별도의 서버 환경이 필요하지 않습니다.

## 자동 갱신 (cron 설정)

서버에서 APK 파일이 주기적으로 추가되는 경우, cron으로 자동 갱신을 설정할 수 있습니다:

```bash
# 매 5분마다 index.html 갱신
*/5 * * * * /path/to/download-apk/scripts/run.sh

# 매일 자정 cron.log 삭제
0 0 * * * /path/to/download-apk/scripts/delete_log.sh
```

## 설정 변경

`scripts/config.js`에서 앱 이름과 파일 접두어를 수정할 수 있습니다:

```js
module.exports = {
  displayNameKo: "오프아웃",  // 웹 페이지에 표시되는 앱 이름
  prefix: "OFFOUT",           // APK 파일명 접두어
  icon: "",                   // 앱 아이콘 (빈 값이면 CSS 배경 이미지 사용)
};
```

## 웹 페이지 기능

- **DEV / STG 탭**: 개발 환경과 스테이징 환경 APK를 탭으로 구분하여 표시
- **다크 모드**: 우측 상단 버튼으로 토글 (시스템 설정 자동 감지)
- **반응형 디자인**: 모바일 화면에 최적화
- **새로고침**: 좌측 상단 버튼으로 페이지 새로고침

## 요구 사항

- **Node.js**: `scripts/update.js` 실행에 필요
