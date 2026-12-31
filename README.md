# 안녕하세요 👋 (s22600080)

한동대학교에서 학습 도구와 캠퍼스 서비스를 직접 만들고 있습니다. 무료 AI와 개발 도구를 활용해 웹 앱, 모바일 앱, 게임을 만들며, 설계 문서와 실제 구현을 함께 관리합니다. 확인하지 못한 내용은 미검증으로 표시합니다.

**Hi!** I build web and mobile apps, games, and campus tools. I distinguish automated CI evidence from real-device and real-user validation.

## 대표 프로젝트

### 학습·생산성·개인 기록

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **커리큘럼 루틴** | 계정별 학습 계획과 집중 기록을 관리하는 PWA | [Live](https://curriculum-routine-v3.vercel.app) · [Repo](https://github.com/s22600080/curriculum-routine-v3) | 웹·Android CI 통과 · 다중 기기 운영 충돌 검증 전 |
| **모름도 괜찮아** | 그림과 짧은 선택으로 자기 이해 기록을 쌓는 웹·Android 앱 | [Live](https://moreum.vercel.app) · [Repo](https://github.com/s22600080/moreum) | 웹 CI 통과 · Android 안정성 재검증 및 UX 평가 진행 |
| **찍으면 일기** | 사진과 글을 Google Drive에 보관하는 개인 사진 일기 | [Live](https://photo-diary-beta.vercel.app) · [Repo](https://github.com/s22600080/photo-diary) | 웹·Android CI 통과 · 실제 Google 계정/Drive 검증 전 |
| **Knowledge Organizer** | 승인한 노트를 Obsidian Vault에 안전하게 다루는 로컬 도구 | [Repo](https://github.com/s22600080/knowledge-organizer) | 자동 테스트/Windows 패키지 통과 · 실제 Vault 검증 전 |
| **한동자리** | 한동대학교 스터디 공간 좌석 안내 프로토타입 | [Live](https://handong-jari.vercel.app) · [Repo](https://github.com/s22600080/handong-university-web-projects) | 프로토타입 · 현장 파일럿 전 |

### 게임·탐험·인터랙티브

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **여우와 잊힌 글자** | 16개 방을 탐험하는 지식 기반 메트로브레이니아 | [Play](https://foxletter.vercel.app) · [Repo](https://github.com/s22600080/foxletter) | Godot CI 통과 · 실제 플레이테스트 전 |
| **두뇌 탐험** | 3D 뇌 도감과 14종 미니게임 | [Play](https://s22600080.github.io/brain-explorer/) · [Repo](https://github.com/s22600080/brain-explorer) | 웹·Android CI 통과 · 인지 효능 미검증 |
| **BORED?** | 서버 없이 바로 즐기는 미니게임 PWA | [Play](https://bored-platform.vercel.app) · [Repo](https://github.com/s22600080/bored-platform) | 웹·Android CI 통과 · 로컬 기록 중심, 일부 시뮬레이션 구분 필요 |
| **Smart Math Paper** | 종이를 구부리며 3D 수학 모델을 탐구하는 앱·교구 | [Live](https://smart-math-paper.vercel.app) · [Repo](https://github.com/s22600080/smart-math-paper) | 웹·앱 시뮬레이터 · 실물 센서 시험 전 |

### Android 유틸리티

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **뾱알림** | 놓친 알림을 캐릭터가 화면 위에서 다시 알려 주는 Android 앱 | [Site](https://bbok-alarm.vercel.app) · [Repo](https://github.com/s22600080/bbok-alarm) | Android CI 통과 · 실제 폰/제조사별 절전 검증 전 |

## 출시 준비 및 사용자 경험 검증

11개 프로젝트의 최신 CI 근거, 출시 판단, 미검증 항목은 [프로젝트 출시 준비 매트릭스](docs/PROJECT_RELEASE_MATRIX_2026-12-29.md)에서 확인할 수 있습니다.

7개 앱의 기존 자동화 테스트는 350/350 통과 기록이 있습니다. 이는 실제 사용자 50명의 평가가 아니며, 행동 기반 시나리오와 실제 참가자 사용성 평가는 별도 관문으로 진행합니다. 상세 계획은 [50개 페르소나 자동화 테스트 기록](docs/USER_TEST_50_PERSONAS_7_APPS.md), [2단계 사용자 경험 검증 설계](docs/USER_EXPERIENCE_VALIDATION_PHASE2.md), [실제 참가자 평가 진행자 가이드](docs/UX_PARTICIPANT_SESSION_GUIDE.md)를 참고해 주세요.

**중요:** 자동 테스트 통과는 실제 기기, 실제 계정, 실제 사용자, 법률 검토, 물리 센서 검증을 대신하지 않습니다. 아직 확인하지 않은 기능은 출시 완료로 표시하지 않습니다.

## 이렇게 작업합니다

- 설계 문서와 구현을 나란히 둡니다.
- 확인되지 않은 것은 미검증으로 표시합니다.
- 보안: 공개 저장소에 시크릿과 개인정보를 넣지 않습니다.
- 커밋 메시지는 Conventional Commits 형식(`feat:`, `fix:`, `docs:`)을 씁니다.

## 주로 쓰는 기술

- **Web**: Next.js, React, TypeScript, Vite, Tailwind CSS, PWA
- **Backend & Local**: FastAPI, PostgreSQL, SQLite
- **Mobile & Game**: Android (Java / Kotlin), Three.js, Godot 4 (GDScript)

## Contact

- GitHub: [@s22600080](https://github.com/s22600080)
- 보안 문제는 [curriculum-routine-v3의 SECURITY.md](https://github.com/s22600080/curriculum-routine-v3/blob/main/SECURITY.md)에 적힌 방법으로 알려 주세요.
