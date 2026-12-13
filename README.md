<div align="center">
  <h1>이동훈 | Donghun Lee</h1>
  <p>Frontend Developer · React · TypeScript · Next.js</p>
  <p><strong>흔들리지 않는 화면을 만드는 개발자</strong></p>

  <a href="https://github.com/Donghunn-Lee"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>&nbsp;<a href="https://donghunn-lee-blog.vercel.app"><img src="https://img.shields.io/badge/Blog-20C997?style=flat-square&logo=rss&logoColor=white"/></a>&nbsp;<a href="mailto:dh82680@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
</div>

<br/>

## About

- 조회형 서비스 SlateKR과 브라우저 게임 AimTest를 혼자 기획부터 배포까지 만든 프론트엔드 개발자입니다.
- 개발에 Claude Code 등 AI 코딩 도구를 적극 활용하며, 방향과 범위 · 설계안 채택은 직접 정합니다([SlateKR 개발 방식](https://github.com/Donghunn-Lee/slate-kr#개발-방식)).
- 결과는 프로젝트 지침과 자동 검사(타입 · 린트 · 테스트 · 빌드), 측정값, 실제 화면으로 확인합니다.
- 커밋 로그만으로는 설계 의도와 판단 과정을 알기 어려워, 작업 단위마다 계획과 기록을 남깁니다.

---

## Skills

| | |
|---|---|
| **Frontend** | <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/Next.js_(App_Router)-000000?style=flat-square&logo=next.js&logoColor=white"/> <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white"/> <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/> |
| **품질 · 배포** | <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/> |

---

## Projects

### SlateKR — 국내 상장 종목의 가격 · 재무 · 공시를 조회하는 웹앱

개인 프로젝트 · 2026.04 ~ 11 &nbsp;|&nbsp; [Live(가상 데이터 데모)](https://slate-kr.vercel.app) · [GitHub](https://github.com/Donghunn-Lee/slate-kr) · [블로그](https://donghunn-lee-blog.vercel.app/blog/slatekr/)

<img width="800" alt="SlateKR 홈" src="https://github.com/Donghunn-Lee/slate-kr/raw/main/docs/images/hero.png" />

약 2,590개 종목과 국내 · 해외 지수 12개를 다룹니다. 시세는 가상 데이터이고, 재무 · 공시는 DART 실데이터입니다. Live의 '데모 설정'에서 가격 API 지연 · 실패 시의 화면을 볼 수 있습니다.

- **[부분 실패 UI](https://donghunn-lee-blog.vercel.app/blog/slatekr/174/)** — 종목 상세의 세 데이터 소스는 섹션 단위 Suspense로, 여러 건 조회는 allSettled로 나눔 → 한 곳이 늦거나 실패해도 나머지는 그대로 표시
- **[글꼴 교체 CLS](https://donghunn-lee-blog.vercel.app/blog/slatekr/197/)** — 웹 글꼴로 바뀔 때 달라지던 헤더 줄 나눔을 화면 폭 구간마다 고정 → 두 종목에서 PageSpeed 6회 중 2 ~ 3회 나오던 CLS 0.16 · 0.27이 6회 모두 0.014 이하
- **[hydration 불일치](https://donghunn-lee-blog.vercel.app/blog/slatekr/195/)** — 차트와 시세 캐시를 공유하던 헤더가 hydration 렌더에서는 캐시를 읽지 않게 함 → 재현 80회 중 4회 나오던 불일치를 고치고 회귀 테스트로 고정
- **[가상 시세 전환](https://donghunn-lee-blog.vercel.app/blog/slatekr/188/)** — 시세 소스가 제3자 제공을 허용하지 않는 것을 확인하고 배포를 중단한 뒤, 가격 · 지수 · 순위를 서버 생성기로 교체 → 생성기가 기존 시세 API와 같은 형태로 응답해 화면 · 폴링 · 캐시 구조는 그대로

`Next.js 16 App Router` `TypeScript` `Tailwind CSS v4` `TanStack Query v5` `Zustand` `Zod` `Vitest`

<br/>

### AimTest — 브라우저 1인칭 에임 트레이너

개인 프로젝트 · 2025.03 ~ 05 · 2025.10 ~ 2026.02 · 재정비 2026.10 ~ 11 &nbsp;|&nbsp; [Live](https://fps-aim-test.vercel.app) · [GitHub](https://github.com/Donghunn-Lee/aimtest) · [블로그](https://donghunn-lee-blog.vercel.app/blog/aimtest/)

<img width="800" alt="AimTest 인게임" src="https://github.com/user-attachments/assets/50a0ffac-d22a-40ac-9fa1-bb16ae795f9d" />

Pointer Lock으로 마우스 입력을 받아 캔버스 rAF 루프 하나로 그리는 게임입니다. 프레임마다 바뀌는 값은 React 밖(ref · 클래스)에 두고, 화면에 필요한 값만 state에 남겼습니다.

- **[렌더 루프 단일화](https://donghunn-lee-blog.vercel.app/blog/aimtest/10/)** — 캔버스에 그리는 rAF를 하나로 모으고 그리기는 순수 함수 렌더러에 맡김 → 색이 바뀔 때마다 테두리가 거칠어지던 현상이 사라짐
- **[참조 안정성](https://donghunn-lee-blog.vercel.app/blog/aimtest/23/)** — 인게임 TIME이 0에 고정되던 문제. 훅이 반환하는 actions의 참조를 고정하고 타겟 배열을 state로 복사하던 경로를 없앰 → GameWorld 렌더 약 670 → 260회(12초 플레이), 이후 리렌더 정리로 49회
- **[마우스 순간이동](https://donghunn-lee-blog.vercel.app/blog/aimtest/24/)** — 입력 델타를 큐에 누적해 프레임 경계에서 소비하고, Pointer Lock에 unadjustedMovement를 적용 → 자동 입력 12왕복에서 순간이동이 왕복당 6.5회 → 0

`React 19` `TypeScript` `Vite 8` `Tailwind CSS` `framer-motion` `Vitest`

<br/>

### 팀 프로젝트

Codeit Sprint 프론트엔드 부트캠프에서 진행한 팀 프로젝트입니다.

| | 담당 | 구성 · 기간 | 링크 |
|---|---|---|---|
| **Coworkers** — 업무 진행 상황을 시각화하는 협업 서비스 | GNB · 로그인/회원가입 · 계정 설정 — 인증 로직을 Next.js middleware로 옮겨 페이지 진입 전 접근 제어 · 서버/UI 상태 책임 분리(TanStack Query / Zustand persist) · 공통 타입 정리 | FE 5인 · 팀장 · 2025.01 ~ 02 | [Live](https://coworkers-11-4-7.vercel.app)<br>[GitHub](https://github.com/Team-7-Coworkers/coworkers)<br>[Demo](https://vimeo.com/1164909640)<br>[Storybook](https://6790b5618908c7f3c173e416-tnmzksstva.chromatic.com) |
| **Taskify** — Drag & Drop 기반 협업 대시보드 | 칸반 대시보드(dnd-kit) — DragOver 로컬 갱신 · DragEnd에서만 서버 동기화 · 실패 시 롤백 | FE 5인 · 팀장 · 2024.12 | [Live](https://taskify-11-3-8.netlify.app)<br>[GitHub](https://github.com/Codeit-Sprint-Part-3-Team-8/Taskify)<br>[Demo](https://vimeo.com/1164236665) |

---

## Writing

SlateKR · AimTest 작업 과정을 블로그에 글로 남깁니다 — [SlateKR 시리즈](https://donghunn-lee-blog.vercel.app/blog/slatekr/) 199편 · [AimTest 시리즈](https://donghunn-lee-blog.vercel.app/blog/aimtest/) 26편.

---

## Contact

📧 dh82680@gmail.com<br>
📝 [donghunn-lee-blog.vercel.app](https://donghunn-lee-blog.vercel.app)
