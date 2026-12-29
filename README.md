# 김서윤 (`s22600080`)

**한동대학교 전자공학심화 1학년**  
무료 AI와 개발 도구를 활용해 직접 웹 앱, 모바일 앱, 게임을 만들고 있습니다.  
개발 과정에서 자동 테스트와 실제 환경 검증을 구분하며, 확인하지 못한 항목은 미검증으로 표시합니다.

---

## 만든 프로젝트

### 웹 앱 & 생산성

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **커리큘럼 루틴** | FastAPI + PostgreSQL 학습 플래너 | [Live](https://curriculum-routine-v3.vercel.app) · [Repo](https://github.com/s22600080/curriculum-routine-v3) | 웹 배포 · CI/Android CI 통과 · 실기기/운영 복구 검증 전 |
| **한동자리** | 한동대학교 스터디 공간 좌석 안내 시연 웹앱 | [Live](https://handong-jari.vercel.app) · [Repo](https://github.com/s22600080/handong-university-web-projects) | 프로토타입 · 현장 파일럿 전 |
| **모름도 괜찮아** | 그림과 짧은 선택으로 자기 이해 기록을 쌓는 웹·Android 앱 | [Live](https://moreum.vercel.app) · [Repo](https://github.com/s22600080/moreum) | 웹 배포 · Android ANR 재검증 중 |
| **찍으면 일기** | 사진과 글을 Google Drive에 보관하는 개인 사진 일기 | [Live](https://photo-diary-beta.vercel.app) · [Repo](https://github.com/s22600080/photo-diary) | 웹 배포 · 실제 Google 계정/Drive 검증 전 |
| **Knowledge Organizer** | 승인한 노트를 Obsidian Vault에 안전하게 다루는 로컬 도구 | [Repo](https://github.com/s22600080/knowledge-organizer) | 자동 테스트/Windows 패키지 통과 · 실제 Vault 검증 전 |

### 게임 & 인터랙티브

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **여우와 잊힌 글자** | 16개 방을 탐험하는 지식 기반 메트로브레이니아 (Godot 4.7.2) | [Play](https://foxletter.vercel.app) · [Repo](https://github.com/s22600080/foxletter) | 웹 프리뷰 · Godot CI 통과 · 플레이테스트 전 |
| **두뇌 탐험** | 3D 뇌 도감과 14종 미니게임 | [Play](https://s22600080.github.io/brain-explorer/) · [Repo](https://github.com/s22600080/brain-explorer) | 웹 배포 · Android CI 통과 · 인지 효능 미검증 |
| **BORED?** | 서버 없이 바로 즐기는 미니게임 PWA | [Play](https://bored-platform.vercel.app) · [Repo](https://github.com/s22600080/bored-platform) | 웹 배포 · 기기 로컬 기록 · 일부 상호작용은 봇 시뮬레이션 |
| **Smart Math Paper** | 종이를 구부리며 3D 수학 모델을 탐구하는 앱/교구 | [Live](https://smart-math-paper.vercel.app) · [Repo](https://github.com/s22600080/smart-math-paper) | 웹·앱 시뮬레이터 · 실물 센서 시험 전 |

### Android 유틸리티

| 프로젝트 | 소개 | 바로가기 | 상태 / 검증 |
| --- | --- | --- | --- |
| **뾱알림** | 놓친 알림을 캐릭터가 화면 위에서 다시 알려 주는 Android 앱 | [Site](https://bbok-alarm.vercel.app) · [Repo](https://github.com/s22600080/bbok-alarm) | Android CI 통과 · 실제 폰/제조사별 절전 검증 전 |

---

## 출시 준비 현황

11개 프로젝트의 최신 CI 근거, 출시 판단, 미검증 항목을 [프로젝트 출시 준비 매트릭스](docs/PROJECT_RELEASE_MATRIX_2026-12-29.md)에 정리했습니다. 각 저장소의 상세 감사는 해당 저장소의 `docs/RELEASE_AUDIT_2026-12-29.md`에서 확인할 수 있습니다.

**중요:** 자동 테스트 통과는 실제 기기, 실제 계정, 실제 사용자, 법률 검토, 물리 센서 검증을 대신하지 않습니다. 아직 확인하지 않은 기능은 출시 완료로 표시하지 않습니다.

## 주로 쓰는 기술

- **Web**: Next.js, React, TypeScript, Vite, Tailwind CSS, PWA
- **Backend & Local**: FastAPI, PostgreSQL, SQLite
- **Mobile & Game**: Android (Java / Kotlin), Three.js, Godot 4 (GDScript)
