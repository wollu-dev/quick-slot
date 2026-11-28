<div align="center">

<img src="apps/web/public/favicon.svg" width="72" height="72" alt="QuickSlot 로고" />

# QuickSlot

**필요한 도구, 브라우저에서 바로 꺼내 쓰세요.**

내 기기 안에서 동작하는 생활·개발 도구 모음.<br />
설치도, 가입도 없고, 따로 표시된 도구가 아니면 파일은 내 컴퓨터를 떠나지 않습니다.

**[QuickSlot 바로 쓰기 → quickslot.wollu.dev](https://quickslot.wollu.dev)** · 또는 [Docker 로 직접 운영하기](#docker-로-직접-운영하기)

[![CI](https://github.com/wollu-dev/quick-slot/actions/workflows/ci.yml/badge.svg)](https://github.com/wollu-dev/quick-slot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)

[English](README.md) · **한국어** · [日本語](README.ja.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/home-ko-dark.png" />
  <img alt="툴 목록과 퀵슬롯 독이 보이는 QuickSlot 홈 화면" src="docs/assets/home-ko-light.png" width="860" />
</picture>

</div>

## 왜 QuickSlot인가요?

파일 이름 여러 개 바꾸기, 사진에서 GPS 정보 지우기, JSON 정리하기. 이런 작은 일 때문에 수상한 사이트를 찾아 다른 사람의 서버에 파일을 올리곤 합니다.

- **🔒 처음부터 개인정보 보호**: 툴은 기본적으로 브라우저 안에서 동작해서, 파일이 내 기기에서 처리됩니다. 서버가 꼭 필요한 일부 툴은 따로 표시하고, 서버로 보낸 파일은 처리 직후 삭제합니다.
- **⚡ 바로 사용**: 설치도 가입도 없습니다. 툴을 열고 파일을 끌어다 놓으면 끝.
- **⭐ 퀵슬롯**: 자주 쓰는 툴을 macOS 같은 독에 최대 9개까지 고정하고 <kbd>Alt</kbd>+<kbd>1</kbd>–<kbd>9</kbd>로 바로 엽니다.
- **🔗 내 도구**: 자주 쓰는 웹사이트(예: AI 채팅)를 도구로 추가합니다. 검색과 독에 함께 나오고, 파일 업로드·라이선스·개인정보에 대한 짧은 안내를 거쳐 새 탭에서 열립니다.
- **🌏 다국어**: 한국어·영어·일본어, 라이트·다크·자동 화면 모드.

## 툴

| 툴 | 하는 일 |
|---|---|
| **파일 형식 변환** | 이미지·오디오·영상·데이터 파일을 실제로 변환 (JPG, PNG, WebP, AVIF, HEIC, MP3, MP4, WebM, JSON, YAML, CSV, XML 등) |
| **자모 분리 해결** | Mac에서 온 파일 이름이 ㅎㅏㄴㄱㅡㄹ처럼 보이는 문제를 NFC로 해결, 폴더에서 바로 고치기·ZIP 받기·텍스트 변환 |
| **파일 정제** | 여러 파일을 한 번에 변환·메타데이터 제거·이름 변경·자모 분리 정리·날짜 지정·SHA-256 목록까지 처리해 폴더 구조 그대로 ZIP으로 |
| **파일 이름 일괄 변경** | 번호 붙이기, 찾아 바꾸기, 정규식, 대소문자 변환 |
| **파일 날짜 변경** | 생성일·수정일을 바꾼 파일을 ZIP으로 받거나 PowerShell / Bash 스크립트로 적용 |
| **PDF 합치기** | 여러 PDF를 원하는 순서로 합치기, 파일마다 필요한 페이지만 고르기(예: 1-3, 5, 8-) |
| **PDF 나누기** | 썸네일을 보며 쪽 선택·삭제·회전·순서 변경 후 저장, 선택한 쪽만 추출, N쪽마다 또는 범위로 나누기 |
| **이미지 → PDF** | A4·Letter·A5 또는 이미지 크기 쪽에 한 장씩, 방향과 여백 지정, JPEG·PNG는 다시 압축하지 않고 그대로 넣기 |
| **영상 → GIF** | 원하는 구간을 잘라 움직이는 GIF로, 크기·프레임 수·속도·화질 지정 |
| **화면 녹화** | 화면·창·탭을 화면 소리, 마이크와 함께 녹화, 일시정지·계속, MP4나 WebM으로 저장 |
| **비디오 다운로더** (서버 사용) | 영상 페이지 주소로 MP4 또는 MP3·M4A 저장 (API에서 yt-dlp 사용, 보낸 즉시 삭제). 권리가 있는 영상만 |
| **메타데이터 제거·수정** | JPEG / PNG / WebP 의 GPS·촬영 기기 정보 등을 화질 손실 없이 제거, JPEG의 촬영 날짜(지정 또는 여러 장 한꺼번에 시간 이동)·위치·작성자·저작권·제목 수정 |
| **해시·체크섬** | 파일이나 글의 MD5·SHA-1·SHA-256·SHA-512·CRC32 계산, 받은 해시값 검증, 파일 내용 비교 |
| **ZIP 압축·해제** | 파일·폴더를 UTF-8 이름으로 압축, ZIP 내용을 보고 파일 하나만 받거나 폴더에 한꺼번에 풀기, 깨진 한글·일본어 이름 복구 |
| **이미지 압축** | MozJPEG·OxiPNG·WebP·AVIF 인코더로 JPEG·PNG·WebP·AVIF·HEIC 용량 줄이기, 압축 전후 비교 |
| **이미지 리사이즈** | 픽셀·비율·긴 변 기준으로 여러 장 한꺼번에 크기 변경, 원하는 크기로 잘라 채우기(자를 위치 지정) |
| **QR 코드** | 링크·텍스트·Wi-Fi·연락처·이메일·전화·문자 QR 만들기(PNG·SVG, 색상 지정), 이미지나 카메라로 읽기 |
| **글자 수 세기** | 공백 포함·제외, 단어, 바이트, 원고지 매수 |
| **한영 타자 변환** | 한/영 키를 잘못 두고 친 글 되돌리기 (dkssud → 안녕, ㅗ디ㅣㅐ → hello) |
| **텍스트 비교** | 두 글을 줄·단어·글자 단위로 비교하고 바뀐 단어 강조, diff로 복사 |
| **JSON 포매터** | 정렬, 압축, 오류가 난 줄·칸 표시 |
| **Base64 인코딩·디코딩** | 텍스트와 파일, URL-safe·data URL 형식 |
| **유닉스 타임스탬프** | 타임스탬프 ↔ 날짜 변환, 단위 자동 감지 |
| **UUID 생성기** | UUID v4 / v7 대량 생성 |
| **비밀번호 생성기** | 길이와 문자 종류를 골라 만드는 랜덤 비밀번호, 강도 표시 |
| **JWT 디코더** | 토큰의 헤더·페이로드와 만료 상태, 읽기 쉬운 시각 표시 (서명 검증은 안 함) |
| **색상 변환기** | 색을 고르거나 붙여 넣으면 HEX, RGB, HSL, Unity, Unreal(Linear), Godot 코드로 복사, WCAG 대비 확인 |
| **진수 변환기** | 2·8·10·16진수와 2~36진법을 한 번에, 아무리 큰 수도 정확하게, 8~64비트 2의 보수와 비트 클릭 편집 |
| **노멀맵 G채널 반전** | DirectX ↔ OpenGL 노멀맵을 값 그대로 변환(8·16비트 PNG, TGA, 알파 유지), 조명 미리보기와 _DX / _GL 이름 바꾸기 |
| **날짜 계산기** | 두 날짜 사이 일수(D-day, 평일 수), 만 나이와 띠, 날짜에 일·주·개월·평일 더하고 빼기 |
| **단위 변환** | 길이, 무게, 넓이(평 포함), 부피, 온도, 속도, 데이터 크기를 모든 단위로 한 번에 |
| **서버 시간 확인** (서버 사용) | 사이트의 서버 시계를 0.01초 단위로 (Date 헤더를 우리 API가 대신 조회), 수강신청·티켓팅용 카운트다운과 소리 알림 |
| **뽑기 게임** | 룰렛·사다리타기·핀볼로 공정하게 뽑기 (브라우저 암호학적 난수 사용) |
| **더치페이 계산** | 똑같이 또는 사람별 추가 금액을 넣어 나누고, 10·100·1000원 단위로 맞춘 뒤 정산 내용 복사 |

<details>
<summary><b>준비 중</b> (1개)</summary>

| 분류 | 툴 |
|---|---|
| PDF·문서 | Office → PDF |

</details>

## 기능

- **스포트라이트 같은 검색**: <kbd>Ctrl</kbd>+<kbd>K</kbd>(또는 <kbd>/</kbd>)로 툴을 찾습니다. 다른 언어의 툴 이름으로도 찾을 수 있어요.
- **퀵슬롯 독**: 아래·왼쪽·오른쪽 중 위치를, 세 가지 중 크기를 고릅니다. 지금 쓰는 툴은 실행 중인 앱처럼 점으로 표시됩니다.
- **설정 시트**: 화면 모드, 독 위치·크기, 언어를 한곳에서. 화면을 그리기 전에 적용되어 깜빡임이 없습니다.
- **언어 제안**: 브라우저 언어가 페이지와 다르면 자동으로 이동시키지 않고 바꾸기를 제안합니다. 그래서 모든 언어 페이지가 검색엔진에 수집됩니다.
- **안전한 파일 변환**: 실제 형식은 확장자가 아니라 파일 내용으로 판단합니다. 형식이 같으면 다시 압축하지 않고 이름만 바꾸고, 변환할 수 없는 조합은 확장자와 내용이 다른 파일을 만드는 대신 거절합니다. 오디오·영상은 ffmpeg.wasm(약 30MB, 처음 한 번만 내려받음)을 씁니다.
- **필요한 곳은 무손실**: 메타데이터 제거는 다시 압축하지 않고 바이트를 직접 고치며, 따로 끄지 않으면 회전 정보와 색상 프로필은 남깁니다.

## 시작하기

**필요한 것:** Node.js 24 이상, npm. 코드를 고칠 때만 필요합니다. QuickSlot 을 쓰기만 하려면 [웹사이트](https://quickslot.wollu.dev)를 열거나 [Docker 이미지를 실행](#docker-로-직접-운영하기)하세요.

```bash
git clone https://github.com/wollu-dev/quick-slot.git
cd quick-slot
npm install
npm run dev
```

<http://localhost:4321> 을 열면 됩니다.

| 명령 | 설명 |
|---|---|
| `npm run dev` | 개발 서버 실행 (`localhost:4321`) |
| `npm run build` | 정적 사이트를 `apps/web/dist` 로 빌드 |
| `npm run preview` | 빌드 결과를 로컬에서 띄워 보기 |
| `npm run dev:api` | API 서버를 `localhost:8787` 에서 실행 (서버 도구에만 필요, 개발 서버가 `/api` 를 넘겨줌) |
| `npm test` | API 테스트 실행 |
| `npm run check` | 프로젝트 전체 타입 검사 |

## 설정

사이트 주소는 코드에 쓰지 않습니다. 주소와 보여 줄 도구는 사이트를 빌드하거나 실행하는 곳에서 넣습니다.

| 변수 | 용도 | 없으면 |
|---|---|---|
| `SITE_URL` | 사이트 전체 주소 (예: `https://example.com`). `hreflang`·`canonical` 링크에 사용 | 상대 주소로 대신 (개발용으로는 충분) |
| `HIDE_TOOLS` | 숨길 도구, 쉼표로 구분: 도구 slug (`registry.ts` 의 이름, 예: `video-downloader`) 또는 카테고리 (`file`, `pdf`, `image`, `media`, `text`, `dev`, `life`) | 모든 도구 표시 |
| `SHOW_TOOLS` | 이것만 보여 줄 도구나 카테고리, 같은 형식 (예: `pdf,image,qr-code`) | 모든 도구 표시 |

- **내 PC:** `apps/web/.env.example` 을 `apps/web/.env` 로 복사 (git 에 안 올라감)
- **Docker:** 컨테이너의 환경 변수로 지정 ([Docker 로 직접 운영하기](#docker-로-직접-운영하기) 참고). 값이 바뀌면 사이트를 다시 빌드합니다.

숨긴 도구는 페이지가 만들어지지 않고 목록, 검색, 퀵슬롯에도 나오지 않으며, API 도 숨긴 서버 도구의 경로를 끕니다.

API (`apps/api`, `apps/api/.env.example` 참고) 설정:

| 변수 | 용도 | 기본값 |
|---|---|---|
| `PORT` | 서버가 받는 포트 | `8787`. 이미지에서는 `8080` |
| `TRUST_PROXY` | 클라이언트 주소를 `X-Forwarded-For` 에서 읽기 (직접 둔 리버스 프록시 뒤에서만 `true`) | `false` |
| `RATE_LIMIT_PER_MINUTE` | 클라이언트 주소별 1분당 허용 요청 수 | `60` |
| `LOG_REQUESTS` | 요청마다 한 줄 기록: 메서드, 쿼리를 뺀 경로, 상태, 시간 | `true` |
| `SERVER_TIME_PER_MINUTE` | 클라이언트 주소별 1분당 서버 시간 확인 횟수 (한 번에 사이트로 약 20번 요청) | `6` |
| `VIDEO_MAX_MB` | 비디오 다운로더가 만드는 파일의 최대 크기(MB) | `1024` |
| `VIDEO_MAX_MINUTES` | 받을 수 있는 영상의 최대 길이(분) | `120` |
| `VIDEO_CONCURRENT` | 서버에서 동시에 받는 영상 수 | `2` |
| `VIDEO_PER_HOUR` | 클라이언트 주소별 1시간당 영상 다운로드 횟수 | `10` |
| `VIDEO_WORK_DIR` | 보내기 전까지 파일을 두는 폴더 (보낸 즉시 삭제) | 시스템 임시 폴더, 이미지에서는 `/work` |
| `YTDLP_PATH` | yt-dlp 명령 | `yt-dlp` |
| `HIDE_TOOLS`, `SHOW_TOOLS` | 사이트와 같은 목록. 숨긴 서버 도구의 경로는 404 로 응답 | 모든 도구 켜짐 |
| `SITE_DIR` | API 와 함께 제공할 빌드된 사이트 (`apps/web/dist`) | `/api` 만 제공. 이미지에서는 `/app/apps/web/dist` |
| `APP_VERSION` | `/api/health` 가 알려 주는 버전 (게시된 이미지에 들어 있음) | 패키지 버전 |

## 프로젝트 구조

```
quick-slot/
├─ apps/api/                 # 일부 서버 도구용 API (Node 24 위의 Hono)
├─ apps/web/                 # 웹사이트 (Astro + React islands + Tailwind CSS)
│  ├─ src/
│  │  ├─ tools/registry.ts   # ★ 툴 목록 (홈·검색·독이 모두 여기서 읽음)
│  │  ├─ tools/<분류>/       # 툴마다 React 컴포넌트 하나
│  │  ├─ i18n/               # 사전: ko.ts (타입 기준), en.ts, ja.ts
│  │  ├─ views/              # 모든 언어가 같이 쓰는 페이지 템플릿
│  │  ├─ pages/              # 주소: 한국어 /…, 영어·일본어 /[lang]/…
│  │  ├─ components/         # 검색, 설정 시트, 독, 공용 UI
│  │  ├─ lib/                # 파일·ZIP, 메타데이터 제거, 슬롯, 테마, 독 설정
│  │  └─ styles/global.css   # 디자인 토큰과 글래스 디자인 시스템
│  └─ public/
├─ deploy/entrypoint.sh      # 컨테이너 시작: 설정이 바뀌었으면 사이트를 다시 빌드하고 서버 실행
├─ Dockerfile                # 이미지: API 와 사이트를 함께 제공하는 Node 서버
├─ docker-compose.yml        # 게시된 이미지를 실행
├─ docs/assets/              # README 스크린샷
└─ AGENTS.md                 # 사람과 AI 에이전트를 위한 기여 규칙
```

## 툴 추가하기

1. `apps/web/src/tools/registry.ts` 에 항목 추가
2. `apps/web/src/i18n/ko.ts`, `en.ts`, `ja.ts` 의 `tools` 에 이름·설명 추가 (키가 빠지면 타입 오류)
   `status: 'soon'` 이면 여기서 끝입니다. 세 언어로 "준비 중" 페이지가 자동 생성됩니다.
3. `apps/web/src/tools/<분류>/MyTool.tsx` 컴포넌트 작성
   UI 문구는 모두 사전에 넣고 `useT()` 로 읽고, `export default withI18n(MyTool)` 로 내보냅니다.
4. `apps/web/src/views/ToolPage.astro` 의 "Tool component wiring" 블록에 연결:
   ```astro
   {slug === 'my-tool' && <MyTool client:load lang={lang} />}
   ```
   첫 화면이 현재 시각·랜덤 값·브라우저 정보에 따라 달라지면 `client:only="react"` 를 씁니다.
5. 툴의 `status` 를 `'ready'` 로 변경

## 다국어

| 언어 | 주소 |
|---|---|
| 한국어 | `/` |
| English | `/en/` |
| 日本語 | `/ja/` |

언어마다 정적 페이지가 따로 만들어지고 `hreflang` 링크로 연결됩니다. 브라우저 언어로 자동 이동시키지 않습니다. 그러면 대부분 영어로 접속하는 검색엔진 로봇이 한국어·일본어 페이지를 보지 못합니다. 대신 제안 배너를 띄우고, 사용자가 언어를 직접 고른 뒤에만 이동합니다.

## Docker 로 직접 운영하기

QuickSlot 은 **Docker 이미지 하나**(`ghcr.io/wollu-dev/quick-slot`)로 배포되고, `linux/amd64` 와 `linux/arm64` 를 지원합니다. 안의 Node 서버 하나가 `/api` 에 응답하고 웹사이트도 8080 포트로 제공합니다. 아무것도 저장하지 않으므로 백업할 데이터베이스나 데이터 폴더가 없습니다.

### 빠르게 실행하기

```bash
docker run -d --name quickslot -p 8080:8080 --restart unless-stopped ghcr.io/wollu-dev/quick-slot:latest
```

<http://localhost:8080> 을 열면 됩니다. 내 컴퓨터에서 써 보기에는 이것으로 충분합니다.

### 버전 고르기

GitHub 릴리스마다 이미지가 여러 태그로 게시됩니다. `main` 머지로는 아무것도 게시되지 않으므로, 서버는 새 버전을 받을 때만 바뀝니다.

| 태그 | 받는 것 |
|---|---|
| `1.2.0` | 정확히 그 릴리스. 다른 태그를 고르기 전까지 바뀌지 않음 |
| `1.2` | 최신 `1.2.x`. 버그 수정은 받고, 다음 기능 릴리스로는 넘어가지 않음 |
| `latest` | 가장 최신 릴리스 |

새 버전 소식을 받으려면 GitHub 저장소에서 **Watch → Custom → Releases** 를 켜세요.

### 설정

설정은 환경 변수(`-e 이름=값`)로 넣습니다. 자주 쓰는 것:

| 변수 | 예 | 하는 일 |
|---|---|---|
| `SITE_URL` | `https://tools.example.com` | 공개 주소. `canonical` 과 언어 링크에 쓰임. 내 컴퓨터에서만 쓸 때는 빼도 됨 |
| `HIDE_TOOLS` | `video-downloader,server-time` | 뺄 도구나 카테고리 |
| `SHOW_TOOLS` | `pdf,image,qr-code` | 또는 남길 것만 |
| `TRUST_PROXY` | `true` | 방문자 주소를 `X-Forwarded-For` 에서 읽음. 직접 둔 리버스 프록시 뒤에서만 |

전체 변수는 [설정](#설정)에 있습니다. `SITE_URL`, `HIDE_TOOLS`, `SHOW_TOOLS` 가 기본값과 다르면 컨테이너가 시작할 때 사이트를 빌드하고 (30초쯤, 로그에 `site built`), 값이 바뀔 때만 다시 빌드합니다.

### Docker Compose

[`docker-compose.yml`](docker-compose.yml) 을 받고 옆에 `.env` 파일을 만듭니다:

```bash
QUICKSLOT_VERSION=latest         # 또는 버전 태그 ("버전 고르기" 참고)
QUICKSLOT_PORT=8080
SITE_URL=https://tools.example.com
HIDE_TOOLS=video-downloader
```

```bash
docker compose up -d
```

### HTTPS 와 리버스 프록시

다른 기기에서도 쓰려면 HTTPS 뒤에 두세요. 브라우저는 화면 녹화, 카메라(QR 읽기), 클립보드를 HTTPS 페이지나 `localhost` 에서만 허용합니다. 8080 포트 앞에 원하는 리버스 프록시를 두고, 컨테이너에는 `TRUST_PROXY=true` 를 넣습니다.

QuickSlot 은 `X-Forwarded-For` 의 **첫 번째** 주소로 요청 수를 제한합니다. 그래서 프록시는 방문자가 보낸 값 뒤에 덧붙이지 말고, 이 헤더를 방문자 주소로 **바꿔서** 넘겨야 합니다.

Caddy (인증서를 알아서 받고, 기본 설정으로 헤더를 바꿔 넘김):

```
tools.example.com {
    reverse_proxy localhost:8080
}
```

nginx:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;   # 덧붙이는 $proxy_add_x_forwarded_for 대신 바꿔 넣기
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;                             # 영상 다운로드를 쌓아 두지 않고 바로 흘려보냄
    proxy_read_timeout 300s;
}
```

프록시 앞에 Cloudflare 같은 CDN 이 있으면, CDN 이 알려 주는 주소(Cloudflare 는 `CF-Connecting-IP`)를 넘기세요. 예를 들어 Caddy 에서는 `header_up X-Forwarded-For {http.request.header.CF-Connecting-IP}` 를 쓰고, CDN 에서 온 연결만 받도록 막아 두세요.

프록시도 Docker 로 돌린다면 두 컨테이너를 같은 네트워크에 연결하고 `-p` 는 빼세요. 프록시는 컨테이너 이름으로 `quickslot:8080` 에 접속하고, 호스트에는 포트가 열리지 않습니다.

### 업데이트

```bash
docker compose pull && docker compose up -d      # Compose 를 쓸 때
docker image prune -f                            # 이전 이미지 정리
```

고정 버전 태그를 쓰면 먼저 `QUICKSLOT_VERSION` 을 바꾸세요. `docker run` 으로 띄웠다면 새 이미지를 받고, 컨테이너를 지운 뒤 같은 옵션으로 다시 띄웁니다. 정해진 때 자동으로 업데이트하려면 cron 이나 시스템의 작업 스케줄러에서 위 Compose 명령을 실행하세요. `1.2` 같은 태그를 쓰면 버그 수정만 저절로 들어옵니다. 컨테이너가 다시 시작하는 몇 초 동안은 사이트에 접속할 수 없고, `SITE_URL` 이나 도구 설정을 넣었다면 다시 빌드하는 시간이 더해집니다.

### 필요한 것

- Linux 의 Docker (`amd64` 또는 `arm64`) 나 Docker Desktop. 32비트 ARM 은 지원하지 않습니다.
- 내려받는 크기는 약 300 MB 입니다. 시작할 때의 사이트 빌드에 메모리가 꽤 들어서, `SITE_URL` 이나 도구 설정을 넣으면 아주 작은 기기 (메모리 1 GB 안팎) 에서는 힘들 수 있습니다.
- 비디오 다운로더는 각 파일을 보낼 때까지만 `/work` (`docker-compose.yml` 의 볼륨) 에 둡니다.

### 이미지 직접 빌드하기

```bash
git clone https://github.com/wollu-dev/quick-slot.git && cd quick-slot
docker compose build      # 또는: docker build -t quickslot .
```

### 릴리스 게시하기 (관리자)

1. 버전 태그로 릴리스를 만듭니다: `gh release create v1.2.0 --generate-notes` (또는 GitHub 의 Releases 에서).
2. Release 워크플로 (`.github/workflows/release.yml`) 가 `linux/amd64`, `linux/arm64` 용 이미지를 빌드해 올립니다. 사전 릴리스(pre-release)는 자기 버전 태그만 받고 `latest` 는 받지 않습니다. 실행이 실패하면 고친 뒤 같은 태그로 **Run workflow** 를 실행합니다.
3. 처음 한 번은 GitHub 프로필 → Packages 에서 `quick-slot` 패키지의 공개 범위를 public 으로 바꿔야 서버가 로그인 없이 받을 수 있습니다.

## 기여하기

기여를 환영합니다! GitHub Flow 를 따릅니다: `main` 에서 브랜치를 만들고, PR 을 열고, CI 가 통과하면 squash merge 합니다.

먼저 **[AGENTS.ko.md](AGENTS.ko.md)** 를 읽어 주세요. 코드·디자인·다국어·커밋·PR 규칙이 있고, 사람과 AI 코딩 에이전트 모두에게 적용됩니다. (원본: [AGENTS.md](AGENTS.md), 영어)

## 라이선스

[MIT](LICENSE) © 2026 정재윤 (Jaeyun Jung, WolLu)
