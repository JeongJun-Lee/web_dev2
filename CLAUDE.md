# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **대상 레포지토리**: `/Users/comseong/n_lm/books/web_dev2` (`https://github.com/JeongJun-Lee/web_dev2.git`)
- **총 Antigravity 대화 수 / 스텝 수**: 5건 / 6,940 스텝
- **최근 작업일**: 2026-09-28 (대화 및 파일 수정 기준)

---

## 1. 프로젝트 개요

### 목적
- GitBook 기반 기술 서적 **『바이브 코딩 심화편』** (웹 개발 시리즈 2권)의 원고 및 에셋을 관리하는 문서 레포지토리입니다.
- 1권(기초편)에서 순수 HTML·CSS·JavaScript로 만든 *사마르칸트 투어 가이드 매칭 서비스*를 기반으로, 로컬 AI IDE(Antigravity IDE) 환경에서 Vue 3·TypeScript·Vite-SSG·JWT 인증(Cloudflare D1)·Stripe 결제·다국어(`vue-i18n`)·모바일 앱(PWA + Capacitor) 및 앱스토어 출시까지 고도화하는 과정을 다룹니다.

### 다루는 기술 스택 (교재 콘텐츠 기준)
- **문서 포맷/플랫폼**: Markdown, GitBook (`gitbook-docs.yaml`, `SUMMARY.md`, `{% hint %}`, `{% embed %}`, `{% include %}` 등 GitBook 문법 사용)
- **교재 내 실습 대상 스택**:
  - **IDE**: Antigravity IDE
  - **프론트엔드**: Vue.js 3, TypeScript, `vue-router@4`, Vite, `vite-ssg`, `@unhead/vue`, `pinia`
  - **백엔드/인프라**: Cloudflare Pages Functions, Cloudflare D1 (SQLite)
  - **서비스 기능**: JWT 인증, Stripe 결제 및 웹훅, `vue-i18n`, 이메일 발송
  - **모바일**: PWA, Capacitor

### 연관 레포지토리 및 멀티 레포 워크스페이스
- 워크스페이스 설정 파일(`/Users/comseong/n_lm/books/web_dev2.code-workspace`)에 다음 3개 레포가 함께 묶여 작업되었습니다:
  1. `web_dev2` (`/Users/comseong/n_lm/books/web_dev2`) — 본 레포 (2권 심화편 원고)
  2. `samarkand-local-mate` (`/Users/comseong/n_lm/dev/samarkand-local-mate`) — 2~5장 예제 코드의 실제 기준이 되는 소스 코드 레포
  3. `web_dev1` (`/Users/comseong/n_lm/books/web_dev1`) — 1권 기초편 원고 및 GitBook PDF 변환 스크립트(`convert_gitbook_to_pdf.py`) 위치

---

## 2. 디렉토리 구조 및 핵심 파일

```text
/Users/comseong/n_lm/books/web_dev2/
├── README.md                          # 책 소개, 프롤로그, 기술 스택, 후원/저작권 안내
├── SUMMARY.md                         # GitBook 목차 (제1~3부, 에필로그, 부록 A~D)
├── gitbook-docs.yaml                  # GitBook Docs 설정 (제목: 바이브 코딩 - 심화편)
├── book_logo_180.png                  # 교재 로고 이미지
├── 1_local_ai_ide.md                  # 제1장: Antigravity IDE와 로컬 개발 환경
├── 2_vue_migration.md                 # 제2장: 바닐라 JS에서 Vue.js로 마이그레이션
├── 3_typescript.md                    # 제3장: TypeScript 입문 및 인터페이스
├── 4_ssg.md                           # 제4장: Vite-SSG와 SEO 최적화
├── 5_auth_jwt.md                      # 제5장: Cloudflare D1과 JWT 기반 로그인
├── 6_booking_payment.md               # 제6장: 달력 UI, Stripe 연동, 웹훅 처리
├── 7_i18n_email.md                    # 제7장: vue-i18n 다국어 지원과 자동 이메일 발송
├── 8_mobile_app.md                    # 제8장: PWA와 Capacitor 모바일 앱 패키징
├── 9_store_launch.md                  # 제9장: 앱스토어 심사 제출 및 리젝 대응
├── epilogue.md                        # 에필로그: 튜토리얼을 넘어 상용 서비스로
├── appendix/
│   ├── 1_e2e_testing.md               # 부록 A: E2E 테스트 자동화
│   ├── 2_github_actions.md            # 부록 B: GitHub Actions CI/CD
│   ├── 3_seo_analytics.md             # (참고) SUMMARY.md에는 미연결 상태의 문서
│   ├── 4_agentic_dev.md               # 부록 C: 한계 돌파 챌린지 1 — 에이전틱 AI 워크플로우
│   └── 5_design_thinking_portfolio.md # 부록 D: 캡스톤 챌린지 — 나만의 풀스택 서비스 직접 런칭하기
├── .gitbook/assets/                   # 본문 삽입용 다이어그램·스크린샷 이미지 (12종)
└── .vscode/mcp.json                   # GitBook MCP 서버 연결 설정 (HTTP Bearer 인증 헤더 포함)
```

---

## 3. Antigravity 주요 작업 이력

### Git 커밋 요약 (`main` 브랜치 기준 최근 이력)
- `2026-09-05` ~ `09-07`: GitBook 초기 구성 및 동기화(`GITBOOK-2`~`4`), 로고·인터페이스 이미지 추가, 리팩토링 전 스냅샷(`2735419`)
- `2026-09-11` ~ `09-16`: 1·2장 리팩토링, `samarkand-local-mate` 실제 코드베이스 기반 2장 재작성(`8f821e1`), 챕터 번호 재편 및 목차 정리(`f108f9f`), GitBook 머지(`GITBOOK-6`~`10`)
- `2026-09-27` ~ `09-28`: CSR/SSR 다이어그램 추가 및 TypeScript·SSG 장 보완(`4a39450`), `2ce804a`, `2100168` (`docs: update book chapters and remove workspace file`)

### 대화별 작업 내역
1. **GitBook Web Development Series** (`2026-09-07`, 1,978 스텝)
   - 2권 심화편 초기 목차 설계 및 귀납적 코드 이해 중심 집필 방향 확정(문법 암기 대신 AI 프롬프팅 → 산출물 이해).
   - 백엔드 DB를 Supabase 대신 1권의 Cloudflare D1(SQLite)을 재활용하는 방향으로 정리.
   - 1·2장 워크플로우 리팩토링: 빈 프로젝트를 새로 만들고 1권 코드를 복사하는 방식 대신 **1권 원본 폴더를 IDE로 바로 열고 Vue.js + Vite 마이그레이션을 지시**하는 흐름으로 `1_local_ai_ide.md`·`2_vue_migration.md` 개편, 터미널 기초·Implementation Plan 승인/브라우저 테스트 승인 절차 설명 추가.
2. **GitBook PDF 변환 최적화** (`2026-09-14`, 3,656 스텝, 주로 `web_dev1` 중심)
   - `web_dev1/convert_gitbook_to_pdf.py`의 GitBook 전용 블록(`{% stepper %}`, `{% code %}`, `{% embed %}`), 이모지, `h4` 스타일, 한글 이탤릭(`_..._`) 렌더링 개선.
   - 1권용 PDF 변환 스크립트를 2권 원고 PDF 변환 시에도 참고/활용할 수 있으나, 본 레포 내 수정 파일은 아님.
3. **기존 작업 보완 요청** (`2026-09-15`, 484 스텝)
   - 실제 `samarkand-local-mate` 코드베이스를 분석해 `2_vue_migration.md` 예제 코드를 실제 코드 기반으로 재작성.
   - 초보자가 이해하기 어려운 표현(예: 삼항 연산자 등) 완화, `2_vue_migration.md` 말미에 2장 요약 및 3장 예고 추가.
   - 기존 3장에서 SSG 내용을 분리해 `4_ssg.md` 신설.
4. **TypeScript 입문 과정 개선** (`2026-09-27`, 64 스텝)
   - `3_typescript.md`를 약 447줄 → 708줄로 확장.
   - 도입부를 객체 대신 단순 변수(`price`)와 상자 라벨 비유로 낮추고, 객체 개념(명함 비유), `extends` 상속 비유, 에러 사례 3종, `export`/`import`, AI 자동완성 효과를 보강.
5. **교재 내용 보완 및 확장** (`2026-09-28`, 758 스텝)
   - `4_ssg.md`의 SEO·SSG 한계(실시간 변경 데이터 대응 방안) 보완 및 `samarkand-local-mate` 실제 코드 기준 정렬.
   - `ViteSSG` 도입 단계(4장 3절: `vue-router@4`, `vite-ssg`만 사용) → SEO 메타태그 단계(4장 9절: `@unhead/vue`의 `createUnhead()` 장착) → 인증/상태관리 단계(5장: `Pinia` 장착 및 `typeof window !== 'undefined'` 가드)로 학습 순서가 앞뒤 충돌 없이 이어지도록 `4_ssg.md`·`5_auth_jwt.md` 정비.

---

## 4. 현재 상태 및 이어서 할 작업

### Git 상태 (`2026-12-09` 확인 기준)
- **현재 브랜치**: `main` (origin/main과 커밋 동기화 기준 최신 커밋 `2100168`)
- **Uncommitted 변경사항** (`git status -s`):
  - `M 4_ssg.md`: 3절을 `ViteSSG` + `vue-router@4` 기본 뼈대로 단순화하고 `@unhead/vue` 등록은 9절과 연결되도록 재정리(진행 중 변경)
  - `M 5_auth_jwt.md`: Pinia 장착 예제를 4장의 `ViteSSG` 콜백 패턴(`createPinia` + `createUnhead`)에 맞추고, SSG 빌드 시 `localStorage` 접근을 위한 `typeof window !== 'undefined'` 안전 가드 안내 추가
  - `M SUMMARY.md`: 부록 D 제목을 `한계 돌파 챌린지 2 — 디자인 싱킹으로 나만의 포트폴리오 기획하기` → `캡스톤 챌린지 — 나만의 풀스택 서비스 직접 런칭하기`로 변경
  - `M appendix/5_design_thinking_portfolio.md`: 부록 D 제목 및 도입부를 1권(디자인 싱킹/컨시어지 MVP)과 이어지는 풀스택 상용 서비스 런칭 캡스톤 내용으로 개편

### 미완료 항목 / 확인 필요 사항
1. **Uncommitted 4개 파일 검토 및 커밋 여부 결정**: 위 4개 파일(`4_ssg.md`, `5_auth_jwt.md`, `SUMMARY.md`, `appendix/5_design_thinking_portfolio.md`)이 스테이징/커밋되지 않은 채 남아 있으므로 변경 내용을 최종 리뷰한 뒤 커밋이 필요합니다.
2. **`samarkand-local-mate` 레포와의 코드 정합성 확인**: 2026-09-28 대화 마지막에 실제 코드 레포(`samarkand-local-mate`)에 `vite-ssg` 및 `@unhead/vue`를 적용한 상태와 4·5장 원고 예제가 완전히 일치하는지 최종 교차 검증이 필요할 수 있습니다.
3. **고아 파일 및 미정리 에셋**:
   - `appendix/3_seo_analytics.md` 파일이 존재하나 `SUMMARY.md`에 연결되어 있지 않습니다(4장 SEO 통합 후 남은 파일인지, 부록 편입 대상인지 확인 필요).
   - `.gitbook/assets/` 내 `image.png`, `image (1).png`, `image (1) (1).png`, `image (2).png` 등 임시 파일명이 그대로 사용 중인지 정리 여부를 점검하면 좋습니다.
4. **후반부 챕터(6~9장) 분량·초보자 친화성 보완**: 1~5장(파일 크기 약 26~48KB)에 비해 6~9장(`6_booking_payment.md` ~ `9_store_launch.md`, 약 5.7~14KB)은 상대적으로 분량이 적어, 필요 시 동일 수준의 상세 설명/예제 보강 여지가 있습니다.

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

### 명령어 안내
- 본 레포(`/Users/comseong/n_lm/books/web_dev2`)는 **순수 Markdown/GitBook 문서 레포**로, `package.json`이나 `pyproject.toml`, 자체 빌드/테스트 스크립트가 존재하지 않습니다.
- GitBook 웹 동기화는 GitHub 원격(`origin/main`) 및 GitBook 연동(`GITBOOK-*` 커밋)으로 처리됩니다.
- PDF 변환이 필요한 경우 연관 레포(`/Users/comseong/n_lm/books/web_dev1`)에 있는 `convert_gitbook_to_pdf.py`를 참고하세요.

### 작업 컨벤션 및 주의사항
1. **GitBook 문법 유지**: `SUMMARY.md` 구조와 본문 내 `{% hint style="info" %}`, `{% code %}`, `{% embed %}`, `{% include %}` 태그 문법을 깨뜨리지 않도록 주의합니다.
2. **문체 및 교육 철학 (귀납적 접근)**:
   - 초보자 관점에서 비유와 맥락을 먼저 제시한 뒤 코드와 원리를 설명합니다.
   - 예제 코드는 임의의 가상 코드가 아니라 `/Users/comseong/n_lm/dev/samarkand-local-mate`의 실제 구조와 앞뒤 장(3장 TS → 4장 Vite-SSG/Unhead → 5장 Pinia/JWT)의 도입 순서를 일관되게 반영해야 합니다.
3. **보안 주의 (시크릿 노출 금지)**:
   - `.vscode/mcp.json` 파일에 GitBook MCP 서버 인증용 Bearer 토큰이 포함되어 있습니다. 이 값을 다른 문서·로그·커밋에 절대 복사하거나 노출하지 마세요(필요 시 환경변수로 치환 권장).
   - 교재 예제에서도 실제 API 키나 JWT 시크릿 원문을 적지 않고 환경변수명/플레이스홀더만 사용하세요.
