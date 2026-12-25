# 안녕하세요 👋 (s22600080)

한동대학교에서 학습 도구와 캠퍼스 서비스를 직접 만들고 있습니다. 대표 프로젝트는 학습 루틴 관리(curriculum-routine-v3)와 교내 좌석 안내(한동자리)입니다. 설계 문서와 실제 구현을 함께 두고, 검증하지 않은 내용은 그렇게 표시합니다.

**Hi!** I build small web and mobile apps for study planning and campus services, and I write down what I could not verify.

## 대표 프로젝트

| 프로젝트 | 한 줄 설명 | 스택 | 링크 |
| --- | --- | --- | --- |
| [curriculum-routine-v3](https://github.com/s22600080/curriculum-routine-v3) | 계정별 학습 계획을 PostgreSQL에 저장하고 여러 기기에서 동기화하는 PWA. 공개 프리뷰 | React, Vite, FastAPI, PostgreSQL, PWA | [사이트](https://curriculum-routine-v3.vercel.app) · [검증 기록](https://github.com/s22600080/curriculum-routine-v3/blob/main/docs/RELEASE_READINESS.md) |
| [knowledge-organizer](https://github.com/s22600080/knowledge-organizer) | Obsidian 노트를 로컬에서 검증·분류하는 도구. 자동 테스트 93개 | Python, FastAPI, SQLite | [저장소](https://github.com/s22600080/knowledge-organizer) |
| [bored-platform](https://github.com/s22600080/bored-platform) | 심심함을 재미로 바꾸는 인터랙티브 미니게임 PWA (서버 없이 동작) | Next.js, TypeScript | [사이트](https://bored-platform.vercel.app) |
| 한동자리 | 교내 학습공간 좌석 안내 시연 프로토타입(QR 인증 흐름, 가상 데이터). 소스는 비공개로 전환했습니다 | React, Tailwind CSS | [사이트](https://handong-jari.vercel.app) |
| [bbok-alarm](https://github.com/s22600080/bbok-alarm) | 놓친 알림을 방해되지 않는 순간에 다시 알려 주는 Android 스파이크와 시안 | Kotlin, Android | [시안](https://bbok-alarm.vercel.app) |
| [raw-core](https://github.com/s22600080/raw-core) | 대학생 공고 모음: 원문 보기·조건 매칭·공고별 AI 질의 (Vercel 서버리스, 예시 데이터) | Node.js, Vercel Functions | [사이트](https://raw-core.vercel.app) |
| [brain-explorer](https://github.com/s22600080/brain-explorer) | 3D 뇌를 돌려 부위를 고르면 설명과 훈련 게임 8종으로 이어지는 웹 게임. 의료용 검사가 아닙니다 | HTML, JavaScript, three.js | [해보기](https://s22600080.github.io/brain-explorer/) |
| [smart-math-paper](https://github.com/s22600080/smart-math-paper) | 종이를 접고 구부리는 동작을 화면의 3D 수학 모델과 잇는 학습 교구 기획. 실물 시제품은 아직 없습니다 | 센서 보드 프로그램, 측정 앱, 조립 도면 | [저장소](https://github.com/s22600080/smart-math-paper) |

## 검증 기록

- **자동화 상태**: [curriculum-routine-v3 CI](https://github.com/s22600080/curriculum-routine-v3/actions/workflows/ci.yml) ![CI](https://github.com/s22600080/curriculum-routine-v3/actions/workflows/ci.yml/badge.svg) · [knowledge-organizer test](https://github.com/s22600080/knowledge-organizer/actions/workflows/test.yml) ![test](https://github.com/s22600080/knowledge-organizer/actions/workflows/test.yml/badge.svg)
- **curriculum-routine-v3**: GitHub Actions에서 프런트 테스트·빌드와 PostgreSQL 16 기반 API 테스트를 실행합니다. 2026-12-14 Production에서 가입 → 상태 저장 → 계정 삭제 → 기존 토큰 무효화 → 재로그인 거부 흐름을 확인했습니다. 남은 위험과 미검증 항목은 [RELEASE_READINESS.md](https://github.com/s22600080/curriculum-routine-v3/blob/main/docs/RELEASE_READINESS.md)에 있습니다.
- **knowledge-organizer**: 로컬 테스트 93개 통과(2026-12-15 실행, 실패 0·오류 0·건너뜀 4), 중복·링크 검사와 마이그레이션 테스트를 포함합니다.
- **공개 사이트**: 배포된 페이지의 접근성·SEO·best practices를 Lighthouse로 확인하고 있으며, 한동자리는 CI에서 실브라우저 스모크 테스트로 런타임 오류와 렌더 여부를 확인합니다.
- 그 밖의 저장소는 프로토타입·시안·기획 단계이며, 운영 검증을 주장하지 않습니다.

## 이렇게 작업합니다

- 설계 문서와 구현을 나란히 둡니다. 확인되지 않은 것은 "미검증"이라고 적습니다.
- 보안: 로그인 제한은 아이디와 IP 기준입니다. CDN 런타임을 피하고 빌드에 포함하며, 불가피한 외부 스크립트는 버전과 무결성을 고정합니다. 공개 저장소에는 시크릿과 개인정보를 넣지 않습니다.
- 커밋 메시지는 Conventional Commits 형식(`feat:`, `fix:`, `docs:`)을 씁니다.

## Contact

- Location: Pohang, South Korea
- GitHub: [@s22600080](https://github.com/s22600080)
- LinkedIn: [김서윤](https://www.linkedin.com/in/siroyuki/)
- 보안 문제는 [curriculum-routine-v3의 SECURITY.md](https://github.com/s22600080/curriculum-routine-v3/blob/main/SECURITY.md)에 적힌 방법으로 알려 주세요.
