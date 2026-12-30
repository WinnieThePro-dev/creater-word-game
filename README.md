# 조물주, 영단어를 곁들인 — 독립 웹 버전 (GitHub Pages용)

Pickle 미니앱(`조물주, 영단어를 곁들인`)의 기존 디자인, 화면 구성, 픽셀아트, 사운드, 게임 규칙을 그대로 유지하면서 **Pickle 없이 일반 웹 브라우저와 GitHub Pages에서 독립 실행**되도록 정리한 정적 웹사이트입니다.

## 파일 구성

- `index.html` — 전체 HTML / CSS / JavaScript / 픽셀아트 SVG 렌더러 / Web Audio API 사운드 합성기가 포함된 단일 파일 (`219 KB`, 약 `5,847줄`)
- `.nojekyll` — GitHub Pages가 파일을 Jekyll 처리 없이 그대로 서빙하도록 하는 설정 파일
- `README.md` — 구조 분석, Pickle 의존성 비교, 배포 방법 안내

> 별도의 이미지 파일(`.png`, `.jpg`, `.gif`)이나 오디오 파일(`.mp3`, `.wav`)은 **0개**입니다. 모든 그래픽은 코드로 그리는 32×32 픽셀아트 SVG/CSS이며, 모든 배경음악·효과음은 Web Audio API로 실시간 합성합니다.

## Pickle 전용 요소 → 독립 웹 전환 내역

| 항목 | Pickle 미니앱 | 독립 웹 (GitHub Pages) |
| --- | --- | --- |
| `<html data-wide>` | Pickle 앱 전용 레이아웃 속성 | 제거 (`<html lang="ko">`) |
| 픽셀 폰트 (`Galmuri11`, `Press Start 2P`) | 앱 내장 폰트 의존 | CDN `<link>` 추가 (오프라인 시 기본 폰트 fallback) |
| 게임 데이터 저장 | `localStorage` (`creator_v3_*`) | 그대로 브라우저 `localStorage` 사용 |
| 버그/피드백 제보 (`api/bug-report`) | Pickle Flask 백엔드(`app.py`) → SQLite + Formspree | 브라우저에서 Formspree(`https://formspree.io/f/xljnzvro`)로 직접 `POST` |
| 이미지/사운드 리소스 | 없음 (코드 생성) | 그대로 유지 |

### 브라우저 저장 키 (`localStorage`)
- `creator_v3_profile` — 어휘 레벨 진단 및 프로필
- `creator_v3_room_name` — 방 이름
- `creator_v3_c_0` ~ `creator_v3_c_2` — 생명체(최대 3마리) 외형·위치·각성 상태
- `creator_v3_notebook` — 외운 단어 공책
- `creator_v3_dust` — 마법가루 수량
- `creator_v3_themes` / `creator_v3_theme_active` — 방 테마
- `creator_v3_props` / `creator_v3_pocket` — 배치된 장식·주머니
- `creator_v3_settings` — 사운드·BGM·바깥 배경 테마·시작 슬라임 색

## GitHub Pages에서는 그대로 구현할 수 없는 부분 (정직한 안내)

1. **`app.py` 서버 및 `bug_reports.db` (SQLite)**: GitHub Pages는 정적 파일 호스팅만 지원하므로 Python/Flask 서버와 서버 측 DB는 실행할 수 없습니다. 대신 버그/피드백 제보는 Formspree를 통해 메일함과 Formspree 대시보드로 바로 전송됩니다.
2. **Formspree 엔드포인트 숨김 불가**: 정적 HTML에서 직접 POST하므로 `https://formspree.io/f/xljnzvro` 주소는 소스코드에 노출됩니다. (수신 이메일 주소는 계속 노출되지 않습니다.)
3. **기기 간 자동 동기화**: 현재는 브라우저 `localStorage`만 사용하므로 기기/브라우저를 바꾸면 기록이 연동되지 않습니다. 추후 Firebase나 Supabase 같은 백엔드를 연결하면 계정 동기화와 친구 추가가 가능합니다.
4. **Pickle 앱 내 `theme-color` 상단 바 연동**: Pickle 앱 자체 상단 바가 아니라 브라우저 주소창/모바일 UI 테마 색으로만 동작합니다.

## 로컬 실행 방법

1. `index.html`을 크롬/사파리 등으로 바로 열기
2. 또는 로컬 서버로 실행:
   ```bash
   python3 -m http.server 8000
   ```
   브라우저에서 `http://localhost:8000` 접속

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소 생성 (예: `creator-word-game`, Public)
2. 이 폴더의 `index.html`, `.nojekyll`, `README.md`를 저장소 루트에 업로드(Push)
3. 저장소 **Settings → Pages → Build and deployment**
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` 선택 후 **Save**
4. 1~2분 후 `https://<아이디>.github.io/creator-word-game/` 주소로 접속 가능!
