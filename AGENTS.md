# Full Stack Team1 공동작업규칙

관리: @vscodereader(최성원, 팀장) · 수정일: 2026-12-11 (블로그 초기화 때 남기는 칸, 스팸 필터·블로그 정보 새 칸·블록 정렬 화면 연결 완료, 프론트 PR 팀장 단독 병합 반영)

모든 팀원과 AI는 작업 전에 이 파일 전체를 읽는다. **1절 "과제 명세"의 필수 항목은 이 문서의 다른 모든 규칙·결정보다 우선한다.** 사용자 지시가 규칙과 다르면 최신 지시를 따르고 문서도 함께 갱신한다. 이전 대화 없이 이 파일과 해당 개발 저장소의 실제 설계·설정으로 작업을 이어갈 수 있어야 한다.

## 0. 적용 대상과 먼저 읽을 것

- 기준 조직: https://github.com/Full-Stack-Team1
- 상세 규칙: https://github.com/Full-Stack-Team1/.github/blob/main/AGENTS.md
- `profile/README.md`는 조직 첫 화면의 프로젝트 소개·과업·팀 구성·협업 요약이다. 상세 규칙 전문을 중복 복사하지 않고 이 파일을 링크한다. `.github` 저장소에는 루트 README를 중복 생성하지 않는다.
- `.github`는 조직 소개·공통규칙 저장소다. 제품 개발 저장소와 혼동하지 않는다. 제품 개발 저장소는 `Full-Stack-Team1/blog-cms`(비공개)다.
- 작업할 개발 저장소의 README, 설계서, 해당 폴더의 AGENTS.md가 있으면 함께 읽는다. CLAUDE.md가 있으면 그 안내도 확인한다. 존재하지 않는 폴더별 규칙 파일을 있다고 가정하거나 링크하지 않는다.
- 규칙 파일을 임의로 늘리지 않는다. 기존 규칙과 문서 위치를 먼저 확인하고 공통 내용은 한 곳에서 관리해 링크한다.

## 1. 프로젝트

- 팀: Full Stack Team1. 주제: **블로그 및 콘텐츠 관리 시스템 구축**.
- 세 영역: 콘텐츠 관리, 사용자 및 댓글 관리, SEO 및 성능 최적화. 영역마다 해야 할 일은 아래 "과제 명세"를 따른다.
- 과제 명세는 해야 할 목표이며 구현 완료 상태가 아니다. 기술 스택은 아래 "확정 기술 스택"을 따른다. 상세 기능·폴더 세부 구조·운영 주소는 실제 팀 설계로 확정한다. 다른 프로젝트의 기능·제외 범위·배포 정보를 그대로 적용하지 않는다.
- 웹의 PC·모바일 기능을 동일하게 제공하고 반응형으로 확인한다. 별도 네이티브 앱이나 WebView 개발은 확정된 것으로 간주하지 않는다.
- 운영 DB·환경 변수와 main 반영은 팀장 @vscodereader의 승인과 팀의 확정된 운영 절차를 따른다. 배포는 Cloudflare 배포 권한이 있는 사람이 팀장 승인 없이 할 수 있다(6절, 2026-11-25 팀장 결정). 미정인 운영 주소·제공처·DB를 만들어 적지 않는다.

### 과제 명세 — 필수는 반드시, 선택은 필수를 끝낸 뒤 (2026-12-03 받음)

과제 "프로젝트 2 기본 프로젝트 — 블로그 및 콘텐츠 관리 시스템 구축"의 요구사항이다. "명세 원문"은 받은 그대로 옮겼고, "우리 팀에서 하는 방법"은 이 원문을 지키기 위해 정한 구현 방향이다.

| 번호 | 구분 | 명세 원문 | 우리 팀에서 하는 방법 | 담당 |
| --- | --- | --- | --- | --- |
| (1)-필수1 | **필수** | 게시글 CRUD REST API 및 목록·상세 화면 구현(페이지네이션, 정렬 포함) | 글 만들기·읽기·고치기·지우기 API와 글 목록·글 보기 화면. **글 목록 API는 모두 페이지 나누기와 정렬(`sort`, 최신순·오래된순 등)을 받는다**(글 관리, 블로그 글 목록, 카테고리별 목록) | 정민성(API), 프론트(화면) |
| (1)-필수2 | **필수** | Quill 또는 TipTap 에디터 통합을 통한 서식 있는 본문 저장·렌더링 및 카테고리·태그 연결 구현 | 글쓰기 편집기에 **TipTap**을 넣는다(2026-12-03 결정. 지금 `/front` 글쓰기는 직접 만든 블록 편집기라 이대로는 명세를 맞추지 못한다). 본문은 TipTap JSON으로 저장하고 글 보기에서 같은 서식으로 그린다(허용 태그만 남겨 XSS 방지). 발행할 때 카테고리·태그를 함께 저장한다 | 프론트(편집기 화면, 최성원), 정민성(저장·렌더링·카테고리·태그. 서버 저장 검증은 완료, 2026-12-09) |
| (1)-선택1 | 선택 | 에디터 내 이미지 업로드 및 마크다운 미리보기 기능 구현 | 사진은 기존 R2 업로드 API(`POST /api/media/images`)를 편집기에 연결한다(2026-12-09 연결 완료). 마크다운 미리보기는 새로 만든다 | 정민성(사진 업로드, 완료), 최성원(마크다운 미리보기 전부, 2026-12-09 팀장 결정) |
| (1)-선택2 | 선택 | 예약 발행 및 글 수정 이력 관리 기능 구현 | 발행 창의 예약 시간에 Workers 예약 실행(Cron Triggers)으로 발행하고, 글을 고칠 때마다 이전 본문을 이력 표에 남긴다 | 정민성 |
| (2)-필수1 | **필수** | 회원가입·로그인(JWT, bcrypt 비밀번호 해시) 및 프로필 수정 기능 구현 | **이메일·비밀번호 회원가입·로그인**을 만든다. 비밀번호는 **bcrypt 해시로만** 저장하고, 로그인 상태는 **JWT**로 확인한다. Google 계정 로그인은 추가 로그인 방식으로 유지하고 로그인 뒤에는 같은 JWT를 쓴다. 프로필 수정은 `PATCH /api/blog`·`PATCH /api/me` | 박세웅(API), 프론트(로그인·회원가입·프로필 화면) |
| (2)-필수2 | **필수** | 댓글·대댓글 작성/삭제 및 부적절 댓글 신고 기능 구현, 작성자·관리자 권한 구분 | 댓글과 답글(대댓글, `parentId`) 작성·삭제, 댓글 신고. **사용자에게 역할(`role`: 일반 `user`·관리자 `admin`)을 두고**, 댓글 삭제는 작성자·글 주인·관리자만 할 수 있게 구분한다 | 박세웅 |
| (2)-선택1 | 선택 | 관리자 페이지에서 신고 댓글 처리 및 사용자 권한 변경 기능 구현 | 관리자만 들어가는 화면과 API에서 신고된 댓글을 숨기거나 지우고, 사용자 역할을 바꾼다 | 박세웅(API. 신고 처리는 완료, 사용자 목록·역할 변경 추가), 최성원(관리자 화면, 2026-12-09 팀장 결정) |
| (3)-필수1 | **필수** | 데이터베이스 스키마·인덱스 최적화 및 페이지 로딩 속도 개선(이미지 지연 로딩, 캐싱 적용), 개선 전후 응답 시간 비교 | 표·인덱스 검토, 이미지 지연 로딩(`loading="lazy"`), API·R2·화면 파일 캐싱. **바꾸기 전과 후의 응답 시간을 같은 조건으로 재서** 측정 방법과 숫자를 PR 검증 절에 표로 남긴다 | 최성원(인덱스·캐싱·측정), 프론트(이미지 지연 로딩) |
| (3)-필수2 | **필수** | SEO 친화적 URL(슬러그), 메타 태그(title, description, Open Graph), sitemap.xml 구성 | **글 주소에 슬러그를 쓴다**(글마다 `slug`를 저장, 지금 `/blog/p/:id`에서 바꾼다). Worker가 글 페이지 HTML에 `title`·`description`·Open Graph 태그를 넣고, `sitemap.xml`을 만든다 | 최성원(슬러그 열은 정민성과 협의) |
| (3)-선택1 | 선택 | Lighthouse 점수 측정 및 개선 전후 결과 보고 | 같은 페이지를 바꾸기 전후로 재서 점수를 PR에 남긴다 | 최성원 |
| (3)-선택2 | 선택 | SSR/SSG(Next.js 등) 적용을 통한 검색 노출 최적화 | 필수 SEO는 지금 스택(Vite 화면 + Worker가 메타 태그 넣기)으로 맞춘다. Next.js 등을 쓰면 기술 스택 변경이므로 2절 "규칙 예외"로 진행한다 | 최성원 |

- **필수 항목은 모두 반드시 구현하고 검증한다.** 필수 항목을 빼거나 줄이는 결정은 하지 않는다. 담당자가 기간 안에 끝내기 어렵거나 막히면 바로 이슈에 이유를 적고 팀장에게 알린다.
- 선택 항목은 자기 영역의 필수 항목을 끝낸 뒤 한다.
- 이 문서의 다른 절, `button_action.md`, 참고 서비스(네이버 블로그)의 내용이 필수 항목과 다르면 **명세가 우선**이다. 다른 부분을 발견하면 명세대로 구현하고 이슈에 적는다.
- 명세 항목과 관련된 PR은 요약에 번호를 적는다(예: `명세 (2)-필수1`).
- **(3) SEO 및 성능 최적화와 운영자(관리자) 화면은 2026-12-09 팀장 결정으로 뒤로 미룬다.** 지금은 서버에 있는 기능의 화면 연결과 (1)·(2) 항목을 먼저 끝낸다. 미루는 것이지 빼는 것이 아니므로 (3)-필수1·필수2는 그 뒤에 반드시 구현한다.

### 확정 기술 스택 (2026-11-24 팀 결정)

| 구분 | 확정 내용 |
| --- | --- |
| 개발 저장소 | `Full-Stack-Team1/blog-cms`(비공개). 프론트 `/front`, 백엔드 `/backend`, 프론트·백엔드 공용 API 요청·응답 타입 `/api` |
| 프론트 | React + TypeScript, Vite, react-router. 기존 `/front` 구성 유지. 글쓰기 편집기는 **TipTap**(과제 명세의 Quill 또는 TipTap 중 2026-12-03 팀장 결정). 무료(MIT) 확장만 쓰고 유료 Pro 확장은 쓰지 않는다. 툴바·블록 모양은 기존 `/front` 글쓰기 화면을 유지하고 TipTap은 본문 편집·저장 형식을 맡는다. **화면 스타일은 Tailwind CSS + shadcn/ui로 차차 옮긴다**(2026-12-07 팀장 결정). 새로 만드는 운영자 페이지(관리자 계정의 [운영자 모드] 화면)부터 쓰고, 기존 화면은 고칠 때 차례로 바꾼다. 다 옮기기 전까지 아직 옮기지 않은 화면은 기존 토큰 CSS로 그대로 동작해야 한다. 프론트 빌드 도구라서 백엔드·API·DB·배포 설정과는 관계없다 |
| API | TypeScript + Express를 **Cloudflare Workers**에서 실행(`cloudflare:node`의 `httpServerHandler`로 연결, `nodejs_compat` 사용) |
| DB | **Cloudflare D1**. SQL은 **SQLite 문법** 기준 |
| 이미지·첨부파일 | Cloudflare R2에 파일 저장, D1에는 파일 경로와 정보(이름·크기·종류·작성자)만 저장 |
| 배포 | React 빌드 결과와 API를 Cloudflare Workers에서 함께 제공 |
| 배포 설정·명령 | Cloudflare `wrangler`. 설정 파일은 저장소 맨 위 **`/wrangler.jsonc`** 하나로, API 시작 파일(`/backend`)·화면 파일(`/front/dist`)·D1·R2 연결과 D1 마이그레이션 폴더(`/backend/migrations`)를 함께 적는다(2026-11-24 결정). Cloudflare는 GitHub 조직과 연동되어 있고 `blog-cms`만 연결됐다 |
| 패키지 관리자 | pnpm |
| 로그인 | **이메일·비밀번호 회원가입·로그인**(과제 명세 필수, 2026-12-03). 비밀번호는 **bcrypt** 해시로만 저장하고, 로그인 상태는 **JWT**로 확인한다(JWT는 HttpOnly 쿠키에 담아 보낸다). Google 계정 로그인(Google OAuth, 2026-11-24 결정)은 추가 로그인 방식으로 유지하며, 처음 로그인하면 사용자를 만들고 같은 JWT를 발급한다. JWT 서명 키·Google OAuth 클라이언트 ID·비밀 값은 `wrangler secret`·`.dev.vars`에만 둔다 |
| 환경 분리 | 로컬 개발·테스트는 wrangler가 만드는 로컬 D1, 운영은 Cloudflare 원격 D1. 개발·테스트에 운영 D1을 쓰지 않는다 |

- MariaDB·MySQL·PostgreSQL 전용 문법(예: `AUTO_INCREMENT`, `ENUM`, `NOW()`)으로 작성하지 않는다. AI에게 작업을 맡길 때도 "Cloudflare D1(SQLite)"이라고 밝힌다.
- Workers에서는 서버 컴퓨터의 파일 시스템에 파일을 저장할 수 없다. 업로드 파일은 R2로 보낸다.
- API 요청·응답 모양은 `/api/`의 TypeScript 타입으로 정하고 프론트와 백엔드가 같은 타입을 가져다 쓴다. `/api/`에는 타입만 두고 실행 코드·비밀 값을 두지 않는다. 타입을 바꾸는 PR은 그 타입을 쓰는 프론트·백엔드 담당자 모두에게 검토를 요청한다.
- Workers는 요청마다 CPU 시간 제한이 있어 bcrypt 반복 횟수(cost)가 크면 요청이 실패할 수 있다. 실제 Cloudflare 계정 요금제의 제한 안에서 동작하는 cost를 직접 재서 정하고 그 근거를 PR에 적는다. bcrypt를 다른 방식으로 바꾸지 않는다(과제 명세 필수).
- 아직 정하지 않은 것: 백엔드 폴더 분리(보류). 정해지기 전에는 임의로 확정하지 않는다.

## 2. 일하는 순서

1. 설계서를 먼저 읽는다. 새 요청이면 해당 기능의 요구사항·동작·권한·오류·완료 기준을 이슈에 적고, 화면·버튼 동작은 `blog-cms`의 `/front/button_action.md`에 적는다. 제안·미정을 확정처럼 구현하지 않는다. 결정이 필요하면 구현 전에 질문한다. 내용이 서로 다르면 **과제 명세 필수 항목(1절) → 팀장 지시 → 이 문서와 설계서 → 참고 서비스** 순으로 따른다.
2. 4절에 따라 이슈와 브랜치를 만든다.
3. 기존 구조·공통 부품을 먼저 확인하고 5절과 실제 폴더별 규칙에 따라 구현한다.
4. 테스트 케이스를 함께 작성한다. 사전 조건·입력·기대 결과, 경계값·실패·권한·저장 후 재조회를 포함한다.
5. 해당 프로젝트에 실제 정의된 타입/정적 검사 → 테스트 → DB 변경 시 테스트 DB 통합검사 → 빌드 순서로 검증한다. 실행 명령·실제 결과 숫자를 보고한다. 다른 프로젝트의 pnpm 명령이나 도구를 있다고 가정하지 않는다.
6. 테스트 DB·테스트 사용자로 localhost에서 실제 확인한다. PC 약 1280px과 모바일 375px 둘 다 보고 화면·입력·이동·저장·오류를 확인한다. 백엔드는 API와 통합 동작을 확인한다. 확인하지 못한 것은 이유와 함께 적는다.
7. 완료한 일·남은 일·중단 인계는 해당 이슈와 PR 본문(필요하면 이슈 댓글)에 기록한다. 원래 문제 → 수정 → 검증 → 제한을 기록한다. 임시 인계가 필요하면 진행 위치·변경 파일·실행 결과·남은 일·다음 순서를 상세히 적는다.
8. 4절에 따라 커밋·PR을 작성한다. 화면 변경은 실제 확인한 폭과 4절의 대표 증거 기준에 따른 증거를 포함한다.
9. 리뷰 조건을 모두 충족한 뒤 병합한다. main 병합·운영 DB 마이그레이션은 팀장의 지시나 승인을 받는다. 배포는 승인 없이 할 수 있다(6절).

임의로 중단하지 않는다. 중단이 필요하면 이유를 말하고, 오래 걸리면 진행 상황을 알린다. 요청한 범위만 작업하고 범위 밖 문제는 임의 수정하지 말고 보고한다.

### 규칙 예외 — 막히면 직접 처리하고 주석으로 남긴다 (2026-12-03)

- 이 문서의 규칙대로 하면 과제 명세를 맞출 수 없거나 구현이 막히는 경우(예: 라이브러리가 Workers에서 동작하지 않음, 규칙끼리 부딪힘) **담당 팀원이 팀장 승인을 기다리지 않고 직접 예외 처리하고 진행할 수 있다.**
- **예외 주석은 아래 두 경우에만 쓴다.**
  1. 1절 "확정 기술 스택"에 없는 라이브러리·도구·서비스를 **추가**하거나, 표에 있는 것을 다른 것으로 **바꿀** 때(예: Next.js 도입, 검증 도구 교체)
  2. 프로젝트 주제(블로그·콘텐츠 관리)와 **관계없는 기능·데이터**를 넣을 때(예: 수영할 때 심박수 기록)
- 기존 규칙대로 해도 과제 명세를 지키고 문제가 없으면 예외가 아니므로 주석을 쓰지 않는다. 변수 이름·함수 나누기 같은 사소한 구현 방식 차이도 주석을 쓰지 않는다.
- 주석은 예외를 적용한 코드 바로 위에 **한국어로 아래 문장 그대로** 쓴다(5절 "코드 주석은 영어"의 예외).

```ts
// 규칙 예외: 이 부분 기존 개발규칙에는 "<규칙 문장>"라고 적혀있는데 <상황> 때문에 예외처리하고 진행함
// 예) 규칙 예외: 이 부분 기존 개발규칙에는 "프론트는 React + Vite"라고 적혀있는데 검색 노출용 SSR(명세 (3)-선택2) 때문에 예외처리하고 진행함
```

- 주석을 쓸 수 없는 파일(예: `package.json`)이면 같은 문장을 PR 본문에 적는다.
- 예외를 쓴 PR은 본문 `## 리뷰`에 `규칙 예외: <파일 경로> — <주석 문장>`을 적어 리뷰어가 확인하게 한다. 팀장은 이를 보고 필요하면 규칙을 고친다.
- 예외로도 바꿀 수 없는 것: 과제 명세 필수 항목을 빼거나 줄이기, 6절 보안(비밀 값·운영 DB), `main` 병합·운영 DB 변경 승인, 이슈·PR·리뷰·병합 조건.

## 3. 소통 방식

- 한국어로 짧고 쉽게 설명하고 전문 용어는 풀어 쓴다.
- 예상 시간은 범위·진행 상태·미정 사항을 바탕으로 안내하고 근거 없이 같은 시간을 반복하지 않는다.
- 사용자가 직접 작업한다고 하면 사용자 환경에 맞는 명령과 실행 위치를 안내한다. Windows PowerShell에서는 그 문법을 따른다.
- PC·모바일에서 같은 기능을 제공한다.

## 4. Git 규칙 (2026-11-20 팀 공통규칙)

### 파트와 담당자

| 파트 | GitHub 계정 |
| --- | --- |
| 프론트 | @erka246000, @minhyeonhong086-maker(민현홍), @vscodereader(최성원) |
| 백엔드 | @PswHp(박세웅, GitHub 표시 이름 Harry Park), @minseongdeveloper(정민성), @vscodereader(최성원) |

`vscodereader`는 팀장이며 프론트와 백엔드를 모두 맡는다. 제품 저장소 `blog-cms`의 생성자이자 조직 소유자(Owner)다.

- **2026-12-09 현재 프론트 화면 작업은 모두 최성원(@vscodereader)이 맡는다**(팀장 결정). 이 문서의 담당 칸에 "프론트"라고 적힌 화면 작업도 최성원에게 돌린다. 백엔드 담당자는 화면을 만들지 않고 API·표·테스트만 만든다.

### 백엔드 담당 영역과 구현 목록 (2026-11-24)

| 이름 | 영역 | 포함 기능 |
| --- | --- | --- |
| 정민성(@minseongdeveloper) | 콘텐츠 관리 | 글 작성·수정·삭제, 목록 페이지 나누기·정렬, 태그·카테고리 관리, 편집기(TipTap) 본문 저장·렌더링 |
| 박세웅(@PswHp) | 사용자·댓글 | 회원가입·로그인(JWT·bcrypt)·인증, 댓글·대댓글 작성·삭제·신고, 프로필 수정, 작성자·관리자 권한 |
| 최성원(@vscodereader) | SEO·성능 | DB 스키마·인덱스 최적화, 슬러그 주소·메타 태그·sitemap.xml, 로딩 속도 개선(이미지 지연 로딩·캐싱), 개선 전후 응답 시간 비교 |

- 영역별 과제 명세 필수·선택 항목은 1절 "과제 명세" 표를 따른다. 아래 표와 다르면 명세가 우선이다.

- 기준 문서: `blog-cms`의 `/front/button_action.md`(버튼마다 지금 동작·서버 연결 시 할 일·API·검증·오류 문구). 아래 "절"은 이 문서의 절 번호다. 프론트 화면은 `/front/src/screens/…`, 더미 데이터는 `/front/src/dummy/…`에서 확인한다.
- `button_action.md`의 0절 "스택"과 0-2절 표는 2026-11-25 D1(SQLite) 기준으로 고쳤다(blog-cms #28). 2026-12-03 과제 명세(JWT·bcrypt 로그인, TipTap 본문, 슬러그, 정렬, 답글·신고·관리자)도 반영했다(blog-cms #65·#66). **구현은 1절 "확정 기술 스택"(Express on Workers + D1)과 과제 명세를 따른다.** API 주소·요청·응답 모양은 그대로 따른다.
- 각자 맡은 영역의 API·D1 표·마이그레이션·테스트를 만든다. 다른 사람 영역의 표·API를 바꿔야 하면 이슈에서 해당 담당자와 먼저 범위를 정한다. 여러 영역이 함께 쓰는 표(예: 글·댓글이 참조하는 사용자 표)는 이슈에 연결 관계를 적고 관련 담당자 모두에게 검토를 요청한다.
- 구현 순서: ① 로그인·사용자(박세웅)와 공통 기반이 먼저 있어야 다른 API가 "누가 요청했는지"를 안다 → ② 글·카테고리·첨부(정민성), 댓글(박세웅) → ③ 목록·검색·통계·캐싱·SEO(최성원).
- 아래 표 이름은 제안이다. 최종 이름·열은 담당자가 설계하고 최성원이 스키마를 검토한다.

#### 정민성 — 콘텐츠 관리

| 기능 | 화면(주소) | API | 기준 절 |
| --- | --- | --- | --- |
| 자동저장·임시저장 | 글쓰기 `/blog/write` 위 막대 | `POST /api/posts/drafts`, `PUT /api/posts/drafts/:draftId`, `GET /api/posts/drafts/count`, `GET /api/posts/drafts`, `GET/DELETE /api/posts/drafts/:id` | 1-1, 1-2, 1-4 |
| 발행·수정 | 글쓰기 [발행] 창 | `GET /api/posts/publish-defaults`, `POST /api/posts/:id/publish`(카테고리·주제·공개 범위·태그·옵션·대표 사진 `coverPhotoId`), `GET /api/posts/:id` | 1-3 |
| 글 읽기 | 글 보기 `/blog/p/:slug`(명세 필수 슬러그 주소, 지금 화면은 `/blog/p/:id`), 내 블로그·남의 블로그 `/blog/me`·`/blog/u/:id` | `GET /api/posts/:id`, `GET /api/blogs/:userId`의 글 목록(카테고리별, 페이지 나누기·정렬은 명세 필수). 글 주소는 슬러그로 바뀐다(최성원 "SEO 친화 URL") | 8-4, 8-5 |
| 글 관리 | 블로그 관리 > 글 관리 `/blog/manage/posts` | `GET /api/manage/posts?state=&category=&page=&sort=&field=&q=`(정렬 `sort`는 명세 필수로 추가), `PATCH /api/posts/bulk`, `PATCH /api/posts/:id`, `DELETE /api/posts` | 8-13 |
| 페이지·공지·서식 | `/blog/manage/pages`·`notices`·`templates` | `GET/DELETE /api/manage/{pages\|notices\|templates}` | 8-13 |
| 카테고리 | 블로그 관리 > 카테고리, 발행 창, 블로그 왼쪽 메뉴 | `GET /api/categories`, `PUT /api/categories`(트리·순서, 글 있는 카테고리 삭제는 409), `GET /api/blogs/:userId/categories`, 카테고리 표시 설정 `PATCH /api/blog/settings { category }` | 1-3, 8-5, 8-13 |
| 태그 | 발행 창 태그 입력(최대 30개), 글 관리 검색(태그) | 발행 API의 `tags` 저장(`post_tags` 갈아끼우기) | 1-3 |
| 본문 저장·보안 | 글쓰기 전체 | TipTap JSON 본문 저장(명세 필수), 글 보기에서 같은 서식으로 렌더링, 검색용 `plain_text` 추출, 본문 HTML 허용 태그만 남기기(XSS) | 0, 0-1 |
| 사진·파일(R2) | 글쓰기 사진·파일·사진 편집 | `POST /api/media/images`, `POST /api/media/images/:id/edit`, `GET /api/media/:id`, `POST /api/media/files`, `GET /api/media/:id/download` | 3-1, 3-2, 3-5 |
| 링크 카드 | 글쓰기 1행 "링크" | `POST /api/link-preview`(내부망 주소 차단·리다이렉트 3회·5초·64KB 제한) | 2-7 |
| 장소 | 글쓰기 1행 "장소" | `GET /api/places/search?q=`, `GET /api/places/static-map?lat=&lng=`(제공처는 네이버·구글 두 곳, 2026-11-25 팀장 결정. 하루길처럼 사용자가 제공처를 고르고, 각 회사 결과는 그 회사 지도에만 표시. 글 속 지도를 이미지로 할지 움직이는 지도로 할지는 미정). **2026-12-09 팀장 결정: 글 속 지도는 움직이는 지도로 하고, 장소 검색·네이버·구글 지도 SDK·화면 이동까지 전부 최성원이 맡는다(하루길 `vscodereader/harugil` 코드 재사용). 정민성은 하지 않는다** | 2-9 |
| 맞춤법 | 글쓰기 맞춤법 막대 | `POST /api/spellcheck`(맞춤법 제공처는 팀 결정 필요). **2026-12-09 팀장 결정: 맞춤법 기능은 뺀다(서버 API를 만들지 않고, 화면의 맞춤법 버튼은 최성원이 지운다)** | 2-3 |

- 제안 표: `posts`, `categories`, `post_tags`, `media`. 임시저장은 별도 표 없이 `posts`의 `status='DRAFT'` 행으로 저장한다(2026-11-25 결정, `post_drafts` 표는 만들지 않는다). 이미 발행한 글을 고치는 흐름은 `feat/backend-post-publish`에서 정한다. 글 주소용 `slug` 열은 최성원과 함께 정한다. 예약 발행·수정 이력(명세 선택)은 필수를 끝낸 뒤 한다. 정민성 영역의 필수(글 CRUD·목록 정렬·페이지, TipTap JSON 저장 검증, 카테고리·태그)는 끝났으므로 2026-12-09부터 진행한다(아래 "2026-12-09 남은 작업 배분").

#### 박세웅 — 사용자·댓글

| 기능 | 화면(주소) | API | 기준 절 |
| --- | --- | --- | --- |
| 회원가입·로그인·로그아웃 | 로그인 화면(이메일·비밀번호 입력과 Google 로그인 버튼), 회원가입 화면, 오른쪽 위 로그아웃 버튼 | 이메일·비밀번호 회원가입(비밀번호 bcrypt 해시 저장)·로그인(비밀번호 확인→JWT 발급) API(명세 필수), Google OAuth 로그인 시작·콜백(코드 교환→사용자 조회·생성→JWT 발급. **2026-12-09부터 최성원이 만든다** — `feat/backend-auth-google-login`에 박세웅 작업이 없어서), `GET /api/me`(로그인 사용자·테마), `PATCH /api/me { theme }`, `DELETE /api/session` | 0, 5, 9 |
| 인증·권한 확인 | 모든 API | JWT 확인(서명·만료), 요청마다 사용자 확인(비로그인 401), 역할 확인(관리자 `admin`만 되는 작업은 일반 사용자면 403), 블로그 주인 확인(남이면 403, 남의 비공개 글은 404). 로그인 미들웨어는 사용자 id를 `res.locals.userId`에 넣고, 모든 API는 이 값만 쓴다(2026-11-25 결정, 요청 본문·주소의 id로 본인을 판단하지 않는다). auth 병합 전에는 각 담당자가 임시 id로 개발한다 | 0 |
| 댓글 | 글 보기·피드의 댓글, 휴대폰 댓글 시트, 댓글 모음 `/blog/me/comments` | `GET/POST /api/posts/:id/comments`(답글은 `parentId`, 명세 필수), `PATCH/DELETE /api/comments/:id`(삭제는 작성자·글 주인·관리자), `POST/DELETE /api/comments/:id/like`, `GET /api/me/comments`(내 글에 달린 댓글) | 8-3, 8-5 |
| 댓글 관리 | 블로그 관리 > 댓글·방명록·휴지통 | `GET /api/manage/comments?kind=comment\|guestbook&trash=&view=&q=`, `POST /api/manage/comments/trash`, `POST …/restore`, `DELETE …/comments`. **방명록(`kind=guestbook`)은 2026-12-09부터 표·API·화면 전부 최성원**, 박세웅은 댓글만 | 8-13 |
| 댓글 설정·스팸 | 블로그 관리 > 댓글·방명록 설정, 설정 > 댓글·안부글 권한 | `PATCH /api/blog/settings { comments }`(8-13 로그인 조건과 8-15 댓글·안부글 대상을 한 칸에, 2026-11-25), `PUT /api/blog/spam-filters`(걸린 새 댓글은 휴지통) | 8-13, 8-15 |
| 신고 | 글 ⋯ 메뉴 [신고하기], 댓글 신고(명세 필수) | `POST /api/reports`(글·댓글 모두) | 8-2 |
| 관리자 페이지(명세 선택) | 관리자만 들어가는 화면(새로 만듦) | 신고된 댓글 숨기기·삭제, 사용자 역할 변경. 신고 목록·처리 API(`/api/admin/reports`)는 완료. 사용자 목록·역할 변경 API는 박세웅이 추가하고, **관리자 화면은 2026-12-09부터 최성원** | — (추가) |
| 프로필 | 블로그 커버·홈편집 `/blog/me/edit`, 설정 > 블로그 정보 | `GET /api/blogs/:userId`(프로필 부분), `PATCH /api/blog { title, nickname, intro, image, icon, favicon, cover, phone, address, sections, defaultView }`(홈편집·블로그 설정·블로그 정보 모두 이 API 하나, 2026-11-25) | 8-5, 8-6, 8-13, 8-15 |
| 권한 관리 | 블로그 관리 > 팀블로그, 설정 > 차단 설정·차단된 글목록 | `GET /api/blog/members`, `POST /api/blog/members/invite`, `PATCH /api/blog/members/:id { role }`, `GET /api/blog/blocked`, 차단 설정은 댓글 설정의 `comments.spamToTrash`와 스팸 필터(`body[]`=차단할 단어, `name[]`=차단할 사용자) | 8-13, 8-15 |

- 제안 표: `users`(이메일·bcrypt 비밀번호 해시·역할 `role`·Google 계정 연결), `comments`(답글용 `parent_id`), `comment_likes`, `reports`, `blog_members`, `blocks`.

#### 최성원 — SEO·성능

| 기능 | 내용 | 기준 절 |
| --- | --- | --- |
| DB 스키마 최적화 | 모든 담당자의 D1 표·마이그레이션 검토, 목록·검색 쿼리 인덱스, `plain_text` 검색 방식 | 0-2 |
| SEO 친화 URL | 글 주소에 슬러그를 쓴다(명세 필수, 지금 `/blog/p/:id`에서 바꾸고 블로그 설정의 "포스트 주소" 숫자·문자 선택과 연결), 블로그 주소 설정 `PATCH /api/blog/settings { address }` | 8-0, 8-13 |
| 메타 태그 | 화면이 React(SPA)라 검색엔진이 글 제목·설명을 못 본다 → Worker가 글 페이지 HTML에 `<title>`·`description`·공유 미리보기(og) 태그를 넣어 보낸다 | — (추가) |
| 사이트맵·RSS | `sitemap.xml`, `robots.txt`, RSS(블로그 설정의 RSS 전체·부분 공개, 10~50개) `PATCH /api/blog/settings { rss }` | 8-13 (일부 추가) |
| 로딩 속도·캐싱 | 목록·홈 API 응답 캐싱, R2 사진의 캐시 헤더, 화면 파일 캐싱, 이미지 지연 로딩(프론트와 함께) | — (추가) |
| 개선 전후 응답 시간 비교(명세 필수) | 인덱스·캐싱을 넣기 전에 먼저 같은 조건으로 응답 시간을 재 두고, 넣은 뒤 다시 재서 PR 검증 절에 표로 남긴다 | — (추가) |
| Lighthouse·SSR/SSG(명세 선택) | Lighthouse 점수 전후 보고. SSR/SSG는 기술 스택 변경이라 2절 "규칙 예외"로 진행 | — (추가) |

#### 최성원 — 그 밖의 파트(공통 기반·피드·검색·공감·이웃·알림·통계·블로그 설정)

아래는 화면과 API는 있지만 위 세 영역 어디에도 딱 맞지 않던 기능이다. 2026-11-25 팀장 결정으로 공통 기반을 포함해 모두 최성원이 맡는다.

| 기능 | 화면(주소) | API | 기준 절 | 담당 |
| --- | --- | --- | --- | --- |
| 공통 기반 | 모든 API | 응답 형식 `{ data, revision }`·오류 `{ error, code }`, 같은 출처 확인(403)·요청 수 제한(429), `Idempotency-Key`(중복 저장 방지), `If-Match` revision(동시 수정 409), 입력 검증(zod) | 0 | 최성원(2026-11-25) |
| 홈 피드·블로그 홈 목록 | `/blog`(휴대폰 피드·넓은 화면 블로그 홈), `/blog/monthly` | `GET /api/feed`, `POST /api/feed/hide`, `GET /api/home/featured`·`popular`·`hot-topics`·`monthly-blogs`·`recommended-blogs`·`focus` | 8-2, 8-10, 8-11 | 최성원(2026-11-25) |
| 검색 | `/blog/explore`, 위 막대 검색 | `GET /api/search?q=&topic=` | 8-9 | 최성원(2026-11-25) |
| 공감·공유 | 글 ♡·보내기 | `POST/DELETE /api/posts/:id/like`, `POST /api/posts/:id/share` | 8-2 | 최성원(2026-11-25) |
| 북마크 | 글 책갈피, `/blog/bookmarks` | `PUT/DELETE /api/bookmarks/:postId`, `GET /api/bookmarks` | 8-14 | 최성원(2026-11-25) |
| 이웃 | `/blog/me/neighbors`, 설정 > 이웃 관리 | `GET /api/neighbors`, `POST/DELETE /api/neighbors/:userId`, `GET/POST /api/neighbor-groups`, `PATCH /api/neighbors/:userId { groupId }`(그룹 이동), `GET /api/neighbors/requests` | 8-7, 8-15 | 최성원(2026-11-25) |
| 알림 | `/blog/notice`, 위 막대 🔔, 블로그 홈 내 소식 | `GET/DELETE /api/notifications`, `DELETE /api/notifications/:id`, `POST /api/notifications/read`, `GET /api/me/activity` + 댓글·공감·이웃 신청 때 알림 만들기(댓글·답글 알림은 박세웅의 댓글 쓰기 API에 최성원이 넣고 박세웅에게 리뷰 요청, 2026-12-09) | 8-9, 8-10 | 최성원(2026-11-25) |
| 통계 | `/blog/me/stats`, 블로그 관리 홈·방문 통계·유입 경로 | `GET /api/stats`, `GET /api/stats/summary`, `GET /api/stats/inflow`, `GET /api/stats/referrers`, `POST /api/posts/:id/read`(조회 기록) | 8-4, 8-8, 8-13 | 최성원(2026-11-25) |
| 블로그 꾸미기 설정 | 블로그 관리 > 사이드바·메뉴·나의 링크·모바일·플러그인·콘텐츠 설정, 설정 > 기본 서체·콘텐츠 공유 | `PUT /api/blog/sidebar`, `PUT /api/blog/menu`, `PUT /api/blog/links`, `PUT /api/blog/plugins/:id`, `PATCH /api/blog/settings { sidebar, mobile, contents, font, share, timezone }` | 8-13, 8-15 | 최성원(2026-11-25) |
| 블로그 초기화 | 설정 > 블로그 초기화 | `POST /api/blog/reset`(글·사진·동영상·댓글·카테고리·R2 파일 삭제, 재확인) — 여러 영역 표를 함께 지운다. **블로그 정보의 전화번호(동의·공개 여부 포함)·영역 보이기(`sections`)·기본 보기(`defaultView`)는 지우지 않고 남긴다**(2026-12-11 팀장 결정, 프로필 사진·커버·아이콘·파비콘 칸만 비움) | 8-15 | 최성원(2026-11-25) |
| 방명록 | 블로그 방명록 쓰기 화면(새로 만듦), 블로그 관리 > 방명록 관리, 방명록 설정 | 방명록 표·쓰기·목록·관리·휴지통 API, `PATCH /api/blog/settings { comments: { guestbook, guestbookWho, guestAudience } }` | 8-13, 8-15 | 최성원(2026-12-09, 원래 박세웅) |
| Google 로그인 | 로그인 화면 [Google로 로그인] | `GET /api/auth/google/start`, `GET /api/auth/google/callback`(코드 교환→사용자 조회·생성→같은 JWT 발급) | 0, 9 | 최성원(2026-12-09, 원래 박세웅) |
| 장소 | 글쓰기 1행 "장소", 글 보기의 지도 | 장소 검색 API, 네이버·구글 지도 SDK(움직이는 지도) | 2-9 | 최성원(2026-12-09, 원래 정민성) |
| 마크다운 미리보기·관리자 화면 | 글쓰기, 관리자 화면 | 명세 (1)-선택1 마크다운 미리보기 전부, 명세 (2)-선택1 관리자 화면(API는 박세웅) | — | 최성원(2026-12-09) |

#### 화면에는 있지만 `button_action.md`에 API가 없어 추가로 구현해야 하는 것

| 할 일 | 이유 | 담당 |
| --- | --- | --- |
| 회원가입·로그인 API와 로그인·회원가입 화면 | 명세 필수인 이메일·비밀번호 회원가입·로그인(bcrypt 해시, JWT 발급)과 추가 방식인 Google 로그인(로그인 뒤 같은 JWT 발급)의 API, 로그인·회원가입 화면이 필요하다. 방법은 `button_action.md` 0절·9절에 적었다(blog-cms #65). OAuth 클라이언트는 2026-11-25 팀장이 발급했다(Google Cloud 프로젝트 `blog-cms-515807`, 클라이언트 `blog-cms-local`, 리디렉션 `http://localhost:8787/api/auth/google/callback`, 테스트 사용자 3명). 값은 팀장이 DM으로 전달하고 각자 맨 위 `/.dev.vars`에 둔다. 이메일·비밀번호 회원가입·로그인과 화면은 완료(2026-12-09). Google 로그인 API는 최성원이 만든다 | API 박세웅(Google 로그인은 최성원), 로그인·회원가입 화면 프론트 |
| 공개 범위 문장 고치기 | 기준은 `button_action.md` 8-1절(2026-11-20 결정: 글마다 공개/비공개, 다른 사람은 공개 글만, 작성자는 모두)이다. 문서는 2026-11-25 8-1절 기준으로 고쳤다(blog-cms #37: 저장 값은 화면과 같은 소문자, 이웃공개·서로이웃공개는 이웃 기능 전까지 받지 않음). 피드·검색·이웃·남의 블로그 글 목록이 이 기준으로 공개 글을 보여 준다. **이웃 기능(`neighbors` 표, 0022)이 생겼으므로 2026-12-09부터 이웃공개·서로이웃공개와 보호 글(비밀번호)을 받는다** | 정민성(글 권한) |
| 글 종류(공지·서식·페이지) 저장 | 관리 메뉴 [글쓰기 ⌄]가 `/blog/write?type=notice\|template\|page`로 가지만 저장 형식이 없다 → `posts`에 종류 열 | 정민성 |
| 기존 글 불러와 수정·삭제 | 글 관리 [수정]과 글 화면 ⋯ [수정하기]가 `/blog/write?id=`로 가지만 불러오기가 없다 → `GET /api/posts/:id?for=edit`(편집기 형식 + revision). 글 화면 ⋯ [삭제하기]는 `DELETE /api/posts { ids: [id] }`(8-4) | 정민성(프론트 연결은 프론트) |
| 태그 목록·태그별 글 | 사이드바 태그 모듈, 태그 검색 → `GET /api/tags`, 태그로 글 찾기 | 정민성 |
| 버려진 사진 정리 | 글에 묶이지 않은 사진을 하루 뒤 지우는 정리 작업 → Workers 예약 실행(Cron Triggers)으로 D1·R2 정리 | 정민성 |
| 중복 저장 키 정리 | `idempotency_keys`를 24시간 뒤 지우는 정리 작업 | 공통 기반 담당(최성원) |
| 신고 처리 | 신고를 받기만 하고 처리 규칙이 없다 → 관리자(`role='admin'`)가 확인해 숨기거나 지운다. 관리자 화면은 명세 선택. 신고 처리 API는 완료(blog-cms #183) | 박세웅(API), 최성원(관리자 화면, 2026-12-09) |
| 글 메타 태그·사이트맵·robots·RSS 출력 | SPA라 서버가 따로 만들어 줘야 검색엔진에 노출된다 | 최성원 |
| D1 마이그레이션 만들기 | `button_action.md` 0-2절 표(2026-11-25 SQLite 문법으로 수정, 제안)를 각 영역의 `/backend/migrations/` 마이그레이션 파일로 만든다 | 각 영역 담당, 검토 최성원 |
| API 요청·응답 타입 폴더 `/api/` 만들기 | 2026-11-24 결정: `blog-cms` 맨 위 `/api/`에 TypeScript 타입만 둔다. 영역별 파일(예: `/api/posts.ts`, `/api/comments.ts`, `/api/users.ts`), 공통 응답·오류 모양은 `/api/common.ts` | 각 영역 백엔드 담당이 자기 타입 작성, 폴더·`common.ts`는 공통 기반 담당(최성원) |
| 프론트 연결 | 더미 데이터를 API 호출로 바꾸고 `button_action.md` 6절의 공통 호출 함수를 만든다 | 프론트 파트 |

#### 2026-12-09 남은 작업 배분 (팀장 결정, 마감 2026-12-11(금))

2026-12-09 `main`(운영 배포본) 기준으로 서버 API와 화면을 대조해 아직 없는 것만 나눴다. 위 영역 표와 다르면 이 절이 우선한다. 항목마다 이슈 1개 = 세부 작업 브랜치 1개 = PR 1개로 하고, 위에서부터 순서대로 한다. API 모양은 `button_action.md`의 해당 절을 따른다. "제안"이라고 적은 것은 담당자가 이슈에 적고 진행하되 팀장이 바꿀 수 있다.

**정민성 (콘텐츠 관리)**

| 순서 | 할 일 | 내용 | 기준 절 |
| --- | --- | --- | --- |
| 1 | 이웃공개·서로이웃공개 글 | 발행·수정·`PATCH /api/posts/bulk`·`GET /api/manage/posts`의 `state`에서 `neighbor`·`mutual`을 받는다(지금은 400). 읽기 규칙: `neighbor`는 보는 사람이 작성자를 이웃으로 추가했을 때(`neighbors`에서 `user_id`=보는 사람, `target_id`=작성자), `mutual`은 서로 추가했을 때만 보이고 나머지는 비공개 글처럼 404. `GET /api/posts/:id`, 블로그 글 목록, 태그·카테고리 글 수에 적용한다. 댓글 API가 같은 읽기 규칙을 쓰는지 박세웅과 확인한다. 피드(`/api/feed`)는 최성원이 맞춘다. `neighbors`(0022)는 외래 키 없이 조회만 한다 | 8-1 |
| 2 | 보호 글(비밀번호, 티스토리식) | API의 `visibility`에 `protected`를 더한다. **`posts` 표는 다시 만들지 않는다**(다시 만들면 `post_tags`가 `ON DELETE CASCADE`로 모두 지워지고 — 2026-12-09 SQLite로 확인 —, 0024 인덱스를 다시 만들어야 해 이미 병합된 0024를 고쳐야 한다). 대신 0008에서 `ALTER TABLE posts ADD COLUMN password_hash TEXT`를 더하고, 보호 글은 DB에 `visibility='private'` + `password_hash` 있음으로 저장한다(비밀번호 확인을 빠뜨린 쿼리가 있어도 본문이 새지 않게 비공개 쪽을 기본으로). 글 관리 `state=protected`는 `password_hash IS NOT NULL`, `private`은 `password_hash IS NULL`인 비공개 글. 발행·수정 때 `password`를 받아 bcrypt 해시로 저장하고 어떤 응답에도 넣지 않는다. 남이 보면 목록은 제목만(요약·대표 사진 없음), `GET /api/posts/:id`는 본문 없이 `protected: true`, `POST /api/posts/:id/unlock { password }`가 맞으면 본문·틀리면 403 "비밀번호가 틀렸어요."(사용자당 분당 횟수 제한). 작성자 본인은 비밀번호 없이 본다. 글 관리 `state=protected`와 콘텐츠 설정 기본 글 상태 "보호"도 받는다. 제안: 일괄 변경으로는 보호로 바꿀 수 없다(400, 글마다 비밀번호가 필요). 비밀번호 입력 화면은 최성원 | 8-1, 8-13 |
| 3 | 공지·페이지·서식 관리 | 공지: `is_notice`는 이미 저장되므로 `GET /api/manage/notices?page=&q=`(제목 검색)·`DELETE /api/manage/notices { ids }`. 페이지·서식: `posts`에 `kind`(`post`·`page`·`template`, 기본 `post`) 열을 `ADD COLUMN`으로 더하고(0008, CHECK 포함 가능), 임시저장·발행 때 받는다. 블로그 글 목록·태그·카테고리 글 수에는 `post`만 나온다. 서식은 발행 없이 저장만 한다. `GET/DELETE /api/manage/pages`·`/api/manage/templates`(20개씩, 제목 검색). 글쓰기 `?type=` 화면 연결은 최성원 | 8-13 |
| 4 | 발행 기본값 | `GET /api/posts/publish-defaults` → `{ categoryId, visibility, options, topic }`. 발행 때 `keepDefault: true`면 `user_publish_defaults`(사용자당 한 줄, 0009)에 저장한다(지금은 받기만 하고 버림) | 1-3 |
| 5 | 링크 카드 | `POST /api/link-preview { url }` → `{ title, description, image, siteName }`, 실패하면 `{ status: "unavailable" }`. 2-7의 안전 장치 전부(http/https·80/443만, 아이디·비밀번호가 든 주소 거절, 사설·내부 IP 차단 — Workers에는 DNS 조회 함수가 없어 DoH로 먼저 확인, 리다이렉트 3번·단계마다 재검사, 5초, 앞 64KB, title 100자·description 300자 글자만, 사용자당 분당 제한). 본문에 `oglink` 노드(`url`·`title`·`description`·`image`·`siteName`)를 `post-document.ts`에 더한다 | 2-7 |
| 6 | 사진 편집 저장 | 편집은 화면 canvas(최성원). 서버는 `POST /api/media/images`가 원본 id(`editedFrom`)를 받아 `media.edited_from`(0005에 열 있음)에 저장하고, 원본이 내 사진인지 확인한다. 원본은 마지막 사본이 지워질 때 함께 지운다(#201과 연결) | 3-2 |
| 7 | 버려진 사진·파일 정리 | blog-cms #201 마무리 | — |
| 8 | 예약 발행(명세 (1)-선택2) | `publishAt` 400을 풀고 미래 시각만 받는다(최대 범위는 이슈에 정함). 예약하면 `status`는 `DRAFT` 그대로 `publish_at`에 저장하고, 예약 작업(Cron Triggers)이 시간이 된 글을 발행한다(`published_at`=`publish_at`). 지금 cron은 매시 정각이다 — 제안: 5분 간격. 예약 취소·시각 변경, 글 관리·임시저장 목록에 예약 시각 표시 칸. 발행 창의 예약 화면 연결은 최성원 | 1-3 |
| 9 | 수정 이력(명세 (1)-선택2) | `post_revisions`(`post_id`, `revision`, `title`, `doc`, `created_at`, 0009). 발행한 글을 고칠 때마다 이전 제목·본문을 남긴다. `GET /api/posts/:id/revisions`, `GET /api/posts/:id/revisions/:rev`, `POST /api/posts/:id/revisions/:rev/restore`. 본인만, 남이면 404 | 1-3 |
| 10 | TipTap 검토 | 서버 저장 검증(`post-document.ts`)은 완료. 최성원이 편집기를 TipTap으로 바꾼 PR에서 저장 JSON과 `plain_text` 추출을 검토한다. 리뷰 ①(사진·구분선·장소·파일·링크 카드·표·코드 블록의 `align` 저장)은 반영 완료(#386, 글 보기 구분선 표시 #413 → #414·#415, 2026-12-11) | 0-1, 2-2 |

- 정민성이 하지 않는 것: 맞춤법(뺌), 장소 검색·지도(최성원), 마크다운 미리보기(최성원), 슬러그·메타 태그·sitemap(보류, 최성원), 글 공감·북마크·통계·검색(최성원).

**박세웅 (사용자·댓글)**

| 순서 | 할 일 | 내용 | 기준 절 |
| --- | --- | --- | --- |
| 1 | 관리자 API(명세 (2)-선택1) | 신고 목록·상세·처리(`/api/admin/reports`)는 완료. 더한다: `GET /api/admin/users?q=&page=` → `{ id, loginId, nickname, email, role, createdAt }`(20개씩), `PATCH /api/admin/users/:id { role: "user" \| "admin" }`. 관리자만(아니면 403), 자기 자신 해제와 마지막 관리자 해제는 막는다. 역할을 바꾸면 바로 반영되는지(JWT의 `role`과 `users` 표 중 무엇을 보는지) 확인하고, 다음 로그인까지 옛 권한이 남으면 고친다. 관리자 화면은 최성원 | 8-3 |
| 2 | 댓글 좋아요 | `POST/DELETE /api/comments/:id/like` → `{ liked, likeCount }`, `comment_likes`(`comment_id`, `user_id`, `created_at`). 댓글 목록 응답에 `likeCount`·`liked`. 지운 댓글·읽을 수 없는 글의 댓글은 404 | 8-3 |
| 3 | 댓글 모음 | `GET /api/me/comments?cursor=` → `{ data: [{ id, postId, postTitle, userId, text, at }], nextCursor }`, 20개씩, 내 글에 달린 댓글 최신순, 지운 댓글·지운 글 제외, 비로그인 401 | 8-5 |
| 4 | 댓글 관리·휴지통 | `GET /api/manage/comments?trash=&view=&q=&page=`(내 블로그 글의 댓글만, `view` 전체·댓글·답글, 줄은 작성자·내용·글 제목·날짜), `POST /api/manage/comments/trash { ids }`, `POST /api/manage/comments/restore { ids }`, `DELETE /api/manage/comments { ids }`(영구 삭제). 지금은 `deleted_at`이 휴지통 역할 — 영구 삭제 때 답글이 남은 댓글의 처리를 이슈에 정한다. 방명록은 최성원 | 8-13 |
| 5 | 댓글 설정·스팸 필터·차단 | `PATCH /api/blog/settings { comments: { spamToTrash, commentAudience } }`(`blog-settings-schema.ts`에 `comments` 칸을 박세웅이 더해도 된다. 방명록 칸 `guestbook`·`guestbookWho`·`guestAudience`는 최성원). 제안: `login`(비로그인 댓글) 칸은 뺀다 — 로그인해야 블로그를 볼 수 있어 의미가 없다(화면은 최성원이 정리). `commentAudience`(전체공개·이웃·서로이웃·사용 안 함)는 댓글 쓰기에서 확인해 403(`neighbors`는 조회만). `GET/PUT /api/blog/spam-filters { ip[], site[], body[], name[] }` — 새 댓글이 필터에 걸리고 `spamToTrash`가 켜져 있으면 바로 휴지통. IP 저장 여부·보관 기간은 개인정보라 이슈에 정한다. `GET /api/blog/blocked`(필터에 걸려 휴지통에 간 댓글). **서버 완료(#375), 화면 연결 완료(#398 → #406·#407, 2026-12-11)** | 8-13, 8-15 |
| 6 | 프로필 확장 | `PATCH /api/blog`에 `image`(프로필 사진)·`cover`·`icon`·`favicon`(내가 올린 사진 id인지 확인), `phone`·`address`(개인정보라 동의 여부와 공개 여부를 함께 받음), `sections [{ key, visible, order }]`, `defaultView`(`grid`·`list`·`card`). `GET /api/blogs/:userId`에 `avatar`·`cover`·`intro`·`neighborCount`(`neighbors` 수)·`defaultView`·`sections`·카테고리 표시 설정(`nameLength`·`showCount`). `todayViews`·`totalViews`는 통계(최성원)가 생기기 전까지 뺀다. 커버 스타일·주소 검색·영역 추가·순서 바꾸기는 과제 명세에 없어 뺀다(2026-12-11 팀장 결정). **서버 완료(#390 → #396, #400 → #401), 화면 연결 완료(#410 → #411·#412, 2026-12-11)** | 8-5, 8-6, 8-13, 8-15 |
| 7 | 팀블로그 | `GET /api/blog/members`, `POST /api/blog/members/invite { email }`, `PATCH /api/blog/members/:id { role }`, 멤버 내보내기, `blog_members`. 초대 수락 방법(알림 사용 여부)과 역할 종류(예: 소유자·관리자·필자)는 이슈에 정한다. 멤버가 남의 블로그에 글을 쓰는 부분은 정민성 글 API와 겹치므로 이슈에서 범위를 먼저 나눈다 | 8-13 |

- 댓글·답글 알림은 최성원이 박세웅의 댓글 쓰기 API에 `notifications` 넣기를 더하고 박세웅에게 리뷰를 요청한다.
- 박세웅이 하지 않는 것: Google 로그인(최성원), 방명록 전부(최성원), 관리자 화면(최성원), 글 공감·북마크·통계(최성원).

**최성원**

- 화면 전부(위 두 사람 API의 화면 연결 포함), TipTap 편집기, 마크다운 미리보기, 관리자 화면, 사진 편집 canvas, 맞춤법 버튼 지우기.
- Google 로그인 API(하루길 `vscodereader/harugil`의 Google 로그인 코드 재사용), 장소 검색·네이버·구글 지도 SDK(움직이는 지도, 하루길 코드 재사용), 방명록(표·API·화면), 이웃 그룹 목록·수정·삭제·그룹 이동, 대화 안 읽음 수 화면 연결, 댓글·답글 알림 만들기, 글 공감·공유·북마크·통계·검색·핫토픽·이달의 블로그, 블로그 초기화.
- 뒤로 미룬 것(1절): (3) SEO 및 성능 최적화(슬러그·메타 태그·sitemap·캐싱·응답 시간 비교·Lighthouse·SSR), 운영자 화면 전체 작업.

### 이번 팀의 필수 실행 안내 — 처음 GitHub를 사용하는 팀원도 동일하게 적용

**프론트 담당 @erka246000, @minhyeonhong086-maker(민현홍), @vscodereader는 아래 순서대로 반드시 작업한다.** 백엔드 담당 @PswHp, @minseongdeveloper, @vscodereader도 `front` 대신 `backend`를 기준으로 같은 절차를 따른다. `backend` 브랜치와 백엔드 기능·세부 작업 브랜치는 팀장이 만들어 두었다(2026-11-25, 아래 "blog-cms 백엔드 브랜치"). 백엔드 담당자는 `backend`·기능 브랜치에 직접 올리지 않고, 맡은 세부 작업 브랜치에서 작업한다.

- Git은 내 컴퓨터에서 코드 변경 이력을 관리하는 도구이고, GitHub는 팀이 코드를 공유하고 검토하는 사이트다. 브랜치는 작업 공간을 나누는 것이며, PR(Pull Request)은 내 변경 내용을 다른 브랜치에 합쳐 달라는 검토 요청이다. 커밋은 내 컴퓨터에 변경 이력을 기록하고, push는 그 커밋을 GitHub에 올리는 것이다. **push만 했다고 작업 완료나 병합이 된 것은 아니다.**
- 개발할 저장소는 반드시 `Full-Stack-Team1` 조직 소유인지 확인하고, 그 저장소의 Code 메뉴에 표시된 실제 주소로 clone한다. 조직의 `.github`는 소개·공통규칙 저장소이며 제품 개발 저장소가 아니다. 제품 개발 저장소는 `Full-Stack-Team1/blog-cms`이고, 임의의 이름이나 개인 저장소 주소로 작업하지 않는다. 이미 올바른 저장소를 clone했다면 다시 받을 필요 없다.
- 작업 전 이슈를 만들고 담당자를 본인으로 지정한다. 현재 브랜치와 미저장·미커밋 변경을 확인한 뒤, 최신 파트 브랜치에서 기능 브랜치를 만들고 그 아래 본인 세부 작업 브랜치를 만든다(세부 작업 브랜치는 팀장 승인 없이 만든다). 같은 이름의 기능 브랜치가 이미 있으면 새로 중복 생성하지 말고 해당 브랜치를 기준으로 한다.
- 본인 세부 작업 브랜치에서만 수정한다. 다른 사람이 쓰는 브랜치를 임의로 바꾸거나 `main`·`front`·`backend`에 직접 push하지 않는다. 작업 브랜치의 이름은 아래 예시처럼 작업 내용이 드러나게 정하고, 같은 작업이 겹치면 이슈에서 먼저 담당 범위를 나눈다.
- `localhost`는 **본인 컴퓨터에서 실행하는 개발 화면**이다. 코드를 고친 다음 개발 서버를 켜서 실제 화면·버튼·입력·이동·저장·오류 상황과 휴대폰 폭을 직접 확인한다. 검사·테스트도 실행한다. 문제를 수정하고 다시 확인한 뒤 변경한 파일만 확인하여 커밋하고 본인 작업 브랜치를 push한다. 비밀 키나 `.env`는 올리지 않는다.
- GitHub의 팀 저장소에서 **Pull requests → New pull request**를 연다. `base`는 합칠 대상인 기능 브랜치, `compare`는 본인 세부 작업 브랜치로 선택한다. 변경 파일이 본인 작업 범위인지 확인하고 제목·내용·이슈 번호·검증 결과·화면 증거를 적어 **Create pull request**를 누른다.
- PR 오른쪽 **Reviewers**에서 아래 표의 본인 제외 필수 검토자에게 리뷰를 요청한다. `blog-cms`는 여러 명을 지정할 수 있으므로(2026-11-24 PR #2에 4명 지정 확인) 본인 제외 필수 검토자 전원을 지정한다. 화면에서 `Request up to 1 reviewer`처럼 1명만 지정되는 경우에는 지정 가능한 1명을 지정하고 나머지 필수 검토자는 PR 본문 또는 댓글에서 GitHub 아이디로 멘션한다. 디스코드 팀 채널에도 PR 링크·변경 요약·필수 검토자를 멘션해 알린다. 본인은 자체 검토 결과를 PR 본문에 적는다. 지정 제한이 있어도 필수 검토자 전원의 직접 검토·승인은 필요하다.

| PR 작성자 | 프론트 작업 시 필수 검토자 | 백엔드 작업 시 필수 검토자 |
| --- | --- | --- |
| @erka246000 | @minhyeonhong086-maker, @vscodereader | 백엔드 변경도 있으면 백엔드 전원 추가 |
| @minhyeonhong086-maker | @erka246000, @vscodereader | 백엔드 변경도 있으면 백엔드 전원 추가 |
| @vscodereader | @erka246000, @minhyeonhong086-maker | @PswHp, @minseongdeveloper |
| @PswHp | 프론트 변경도 있으면 프론트 전원 추가 | @minseongdeveloper, @vscodereader |
| @minseongdeveloper | 프론트 변경도 있으면 프론트 전원 추가 | @PswHp, @vscodereader |

양쪽 변경이면 두 파트의 대상자를 합치되 본인은 제외하고 중복 요청하지 않는다.

### 디스코드 확인과 직접 리뷰 — 풀스택 팀원 전원 필수

- **프론트·백엔드·겸임을 포함한 풀스택 팀원 전원은 디스코드 팀 채널의 공지·PR 리뷰 요청·재리뷰 요청을 매번 반드시 확인한다.** GitHub Reviewers에 지정되지 않았거나 알림이 없다는 이유로 본인에게 요청된 검토를 생략하지 않는다.
- 작성자는 PR 생성 및 수정 후 재리뷰 요청 때마다 디스코드에 PR 링크·변경 요약·검증 결과 위치·필수 검토자를 명시한다. PR 본문 또는 댓글에도 검토 대상자를 남긴다. 지정 제한이 있으면 그 사실과 지정한 사람을 알린다.
- **Reviewers에 지정되지 않은 필수 검토자도 본인 계정으로 PR에 들어가 직접 리뷰한다.** PR → **Files changed**에서 모든 변경 파일을 읽고 PR의 확인 방법으로 관련 동작·검증 결과를 확인한다. 줄별 의견은 해당 줄의 `+`로 남긴다.
- **Submit review** 또는 **Review changes**를 열어 의견만 전달하면 **Comment**, 수정이 필요하면 **Request changes**, 검토를 마쳐 병합에 동의하면 **Approve**를 선택한 뒤 **Submit review**로 제출한다. 화면 명칭은 GitHub UI에 따라 다를 수 있다.
- **댓글의 “확인했습니다”·“LGTM” 또는 디스코드 동의만으로는 승인으로 세지 않는다.** 각 검토자가 GitHub에서 직접 Approve를 제출하고 승인 기록이 남았는지 확인한다. 작성자나 팀장은 다른 사람의 승인을 대신 제출하지 않는다.
- 접근 권한·리뷰 버튼 문제나 검토할 수 없는 사정은 PR 댓글과 디스코드에 알린다. 확인 없이 승인하지 않는다. 작성자는 수정·재검증·push 후 PR 기록을 갱신하고 재리뷰를 요청하며 검토자는 새 변경을 다시 확인한다.
- 여러 리뷰어 요청 기능의 제한과 전원 검토·승인 조건은 별개다. 공식 안내: https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/requesting-a-pull-request-review

- 작성자는 리뷰 내용을 읽고 같은 작업 브랜치에서 수정·재검증·커밋·push한다. 기존 PR에 수정 내용이 반영되므로 같은 작업의 PR을 중복 생성하지 않는다. 답변과 변경 내용을 남기고 다시 검토를 요청한다. 지적 사항을 해결하지 않고 대화만 닫거나 병합하지 않는다.
- 본인을 제외한 필수 리뷰어 전원 승인, 미해결 의견 없음, 필수 검사 통과, 충돌 없음이 확인되어야 병합한다. 충돌이나 실패 원인을 모르면 임의로 덮어쓰지 말고 팀장에게 알린다.
- 병합 완료 표시를 확인한 뒤 **Delete branch**로 사용이 끝난 원격 세부 작업 브랜치를 삭제한다. 로컬에서도 부모 브랜치로 전환하고 최신 병합 내용을 받은 다음 안전 삭제(`git branch -d 작업브랜치`)한다. 삭제가 거절되면 강제 삭제하지 말고 병합 상태를 확인한다. 다른 사람이 쓰거나 하위 PR의 기준이 된 브랜치는 정리될 때까지 삭제하지 않는다.
- 기능 브랜치 → `front`/`backend`, 파트 브랜치 → `main`도 PR과 같은 리뷰 절차를 거친다. `main` 병합은 팀장 @vscodereader의 승인을 받는다(배포는 승인 없이 가능, 6절). `main`, `front`, `backend`는 유지한다.

### DB 구조 변경(D1 마이그레이션)

- 표·열·인덱스를 바꾸는 SQL은 D1 마이그레이션 파일로만 관리한다. `backend` 폴더에서 `pnpm exec wrangler d1 migrations create blog-cms-db <설명> --config ../wrangler.jsonc`로 번호 붙은 SQL 파일을 만든다. 파일은 `/backend/migrations/`에 둔다(`/wrangler.jsonc`의 `migrations_dir`).
- 이미 병합된 마이그레이션 파일은 고치지 않고, 바꿀 내용은 새 번호 파일로 추가한다.
- 여러 명이 동시에 같은 번호를 만들지 않도록 번호를 담당자별로 나눈다(2026-11-25 팀장 결정): `0001` 공통 기반(사용 중), 정민성 `0002`~`0009`, 박세웅 `0010`~`0019`, 최성원 `0020`~. 명령이 다음 번호를 자동으로 붙이면 파일 이름의 번호를 자기 번호대로 바꾼다. 번호대가 다른 표끼리는 외래 키로 서로 참조하지 않는다(적용 순서와 무관하게 만들어지도록).
- 2026-12-09 기준 정민성 번호는 `0008`·`0009` 두 개만 남았다. 정민성의 표 변경은 이 두 파일에 묶는다: `0008`(보호 글 PR) = `posts`에 `password_hash`·`kind` 열 추가 + `media.unused_since`(#201), `0009`(발행 기본값 PR) = `user_publish_defaults` + `post_revisions`. 뒤 PR(공지·페이지, #201, 수정 이력)은 이미 만든 열을 쓰기만 한다. 번호가 더 필요하면 쓰기 전에 팀장에게 새 번호대를 받는다. 박세웅은 `0015`~`0019`를 쓴다.
- **표를 다시 만들지 않는다(2026-12-09).** SQLite는 CHECK·열 종류를 바꾸려면 표를 새로 만들어야 하는데, 다른 표가 `ON DELETE CASCADE`로 물고 있으면 옛 표를 지울 때 그 표의 행이 모두 지워진다(예: `posts`를 다시 만들면 `post_tags`가 비워짐). 또 번호대가 섞여 있어 운영 DB와 빈 DB에서 마이그레이션 순서가 다르다(운영은 0024 뒤에 0008, 빈 DB는 0008 뒤에 0024). 열은 `ALTER TABLE … ADD COLUMN`으로 더하고, 꼭 다시 만들어야 하면 이슈에 이유를 적고 팀장과 먼저 정한다.
- 로컬 적용은 `backend` 폴더에서 `pnpm db:migrate:local`로 한다. 운영 적용(`--remote`)은 팀장 승인 후 팀장이 한다.
- DB 구조를 바꾸는 작업은 이슈에 바뀌는 표·열과 이유를 적고, PR 본문 "배포 전" 절에 운영에 적용할 마이그레이션 파일 이름을 적는다.
- 검증은 타입 검사 → 테스트 → 로컬 D1에 마이그레이션 적용 후 API 통합 검사 → 빌드 순서로 하고, 실제 실행한 명령과 결과 숫자를 적는다.

### 브랜치 구조와 생성

```text
main
├── front                         # main에서 분기한 프론트 통합 브랜치
│   └── feat/front-main-page       # front에서 분기한 메인 페이지 기능 브랜치
│       ├── feat/front-main-page-components  # 기능 브랜치에서 분기한 공통 컴포넌트 작업
│       └── feat/front-main-page-css         # 기능 브랜치에서 분기한 스타일 작업
└── backend                       # main에서 분기한 백엔드 통합 브랜치
    └── feat/backend-auth         # backend에서 분기한 인증 기능 브랜치
        └── feat/backend-auth-login         # 기능 브랜치에서 분기한 로그인 세부 작업
```

#### blog-cms 백엔드 브랜치 (2026-11-25 팀장 생성)

> **세부 작업 브랜치는 팀장 승인 없이 각자 만들 수 있다**(2026-11-25 팀장 결정). 아래 목록은 팀장이 처음에 만들어 둔 것이고, 목록에 없거나 새로 필요한 세부 작업 브랜치는 담당자가 이름 규칙에 맞춰 직접 만든다. 이슈 1개 = 세부 작업 브랜치 1개 = PR 1개는 지킨다.

모두 최신 `main`과 같은 시점에서 만들었다. 담당은 4절 "백엔드 담당 영역과 구현 목록"을 따른다. 세부 작업 브랜치에서 작업을 시작하기 전에 이슈를 만들고(이슈 1개 = 세부 작업 브랜치 1개 = PR 1개), 시작 직전에 `backend`와 부모 기능 브랜치의 최신 내용을 받아 온다(`git fetch origin` 후 `git merge origin/backend`, `git merge origin/<부모 기능 브랜치>`. 포크는 `origin` 대신 `upstream`). 목록에 없는 작업이 필요하면 같은 이름 규칙으로 세부 작업 브랜치를 승인 없이 직접 추가한다.

```text
main
└── backend                                  # 백엔드 통합(직접 push 금지)
    ├── feat/backend-common                  # 공통 기반 — 최성원 · 가장 먼저
    │   ├── feat/backend-common-setup        # /wrangler.jsonc, Express on Workers 뼈대, D1·R2 연결
    │   ├── feat/backend-common-response     # 응답·오류 형식, zod 검증, 같은 출처·요청 수 제한
    │   ├── feat/backend-common-idempotency  # Idempotency-Key, revision(If-Match), 키 정리 작업
    │   └── feat/backend-common-api-types    # /api 폴더와 common.ts
    ├── feat/backend-auth                    # 박세웅
    │   ├── feat/backend-auth-google-login   # Google OAuth 시작·콜백, 사용자 생성, JWT 발급 — 2026-12-09부터 최성원
    │   ├── feat/backend-auth-me             # GET·PATCH /api/me, 로그아웃
    │   └── feat/backend-auth-permission     # 로그인 확인 401·주인 확인 403·남의 비공개 404
    ├── feat/backend-comment                 # 박세웅
    │   ├── feat/backend-comment-crud        # 댓글 작성·수정·삭제·좋아요
    │   ├── feat/backend-comment-manage      # 댓글·방명록 관리, 휴지통, 댓글 설정, 스팸 필터 — 방명록은 2026-12-09부터 최성원
    │   └── feat/backend-comment-report      # 신고 접수와 처리
    ├── feat/backend-profile                 # 박세웅
    │   ├── feat/backend-profile-blog-info   # 프로필·홈편집·블로그 정보
    │   └── feat/backend-profile-members     # 팀블로그 멤버·권한, 차단
    ├── feat/backend-post                    # 정민성
    │   ├── feat/backend-post-draft          # 자동저장·임시저장
    │   ├── feat/backend-post-publish        # 발행·수정·글 읽기·공개 범위, 본문 저장·XSS
    │   ├── feat/backend-post-manage         # 글 관리·일괄 변경, 페이지·공지·서식(글 종류)
    │   └── feat/backend-post-tag            # 태그 저장, 태그 목록·태그별 글
    ├── feat/backend-category                # 정민성
    │   └── feat/backend-category-tree       # 카테고리 트리·순서·표시 설정
    ├── feat/backend-media                   # 정민성
    │   ├── feat/backend-media-upload        # 사진·파일 R2 업로드·다운로드
    │   ├── feat/backend-media-edit          # 사진 편집 사본
    │   └── feat/backend-media-cleanup       # 버려진 사진 정리(Cron Triggers)
    ├── feat/backend-editor                  # 정민성
    │   ├── feat/backend-editor-link-preview # 링크 카드 미리보기
    │   ├── feat/backend-editor-place        # 장소 검색·지도 — 네이버·구글, 움직이는 지도 — 2026-12-09부터 최성원
    │   └── feat/backend-editor-spellcheck   # 맞춤법 — 2026-12-09 기능을 빼서 쓰지 않음
    ├── feat/backend-seo                     # 최성원
    │   ├── feat/backend-seo-url             # 글 주소 규칙, 블로그 주소 설정
    │   ├── feat/backend-seo-meta            # 글 페이지 메타 태그(og) 넣기
    │   └── feat/backend-seo-sitemap-rss     # sitemap.xml·robots.txt·RSS
    ├── feat/backend-perf                    # 최성원
    │   ├── feat/backend-perf-index          # 스키마 검토, 목록·검색 인덱스
    │   └── feat/backend-perf-cache          # API·R2·화면 캐싱
    ├── feat/backend-feed                    # 최성원
    │   ├── feat/backend-feed-home           # 홈 피드, 블로그 홈 목록, 이달의 블로그
    │   └── feat/backend-feed-hide           # 피드 숨기기
    ├── feat/backend-search                  # 최성원
    │   └── feat/backend-search-posts        # 글 검색
    ├── feat/backend-reaction                # 최성원
    │   ├── feat/backend-reaction-like-share # 공감·공유
    │   └── feat/backend-reaction-bookmark   # 북마크
    ├── feat/backend-neighbor                # 최성원
    │   └── feat/backend-neighbor-follow     # 이웃 추가·삭제, 그룹, 서로이웃 신청
    ├── feat/backend-notification            # 최성원
    │   ├── feat/backend-notification-list   # 알림 목록·읽음·삭제, 내 소식
    │   └── feat/backend-notification-create # 댓글·공감·이웃 신청 때 알림 만들기
    ├── feat/backend-stats                   # 최성원
    │   ├── feat/backend-stats-collect       # 조회 기록
    │   └── feat/backend-stats-report        # 방문 통계·유입 경로·요약
    └── feat/backend-blog-setting            # 최성원
        ├── feat/backend-blog-setting-decorate # 사이드바·메뉴·링크·플러그인·모바일·서체·공유 설정
        └── feat/backend-blog-setting-reset  # 블로그 초기화
```

- 2026-12-09 정한 것: 맞춤법은 뺀다(`feat/backend-editor-spellcheck` 쓰지 않음), 글 속 장소 지도는 움직이는 지도(`feat/backend-editor-place`, 최성원), 보호 글은 글마다 비밀번호를 정하는 방식(티스토리식, 정민성).
- 아직 정하지 않은 것이 있는 브랜치: Google OAuth 운영 테스트 방법(`feat/backend-auth-google-login`, 로컬은 위 OAuth 클라이언트로 정해짐), 백엔드 폴더를 담당자별로 나눌지(보류), 운영 주소(도메인, `feat/backend-seo-*`).
- 과제 명세로 새로 필요한 세부 작업(예: 이메일·비밀번호 회원가입·로그인, 대댓글, 관리자 역할, 슬러그, 응답 시간 측정)은 위 기능 브랜치 아래에 이름 규칙대로 세부 작업 브랜치를 만들어 진행한다.
- 공통 뼈대(`feat/backend-common-setup`)는 2026-11-25 `backend`에 병합됐다(이슈 #20, PR #21·#22). 각 세부 작업은 `backend`를 받아 이 뼈대 위에서 시작한다.

- `front`와 `backend`는 최신 `main`에서 각각 만든 장기 유지 브랜치다. 해당 파트의 기능 브랜치는 최신 파트 브랜치에서, 세부 작업 브랜치는 최신 기능 브랜치에서 만든다.
- 세부 작업 브랜치는 팀장 승인 없이 각자 만들 수 있다. 이름 규칙과 이슈 1개 = 세부 작업 브랜치 1개 = PR 1개는 지킨다.
- 작업 전에 범위·범위 밖·확인 방법을 적은 이슈를 만든다. 이슈 하나당 작업 브랜치 하나와 PR 하나를 사용한다. 아래 작업 전 이슈 필수 규칙을 따른다.
- `main`, `front`, `backend`, 기능 통합 브랜치에 코드를 직접 올리지 않는다. 세부 작업 브랜치에서 구현하고 PR로 합친다.
- 이름은 `<종류>/<파트>-<기능>-<세부>`처럼 영문 소문자와 하이픈으로 쓴다. 기능 브랜치에는 세부 부분을 생략한다. 종류는 실제 변경 목적에 맞춘다.
- 공유된 이력에 rebase·강제 push를 하지 않는다. 다른 사람 작업을 덮어쓰지 않는다.

### 종류 이름의 뜻

| 종류 | 의미 | 예시 |
| --- | --- | --- |
| `feat` | 이전에 없던 기능 추가 | 메인 페이지, 로그인, 공통 버튼 추가 |
| `fix` | 잘못 동작하는 기존 기능 수정 | 로그인 실패, 버튼 잘림, API 오류 수정 |
| `refactor` | 사용자에게 보이는 동작을 유지하며 내부 구조 개선 | 중복 코드 공통화, 함수·파일 분리 |
| `docs` | 문서만 변경 | 개발규칙, 설치 안내, API 설명 수정 |
| `chore` | 기능 개발 외 설정·도구·유지보수 | 린트·빌드 설정, 의존성 관리 |

새 화면의 CSS 구현은 `feat`, 기존 화면의 깨진 CSS 수정은 `fix`다. CSS 파일이라는 이유만으로 종류를 정하지 않는다.

### 메인 페이지 작업 예시와 완료 절차

1. 최신 `front`에서 `feat/front-main-page`를 만든다.
2. 그 기능 브랜치에서 `feat/front-main-page-components`를 만들어 공통 컴포넌트를 구현한다. 스타일 등 별도 작업도 같은 방식으로 작은 브랜치를 만든다.
3. 작은 브랜치에서 구현·검사를 마치고 `localhost`에서 화면과 동작을 직접 확인한다. 정상 동작뿐 아니라 오류·경계 상황, 관련 화면과 반응형도 확인하고 발견한 문제를 모두 수정한다. 백엔드는 로컬 API와 관련 통합 동작을 확인한다.
4. 완료한 작은 브랜치에서 기능 브랜치를 대상으로 PR을 만든다. 변경 내용, 확인 방법, 실행한 검사와 결과, 화면 변경 증거를 적고 아래 규칙대로 필수 검토자 전원에게 리뷰를 요청한다(1명 지정 제한 시 PR 멘션·디스코드 요청 절차 적용).
5. 리뷰어 전원이 변경 내용을 확인한다. 코멘트나 변경 요청이 있으면 작성자가 수정·답변하고 다시 검증한다. 필요한 최종 승인을 모두 받은 뒤 기능 브랜치에 병합한다.
6. 병합이 확인된 작은 브랜치는 로컬과 원격에서 삭제한다. 미병합 작업이 없고 다른 사람이 사용 중이지 않은지 먼저 확인한다. 강제 삭제하지 않는다.
7. 기능의 모든 세부 작업이 모이면 기능 브랜치 전체를 `localhost`에서 다시 확인한다. 기능 브랜치 → `front` PR도 같은 리뷰 절차를 거친다. 병합 후 기능 브랜치를 삭제한다.
8. 백엔드도 기능 브랜치 → `backend` 순서로 동일하게 진행한다. 파트 브랜치 → `main`은 양쪽 통합 확인과 리뷰를 마친 뒤 팀장이 승인하여 병합한다. `main`, `front`, `backend`는 삭제하지 않는다.

### 프론트 화면 동작 기록(`button_action.md`)

- **프론트 담당자는 버튼·입력·메뉴·화면을 새로 만들거나 동작을 바꾸면 같은 PR에서 `blog-cms`의 `/front/button_action.md`를 함께 고친다.** 백엔드는 이 문서를 보고 API를 만들기 때문에, 적지 않은 버튼은 서버와 연결되지 않는다.
- 해당 화면의 절(없으면 새 절)에 버튼·입력마다 다음을 적는다.
  - 화면 주소와 위치, 누르면 **지금** 어떻게 되는지(서버 연결 전 안내 문구 포함)
  - 서버와 연결하면 할 일: 필요한 API(메서드·주소·요청 값·응답 모양), 저장할 D1 표·열, R2 파일 여부
  - 권한(비로그인·본인·남)과 실패 때 화면에 보일 문구
  - 담당 백엔드 영역(4절 "백엔드 담당 영역과 구현 목록" 표의 담당자 또는 "미정")
- 기존 버튼을 지우거나 이름·주소를 바꾸면 해당 줄도 지우거나 고친다. 화면과 문서가 다르면 리뷰어는 수정을 요청한다.
- 서버 연결 전 버튼은 누르면 "아직 연결되지 않았어요 (button_action.md 절번호)" 형식으로 안내하고, 데이터를 만들어 낸 것처럼 보이게 하지 않는다(6절).
- PR 본문 "변경" 절에 `/front/button_action.md` 수정 줄을 포함한다. 리뷰어는 바뀐 화면과 이 문서가 맞는지 확인한다.

### 폴더·파일 생성과 변경 기록

- 작업 전에 저장소의 기존 폴더 구조, 파일 이름, 공통 컴포넌트, 유사 페이지를 확인한다. 기존 구조와 부품을 활용하고, 요청한 작업에 필요한 폴더와 파일만 생성한다. 임의의 새 구조나 중복 페이지·컴포넌트, 빈 폴더, 사용하지 않는 파일을 만들지 않는다.
- 새 경로가 필요하면 기존 구조 안에서 자연스러운 위치에 만들고, 왜 필요한지 변경 내역에 적는다. 아래 경로는 형식을 설명하는 예시이며 실제 프로젝트 구조로 확정한 것이 아니다.
- 경로는 저장소 루트 기준 `/front/...`처럼 적는다. 개인 PC의 `C:\...` 절대 경로나 실제로 존재하지 않는 경로를 쓰지 않는다. 파일 작업은 확장자를 포함한 파일 경로까지 적는다. 폴더 경로만 적어 파일별 작업을 뭉뚱그리지 않는다.

### 커밋 메시지

- 제목: `<종류>(<범위>): <대표 실제 경로> <무엇을 했는지 한국어로>`. 마침표 없이 한 줄로 쓴다. 파일 하나면 파일 경로, 여러 파일이면 대표 폴더 경로와 전체 작업 요약을 적는다.
- 범위는 `web`·`ui`·`core`·`db`·`api`·`docs` 중 바뀐 곳이다. 여러 범위라면 생략할 수 있지만 **경로는 생략하지 않는다.**
- 본문에는 **추가·수정·삭제·이동한 모든 파일을 한 파일당 한 줄씩** 적고, 각 줄에 작업 종류·전체 상대 경로·구체적인 변경 내용을 적는다. 이동은 이전 경로 → 새 경로를 둘 다 적는다. 관련된 새 폴더도 별도 줄로 경로·용도를 적는다. Git은 빈 폴더를 추적하지 않으므로 필요한 파일이 들어 있는 폴더만 만든다.
- 새 파일/페이지가 8개면 8개 경로를 **8줄로 각각** 적는다. 새 폴더도 있다면 폴더 설명 줄을 추가한다. `외 7개`, `관련 파일 수정`, `컴포넌트 등 추가`처럼 생략하지 않는다. 8줄을 채우려고 파일별로 커밋을 8개로 나눌 필요는 없다.
- 예시(파일 8개를 만드는 경우, 아래 폴더는 이미 존재한다고 가정):

```text
feat(web): /front/pages/userpages/mainpage 메인 페이지와 공통 컴포넌트 추가

- [추가] /front/pages/userpages/mainpage/main-page.tsx: 메인 페이지 조합과 데이터 표시 구현
- [추가] /front/pages/userpages/mainpage/main-page.css: 메인 페이지 반응형 스타일 구현
- [추가] /front/components/common/button.tsx: 공통 버튼 컴포넌트 구현
- [추가] /front/components/common/button.css: 공통 버튼 상태별 스타일 구현
- [추가] /front/components/common/header.tsx: 공통 헤더와 메뉴 구현
- [추가] /front/components/common/header.css: 공통 헤더 반응형 스타일 구현
- [추가] /front/components/common/footer.tsx: 공통 하단 영역 구현
- [추가] /front/components/common/footer.css: 공통 하단 영역 스타일 구현

검증: 실제 실행한 검사·테스트·빌드 결과와 localhost 확인 내용을 기재
남은 일: 실제 남은 항목 또는 없음
```

- 새 폴더를 함께 만들었다면 예를 들어 `- [폴더 추가] /front/pages/userpages/mainpage/: 메인 페이지 파일 배치에 필요`를 추가한다. 수정·삭제한 파일도 위 형식으로 전부 기록한다. 검증 결과와 남은 일을 파일별 목록과 구분하여 적는다.
- 설계서 변경과 코드 변경은 **커밋을 나눈다**(설계/문서 커밋 → 구현 커밋 순서).
- 세부 작업 브랜치를 기능 브랜치에 합칠 때 merge 커밋 제목은 `merge: <대표 실제 경로> <요약>`으로 쓴다.
- `.env*` 값, 비밀번호·토큰·API 키, 개인 파일은 절대 커밋하지 않는다.

### 작업 전 이슈 필수 · 이슈 1개당 PR 1개

- **모든 작업은 구현 시작 전에 이슈를 먼저 작성하고, 그 이슈 1개에 대응하는 PR 1개를 올린다. 이슈 없이 PR부터 만들지 않는다.** PR을 올리기 전 이슈가 실제로 존재하고 번호가 맞는지 확인한다. PR 번호를 이슈 번호로 쓰거나 PR 자신을 연결하지 않는다. 공동개발규칙의 팀장 단독 승인 예외도 PR로 진행한다면 이슈 연결은 필요하며, 팀장이 규칙만 직접 커밋하는 기존 예외는 유지한다.
- 이슈에는 **구체적인 문제 또는 목표, 작업 범위, 범위 밖, 담당자, 완료 기준과 확인 방법**을 적는다. 버그는 재현 순서·현재 동작·기대 동작을 포함한다. 제목만 있는 빈 이슈나 “작업함”, “수정”, “PR용” 같은 형식적인 이슈는 허용하지 않는다.
- 새 이슈를 만들기 전에 열린 이슈와 관련 PR을 검색한다. 같은 목표·완료 기준의 작업, 리뷰 수정, 재검증, 오탈자 보완은 기존 이슈와 기존 PR에서 계속 진행한다. **파일·버튼·커밋마다 이슈를 쪼개거나, 이슈 개수를 채우기 위해 중복·불필요한 이슈를 만들지 않는다.** 서로 관련 없는 목표를 억지로 한 이슈에 묶지도 않는다. 함께 검토·완료할 수 있는 의미 있는 작업 단위로 정한다.
- **한 PR에는 주 작업 이슈 1개를 연결하고, 같은 이슈로 여러 PR을 새로 만들지 않는다.** 문서 커밋과 구현 커밋은 나누되 같은 작업의 PR 안에 포함할 수 있다. 리뷰 지적은 같은 브랜치에서 수정·push하여 기존 PR을 갱신한다.
- 기능 → 파트 → main의 기존 단계별 PR은 유지한다. 각 통합 단계는 포함할 하위 PR, 통합 목적·범위, 통합 검증·완료 기준이 있는 별도 통합 이슈 1개와 PR 1개로 관리한다. 하위 구현 이슈를 여러 단계에서 재사용하지 않고, 통합 이슈에 관련 하위 이슈·PR을 참조한다. 단순 승인·병합 버튼 클릭만을 위한 무내용 이슈는 만들지 않는다. 단, 통합 단계에 올라가는 하위 작업이 하나뿐인 작은 수정(예: 문서·오탈자·한 가지 버그 수정)은 별도 통합 이슈를 만들지 않고 그 하위 이슈를 각 단계 PR에서 `Refs #번호`로 연결하며, `main`으로 가는 마지막 PR에서 `Closes #번호`로 닫는다.
- PR 본문은 **연결 이슈·요약·변경 파일별 내역·실제 검증 결과·자체 리뷰·남은 제한**을 작성한 뒤 제출한다. 빈 본문으로 먼저 올리고 나중에 설명하지 않는다. 완료 PR은 `Closes #실제이슈번호`로 연결한다. 기본 브랜치가 아닌 기능·파트로 병합할 때 자동 종료되지 않을 수 있으므로 이슈 완료 여부도 확인한다. 관련 다른 이슈·PR은 참고 링크로 구분한다.

#### PR 병합 후 연결 이슈 종료 확인

- **PR 작성자는 본문에 `Closes #실제이슈번호`를 적어 연결 이슈의 자동 종료를 준비한다.** 다른 저장소의 이슈는 `Closes 소유자/저장소#번호`로 정확히 적는다. 참고용 `Refs #번호`나 단순 링크만으로 자동 종료된다고 가정하지 않는다.
- GitHub의 종료 키워드는 일반적으로 PR이 저장소의 기본 브랜치(현재 `main`)에 병합될 때 연결 이슈를 자동 종료한다. **기능 브랜치·`front`·`backend`로 병합한 PR은 키워드가 있어도 자동 종료되지 않을 수 있다.** 규칙 문서 작성만으로 모든 브랜치의 자동 종료 기능이 생기는 것은 아니다.
- **PR을 병합한 사람과 PR 작성자는 병합 직후 PR이 `Merged`인지, 연결한 이슈가 `Closed`인지 반드시 직접 확인한다.** 자동 종료되었더라도 이슈 번호와 완료 범위가 맞는지 확인한다. 단순히 PR을 `Closed` 처리한 것은 병합이 아니므로 완료로 간주하지 않는다.
- **연결 이슈가 자동으로 닫히지 않았으면 이슈의 완료 기준과 검증 충족 여부를 확인한 뒤 PR 작성자가 직접 `Close issue`로 완료 종료한다.** 이슈 댓글에는 병합된 PR 링크, 병합 대상 브랜치, 완료·검증 요약을 남긴다. 작성자에게 권한이 없거나 처리할 수 없으면 병합 담당자 또는 팀장이 확인 후 닫는다.
- 기능 브랜치에 해당 세부 작업이 병합되어 그 이슈의 완료 기준이 충족됐으면 세부 이슈는 닫을 수 있다. 이때 `main` 반영·배포까지 끝났다고 적지 않는다. 이후 기능→파트→main의 통합 상태는 각 단계의 통합 이슈에서 추적한다.
- 미완료 요구사항·실패한 검증·미해결 수정 요청이 남아 있으면 PR이 병합됐더라도 이슈를 기계적으로 닫지 않는다. 남은 항목과 담당자·다음 조치를 기록한다. 자동으로 잘못 닫힌 경우 다시 열어 상태를 바로잡고 팀에 알린다. 이슈를 닫기 위해 불필요한 후속 이슈를 만들거나 남은 일을 숨기지 않는다.

- 범위가 바뀌면 기존 이슈와 PR을 먼저 갱신한다. 하나의 PR로 완료할 수 없을 만큼 독립된 작업으로 바뀌면 팀장과 작업 단위를 정리한 후 이슈를 재구성한다. 이미 병합한 작업 이후 새로 발생한 별도 문제는 새 이슈로 기록한다. 이 규칙을 피하기 위한 쓸데없는 이슈 생성은 금지한다.

### PR

#### 화면 검증 기록과 대표 증거

- 모든 테스트 화면의 캡처를 요구하지 않는다. 전체 확인 범위와 결과는 검증 기록으로 남기고, 변경을 판단하는 데 필요한 대표 화면만 첨부한다. 이동·스크롤 등 정지 화면으로 확인하기 어려운 동작은 짧은 영상이나 자동화 검증 결과로 대신할 수 있다. 비슷한 화면의 중복 증거는 생략한다.
- 검증 기록에는 확인한 화면·주소 또는 공통 화면군, PC·모바일 폭, 해당 시 테마, 확인한 동작과 결과·미확인 제한을 적는다. 대표 증거만 제출하는 것은 필요한 검증 범위를 생략해도 된다는 뜻이 아니다.


#### PR 순서·제목·본문 양식

- 세부 작업 → 기능 → 해당 파트(`front` 또는 `backend`) → `main` 순서로 PR을 올린다. 각 PR의 대상 브랜치를 반드시 확인한다.
- **PR 목록에 보이는 제목도 커밋 제목과 동일하게 실제 경로를 포함한다.** 예: `feat(web): /front/pages/userpages/mainpage 메인 페이지 공통 컴포넌트 추가`.
- PR 제목은 한 줄이므로 모든 파일 목록은 본문의 **변경** 절에 적는다. PR 전체의 실제 diff를 기준으로 추가·수정·삭제·이동한 모든 파일을 한 줄씩, 새 폴더도 별도 줄로 적는다. 여러 커밋에서 같은 파일을 수정했으면 해당 파일 한 줄에 최종 변경을 설명한다. 8개 파일이면 8줄이며 파일을 생략하지 않는다.
- **요약·변경·검증·리뷰는 필수**다. 배포 전·범위 밖은 해당할 때 추가한다. 이슈를 마무리하는 PR에는 `Closes #이슈번호`를 적는다.

```markdown
Closes #이슈번호

## 요약
전체 작업의 목적과 결과

## 변경
- [폴더 추가] /실제/새폴더/: 폴더가 필요한 이유 (새 폴더가 있는 경우)
- [추가] /실제/경로/파일명.확장자: 구현한 내용
- [수정] /실제/경로/파일명.확장자: 수정한 내용과 이유
- [삭제] /실제/경로/파일명.확장자: 삭제한 이유
- [이동] /이전/파일명.확장자 → /새/파일명.확장자: 이동한 이유

## 검증
실행한 명령과 실제 결과, localhost에서 확인한 기능·화면 폭과 증거

## 배포 전
해당할 때만 작성

## 범위 밖
해당할 때만 작성

## 리뷰
작성자 자체 점검 결과와 리뷰어가 집중해서 확인할 사항
```

- 2절 "규칙 예외"를 쓴 PR은 `## 리뷰`에 `규칙 예외: <파일 경로> — <주석 문장>`을 적는다. 과제 명세 항목과 관련된 PR은 `## 요약`에 명세 번호를 적는다.
- 위 양식의 예시 줄은 실제 변경한 항목으로 교체한다. 작성하지 않은 작업을 예시 그대로 남기지 않는다. PR 작성자는 **Files changed**와 변경 목록을 대조하고, 리뷰어도 경로·파일 누락 여부를 확인한다.

### 리뷰어와 병합 조건

- 프론트 코드가 포함된 PR은 프론트 인원 전원, 백엔드 코드가 포함된 PR은 백엔드 인원 전원을 검토 대상으로 한다. 두 파트를 함께 변경하면 두 파트 인원의 합집합을 대상으로 한다. 공통규칙 등 양쪽에 영향을 주는 문서도 양쪽이 검토한다.
- **작성자도 자체 검토에 반드시 참여한다.** 단, GitHub는 작성자 본인을 자기 PR의 리뷰어로 지정하거나 자기 PR을 승인하는 것을 허용하지 않는다. 작성자는 PR 본문에 자체 점검 결과를 남기고, 본인을 제외한 대상 인원 전원에게 리뷰를 요청한다. Reviewers 1명 제한 시 위의 PR 멘션·디스코드 요청 예외를 적용한다. `vscodereader`가 두 파트에 속해도 중복 지정하지 않는다.
- **커밋·push 전 작성자 자체 점검:** 본인이 작성했거나 AI가 작성한 코드 모두 변경 내용·관련 기능을 직접 확인하고, 필요한 검사·테스트·빌드·localhost 검증에서 발견된 오류를 수정한 뒤 재검증한다. **해당 작업과 관련 검증 범위에서 오류가 없음을 확인한 후에만 커밋하고 push한다.** 검사 실패·확인된 미해결 오류·필수 검증 미실행 상태에서는 완료로 간주하거나 커밋·push하지 말고 원인과 상태를 팀장에게 보고한다.
- 예: `PswHp`의 백엔드 PR 필수 검토자는 `minseongdeveloper`, `vscodereader`다. `vscodereader`의 프론트 PR 필수 검토자는 `erka246000`, `minhyeonhong086-maker`다. 지정 제한이 있어도 전원 직접 검토·승인이 필요하다.
- 각 리뷰어는 변경 파일과 동작·검증 결과를 모두 확인한 뒤 코멘트, 변경 요청(Request changes), 승인(Approve) 중 적절한 리뷰를 남긴다. 확인 없이 형식적으로 승인하지 않는다.
- **코멘트만 남겼다고 병합 가능해지는 것은 아니다. 작성자를 제외한 해당 파트 리뷰어 전원의 최종 승인이 있어야 한다.** 지적 사항을 해결하고 대화를 정리한 뒤 승인받는다. 변경 요청이 남아 있거나 한 명이라도 검토·승인이 누락되면 병합하지 않는다.
- 리뷰 후 코드가 바뀌면 바뀐 내용을 다시 검토받는다. 이전 승인만 근거로 병합하지 않는다. 필수 검사 실패, 미해결 코멘트, 충돌이 있으면 해결 후 다시 확인한다.
- `main` 병합은 위 조건을 충족하고 팀장의 승인까지 받은 뒤 진행한다. 배포는 팀장 승인 없이 할 수 있다(6절).
- `blog-cms`에는 아직 자동 검사(CI)가 없다. 그동안 "필수 검사"는 작성자가 실행해 PR "검증" 절에 적은 타입 검사·테스트·빌드 명령과 그 결과를 말하며, 리뷰어는 필요하면 같은 명령을 직접 실행해 확인한다.
- 이 절은 팀의 공통 개발규칙이다. GitHub에서 병합을 기술적으로 차단하려면 별도로 브랜치 보호/Ruleset과 필수 승인·대화 해결·검사를 설정해야 한다. 문서 수정만으로 설정이 적용됐다고 간주하지 않는다.

### 병합 담당자와 실제 권한

- **PR 작성자도 해당 저장소의 병합 권한이 있고 팀 병합 조건을 충족하면 본인 PR을 직접 병합할 수 있다.** 본인 PR의 Approve는 불가능하지만 다른 필수 검토자 전원의 승인을 받은 후 병합하는 것은 별개다. 조직 멤버라는 이유만으로 병합 권한이 있다고 가정하지 않는다. 실제 저장소 권한과 브랜치 보호·Ruleset을 확인한다. 일반적으로 Write 이상에서 병합할 수 있으나 저장소 정책에 의해 제한될 수 있다.
- 세부 작업 → 기능, 기능 → `front`/`backend`는 본인 제외 필수 검토자 전원 승인, 미해결 의견 없음, 필요한 검증 완료, 충돌 없음 및 최신 변경 재검토를 확인한 뒤 병합한다. **팀장 한 명의 LGTM/Approve가 다른 필수 검토자 승인을 대신하지 않는다.** 버튼이 활성화되어도 팀 절차를 생략하지 않는다.
- `main` 반영은 위 조건에 더해 팀장 승인을 받는다(배포는 승인 없이 가능, 6절). 병합 권한이 없거나 버튼이 제한되면 팀장 또는 권한 있는 담당자에게 요청한다. 보호 설정을 임의로 바꾸거나 우회하지 않는다.
- **팀장 단독 병합(그때그때 지정):** 팀장 @vscodereader가 특정 PR에 대해 "이번만 단독으로 병합한다"고 직접 밝힌 경우에만, 그 PR은 다른 필수 검토자의 승인 없이 팀장이 병합할 수 있다. PR 본문 "리뷰" 절에 팀장 결정으로 단독 병합한다는 사실과 날짜를 적고, 필수 검토자는 Reviewers 지정 또는 멘션으로 알려 병합 후에도 확인할 수 있게 한다. 팀장이 밝히지 않은 PR에는 적용하지 않으며, 다른 팀원은 이 예외를 쓸 수 없다.
- **2026-12-11 팀장 결정(마감일 예외):** 최성원(@vscodereader)이 올리는 프론트 PR(세부 작업 → `front`, `front` → `main`)은 리뷰어를 지정하지 않고 팀장 단독으로 병합한다. PR 본문 "리뷰" 절에 "팀장 단독 병합(2026-12-11 팀장 @vscodereader 결정)"을 적는다. 다른 팀원 PR에는 적용하지 않는다.

### 공동개발규칙 문서 변경 — 팀장 단독 검토·승인으로 즉시 반영

- **공동개발규칙 문서만 변경하는 경우 팀장 @vscodereader 한 명이 내용을 검토·승인하면 다른 팀원 리뷰·승인 대기 없이 바로 병합할 수 있다.** 별도의 즉시 반영 지시는 필요하지 않다. PR 작성자도 병합 권한이 있으면 팀장 승인 후 직접 병합할 수 있다.
- 팀장이 직접 규칙을 수정하는 경우에는 본인 검토를 마친 뒤 다른 팀원 승인 없이 `main`에 문서 커밋으로 바로 반영할 수 있다. GitHub에서 자기 PR Approve가 불가능하므로 팀장이 작성한 문서 PR은 본문에 자체 검토 결과를 기록하고 병합한다. 실제 GitHub 권한·보호 설정은 준수한다.
- 이 예외는 `.github/AGENTS.md` 등 공동개발규칙 문서만 변경할 때 적용한다. 제품 코드·DB·의존성·배포·권한·보호 설정 변경을 함께 포함하면 일반 절차를 적용한다. 위의 전원 승인·기능/파트별 병합 규정은 이 문서 전용 예외에 한해 적용하지 않는다.
- 규칙 변경 시 기존 문구와의 모순을 확인하고 실제 경로·변경 내역·문서 검증 결과를 기록한다. 반영 후 디스코드에 규칙 변경을 공지하고 모든 팀원은 공지를 반드시 확인하여 최신 문서를 읽는다.

## 5. 코드 규칙

- 한 파일에 한 부품. 프론트 파일명은 kebab-case(`date-range.tsx`), 컴포넌트는 PascalCase(`DateRange`), 훅은 `use-*.ts`로 한다. 다른 언어의 파일·클래스 규칙은 실제 프로젝트의 확정된 관례를 따른다.
- 모양 차이는 `variant`·`size` prop이나 CSS 변수로 처리한다. 비슷한 부품을 중복 생성하지 않는다.
- 여러 화면이 쓰는 부품은 실제 프로젝트의 공통 컴포넌트 위치에, 기능 전용 조합은 해당 기능 위치에 둔다. 없는 경로를 임의로 확정하지 않는다.
- **하드코딩 금지:** px·색·z-index·투명도·시간(ms)·간격을 개별 코드나 CSS에 직접 숫자로 흩어 쓰지 않는다. 기존 공통 디자인 토큰·테마를 사용하고 없으면 기존 구조에 맞춰 필요한 토큰을 추가한다. 정책 숫자는 의미 있는 이름의 상수로 둔다.
- **Tailwind + shadcn/ui(1절, 차차 전환):** 옮긴 화면은 Tailwind 유틸리티 클래스와 shadcn/ui 부품을 쓴다. 색·글꼴·둥글기는 Tailwind 설정에서 기존 테마 토큰(CSS 변수)에 연결해 라이트·다크 테마 전환을 따르게 하고, 임의 값(`w-[123px]`, `bg-[#fff]` 등)으로 숫자·색을 직접 쓰지 않는다. 한 화면 안에서 토큰 CSS 클래스와 Tailwind 클래스를 섞지 않는다(화면 단위로 옮긴다). 아직 옮기지 않은 화면은 위 하드코딩 금지와 토큰 CSS 규칙을 그대로 따른다.
- 하드코딩 검사가 있으면 실행하고, 검사·테스트를 끄거나 예외를 늘려 우회하지 않는다. 아직 없는 검사 파일이 이미 존재하는 것처럼 적지 않는다.
- 미사용 코드·파일을 남기지 않는다. TypeScript라면 `noUnusedLocals` 등 실제 검사 설정을 지킨다. re-export만 하는 barrel 파일을 새로 만들지 않는다.
- 프로젝트에 설정된 import 별칭을 사용하고 깊은 `../../..` 상대경로를 피한다. 설정되지 않은 별칭을 있다고 가정하지 않는다.
- 주석은 왜 그렇게 했는지를 짧게 설명한다. 코드 주석은 영어, 테스트 이름·설명은 한국어로 기존 밀도를 따른다. 단 2절 "규칙 예외" 주석은 정해진 한국어 문장으로 쓴다.
- TypeScript에서 `any` 대신 `unknown`과 타입 좁히기를 사용한다. 들어오는 JSON은 프로젝트에서 정한 스키마 검증 도구로 검사한다. zod를 쓰는 프로젝트면 zod 스키마를 사용한다. 검증 도구를 임의로 교체하지 않는다(꼭 바꿔야 하면 2절 "규칙 예외").
- 리팩터링·공통화는 기존 동작과 화면을 유지해야 한다. 변경 후 실제 화면과 동작을 비교한다.
- 큰 파일도 주변 코드의 이름·형식·주석 밀도를 따른다.
- **여러 기능이 함께 고치는 파일은 자기 영역 자리에만 쓴다(2026-12-03, 충돌 방지).** `blog-cms`의 `backend/src/app.ts`에서 기능을 연결하는 줄(`import`, `app.use`)은 `// [자리] <영역>` 줄 바로 밑에, `backend/README.md`의 API 사용법은 `<!-- [자리] <영역> -->` 줄 바로 밑에만 쓴다. `<영역>`은 기능 브랜치 이름 `feat/backend-<영역>`과 같다(예: 로그인 `auth`, 댓글 `comment`, 글 `post`). 모두 같은 자리에 넣으면 기능 PR끼리 같은 줄을 고쳐 두 번째 PR부터 충돌한다. 다른 영역의 자리는 건드리지 않고, 새 영역이 생기면 공통 기반 담당(최성원)이 자리를 추가한다.

## 6. 보안·데이터

- `.env*` 값·비밀번호·토큰·API 키·개인 파일을 출력하거나 커밋하지 않는다. 키 안내는 실제 개발 저장소의 예제 환경 파일에 값 없이 작성한다.
- 제공처 비밀 키는 서버에만 둔다. 명시적으로 공개 사용이 허용된 브라우저 키만 예외로 한다.
- 영속 데이터는 DB에 저장한다. 브라우저 저장소(localStorage 등)·로컬 `data/` 파일로 대체하지 않는다.
- 운영 DB를 테스트에 쓰거나 운영 DB에 테스트 사용자를 만들지 않는다. 영구 삭제는 사용자 확인 후 진행한다.
- 비밀 값(외부 API 키, JWT 서명 키 등)은 운영에서는 `wrangler secret`으로 Cloudflare에 넣고, 로컬은 저장소 맨 위 `/.dev.vars`에 둔다(`/wrangler.jsonc`와 같은 위치여야 wrangler가 읽는다). `.dev.vars`와 `.env*`는 커밋하지 않고, 키 이름만 예제 파일(`/.dev.vars.example`)에 값 없이 적는다.
- D1·R2는 코드에서 `env`의 바인딩으로만 사용한다. Cloudflare 계정 API 토큰을 코드·문서에 적지 않는다.
- Cloudflare 계정은 팀장이 관리한다. 백엔드 담당 @PswHp, @minseongdeveloper에게도 Workers Platform Admin 권한을 줘서 배포할 수 있다(2026-11-25 팀장 결정, 그 밖에 D1 Read·Workers Platform Read-only·R2 Read). 운영 D1에 직접 SQL을 실행해 데이터를 고치거나 지우지 않는다.
- 쿼리는 값을 문자열로 이어 붙이지 않고 `prepare("… WHERE id = ?").bind(id)`처럼 매개변수로 보낸다(SQL 인젝션 방지).
- SQLite에는 날짜·참거짓 전용 형식이 없으므로 날짜는 ISO 문자열(`TEXT`), 참거짓은 `INTEGER` 0/1로 저장한다.
- 로컬 D1 파일이 생기는 `.wrangler/` 폴더는 커밋하지 않는다.
- 실제 응답이 없는 정보·경로·시간·가격을 지어내지 않는다. 실제 API 실패를 데모 데이터로 몰래 대체하지 않는다. 데모는 가상임을 표시한다.
- 참고용 저장소는 읽기만 하고 설치·실행하지 않는다.
- Graphify를 사용한다면 로컬 분석에만 사용하고 키·환경 변수 값·개인 사진·DB 내용을 넘기지 않는다. 생성 산출물은 커밋하지 않는다. 도구가 설치되어 있다고 가정하지 않는다.

## 7. 설치·실행·도구 확인

- 기술 스택·DB·배포 제공처는 1절 "확정 기술 스택"을 따르고, 버전·실행 명령은 `blog-cms`의 실제 설정(README·package.json·잠금 파일)을 기준으로 한다. 이 규칙 저장소는 실행할 제품 코드를 제공하지 않는다.
- 설치 전 README, 패키지/빌드 설정, 잠금 파일, 버전 파일을 확인한다. 기존 패키지 관리자와 구조를 유지한다.
- 설치 후 필요한 코드 생성·환경 파일 준비·테스트 DB 준비가 있으면 실제 설정에 따른다. 비밀 값은 출력하지 않는다. 환경 확인 도구도 값 자체가 아니라 설정 여부만 표시한다.
- 키가 없는 상태에서 동작 가능한 기능과 키가 필요한 기능을 구분한다. 확인하지 않은 성공을 주장하지 않는다.
- 개발 서버 주소·테스트 사용자 생성·검사·테스트·빌드·마이그레이션·배포 명령은 실제 존재하는 명령만 안내한다. 확정되면 해당 개발 저장소 README에 실행 위치와 함께 기록한다.
- 운영 DB 변경은 팀장 승인 후, 배포는 승인 없이(6절) 실제 프로젝트에 연결된 환경으로만 실행한다.

## 8. 문제 해결과 기록

- 실제 발생한 문제의 증상 → 원인 → 수정 → 검증 → 남은 제한을 기존 문서 위치에 기록한다. 다른 프로젝트의 문제나 통과/실패 숫자를 현재 프로젝트의 상태로 적지 않는다.
- 원래 파일의 CRLF/LF를 유지하고, 셸에서 정규식 백슬래시 등이 변형될 수 있는 편집은 편집 도구로 처리한다.
- 환경 문제는 실제 사용하는 도구(pnpm·Vite·wrangler·D1)를 확인해 진단한다. 해당하지 않는 해결 명령을 그대로 실행하지 않는다.
- 파괴적인 캐시·DB 정리 명령이나 테스트 완화로 원인을 덮지 않는다. 실제 사용하는 환경과 확인된 원인에 맞춰 처리하고 결과를 기록한다.

## 9. 현재 적용 상태와 AI 작업

- 기준은 Full-Stack-Team1 조직이다. 조직 저장소는 `.github`(소개·공통규칙)와 `blog-cms`(제품)다. 기술 스택은 1절 "확정 기술 스택"을 따르고, 운영 주소·진행률은 임의로 확정하지 않는다.
- 조직 기본 권한은 **Read**다(2026-11-24). 팀원은 `blog-cms`에만 개별 Write 권한이 있고 `.github`(공동작업규칙)는 읽기만 할 수 있어, 규칙은 팀장만 고친다. 조직에 새 저장소를 만들면 함께 작업할 팀원에게 저장소별 쓰기 권한을 따로 준다. 비공개 포크 조직 허용은 설정 기록이다. 실제 브랜치·브랜치 보호·개별 저장소 권한·포크 허용은 작업 때 확인한다. 규칙 문서만으로 GitHub의 병합 제한이 자동 적용되지는 않는다.
- 실제 실행한 명령·실제 숫자·직접 확인한 화면만 보고한다. 미확인은 이유와 함께 명시한다.
- AI도 범위 밖 코드·설정·다른 사람 작업을 임의 변경하지 않는다. 작성자가 변경과 검증을 직접 확인한 뒤 PR을 올린다.
- AI 공동작성 표시가 필요한 커밋에는 실제 사용한 AI의 올바른 공동작성 정보를 사용한다. 다른 AI 이름·버전을 복사해 적지 않는다.
- 이전 원문과 이관 대조 기록은 Git 이력에 보존되어 있다. 이 파일은 현재 팀이 적용할 규칙을 설명하며 과거 프로젝트의 상태를 현재 지침으로 반복하지 않는다.
