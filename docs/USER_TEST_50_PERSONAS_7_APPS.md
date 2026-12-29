# 50-persona / 7-app adversarial usability test plan

> Status: 350/350 automated persona-app sessions passed in CI. This is deterministic browser/Godot automation, not 50 human participants or 50 autonomous AI agents. Android emulator checks are tracked separately.

## Target applications
- **여우와 잊힌 글자** (`foxletter`): 타이틀→새 게임→이동/점프/상호작용→단서 발견→실패/재시도→저장·복귀. 패드·키보드·마우스 입력을 분리.
- **BORED?** (`bored-platform`): 홈→탐색/미션→게임 1개 플레이→결과·기록→즐겨찾기/백업/초기화 확인. 로컬 저장과 서버 공유를 혼동하지 않음.
- **두뇌 탐험** (`brain-explorer`): 연령 모드 선택→7개 영역→게임 실행/종료→기록·추천→테마/오프라인 패키지. 인지능력 향상 효과를 전제하지 않음.
- **모름도 괜찮아** (`moreum`): 첫 질문→모름/건너뛰기/짧은 응답→후속 질문→요약·수정/유보. 사용자 사실과 AI 추론의 경계를 검증.
- **커리큘럼 루틴** (`curriculum-routine-v3`): 로그인/진입→오늘→일정/학습 기록→수정·삭제→백업/복원→새로고침·다중 화면. 날짜 경계와 동기화 충돌 확인.
- **찍으면 일기** (`photo-diary`): 진입/로그인→사진·기록 탐색→검색/필터→수정·삭제→백업 ZIP→복원·권한 거부. 실제 Google 계정 연결은 테스트 계정 없이는 모의로만 표기.
- **뾱알림** (`bbok-alarm`): 웹 데모 알림 유형·중복 처리·접근성 흐름. Android는 권한·절전·재부팅·화면 오버레이·정확한 알람을 실기기에서 별도 검증.

## Persona set

| ID | Persona | Main pressure / constraint | Test behavior |
|---|---|---|---|
| P01 | 7세 어린이 | 짧은 문장·큰 버튼·실수 후 복구 | 설명 없이 첫 행동을 찾고 막히면 도움말만 사용 |
| P02 | 어린이의 보호자 | 안전·기록·설정 통제 | 아이 사용 전후 데이터와 위험한 동작을 확인 |
| P03 | 벼락치기 고1 | 시간 압박·최소 입력 | 마감 임박 상태에서 가장 빠른 핵심 흐름만 수행 |
| P04 | 계획표를 싫어하는 고1 | 낮은 입력 의지 | 초기 설정을 최소화하고 바로 시작할 수 있는지 확인 |
| P05 | 쉬는 시간 5분 대학생 | 짧은 세션·즉시성 | 5분 안에 진입·핵심 행동·종료를 수행 |
| P06 | 수업 중 몰래 확인하는 대학생 | 조용한 사용·작은 화면 | 무음·짧은 조작·모바일 복귀 흐름을 확인 |
| P07 | 자기이해 질문에 답하기 어려운 22세 | 모름·유보·모순 응답 | 모르겠음·건너뛰기·상황 예시만으로 진행 |
| P08 | 자기 생각을 말로 정리하기 어려운 사용자 | 짧은 답·선택형 응답 | 긴 서술 없이 질문을 끝까지 진행 |
| P09 | 게임 고수 | 최적화·숨은 규칙 탐색 | 규칙 경계·반복 플레이·기록 조작 가능성을 탐색 |
| P10 | 게임 초보 30대 | 학습 부담·실패 회복 | 튜토리얼만으로 첫 성공까지 도달 |
| P11 | 메트로배니아 스피드러너 | 경로 최적화·스킵 탐색 | 지름길·순서 파괴·체크포인트 경계를 탐색 |
| P12 | 지식 탐험 게임 마니아 | 단서 연결·비선형 탐색 | 힌트 없이 단서를 기록하고 되돌아가며 해결 |
| P13 | 오목·오델로 고단자 | 규칙 악용·전략 깊이 | 최선 수·무승부·반복 상태를 탐색 |
| P14 | 퍼즐·스도쿠 숙련자 | 정확성·오류 판별 | 모호한 규칙과 잘못된 입력에 대한 피드백을 검증 |
| P15 | 지하철 출퇴근 직장인 | 한 손·불안정 네트워크 | 작은 화면·중단·복귀·오프라인 상태를 확인 |
| P16 | 알림이 많은 직장인 | 알림 피로·우선순위 | 중복·연속·방해 금지 상황에서 알림 동작을 검증 |
| P17 | 바쁜 부모 | 중단 가능·빠른 재개 | 작업 중 앱을 닫았다 다시 열어 상태를 확인 |
| P18 | 두 자녀를 돌보는 보호자 | 다중 일정·반복 작업 | 서로 다른 일정/기록이 섞이지 않는지 확인 |
| P19 | 68세 어르신 | 큰 글씨·낮은 디지털 숙련 | 용어를 추측하지 않고 화면 문구만으로 수행 |
| P20 | 스마트폰 초보 | 기본 제스처만 사용 | 뒤로가기·새로고침·권한 요청에서 길을 잃는지 확인 |
| P21 | 저시력 사용자 | 확대·명도·대비 | 200% 확대와 고대비에서 핵심 조작 가능 여부 확인 |
| P22 | 키보드만 사용하는 사용자 | 키보드 접근성 | Tab·Shift+Tab·Enter·Space·Escape만으로 핵심 흐름 완료 |
| P23 | 스크린리더 사용자 | 의미 구조·상태 안내 | 레이블·대화상자·오류·상태 변경의 읽기 순서를 확인 |
| P24 | 손 떨림이 있는 사용자 | 넓은 터치 영역 | 작은 버튼·근접 버튼·시간 제한 조작의 실패를 확인 |
| P25 | 개인정보 민감 사용자 | 최소 수집·명확한 동의 | 권한·로그인·백업·삭제·외부 전송을 거부하며 사용 |
| P26 | 계정 생성 거부 사용자 | 비회원 우선 | 로그인 없이 가능한 범위와 차단 지점을 확인 |
| P27 | 데이터를 잃은 경험이 있는 사용자 | 백업·복원 신뢰 | 내보내기·가져오기·삭제 취소·복구 경로를 확인 |
| P28 | 고의 파괴 테스터 | 잘못된 입력·연속 클릭 | 빈 값·긴 문자열·중복 제출·새로고침·뒤로가기를 반복 |
| P29 | 느린 네트워크 사용자 | 지연·타임아웃 | 요청 중 중복 클릭·재시도·화면 이탈을 시도 |
| P30 | 저사양 안드로이드 사용자 | 성능·메모리 | 초기 로딩·애니메이션·화면 전환·장시간 사용을 확인 |
| P31 | 아이폰 사파리 사용자 | 브라우저 차이 | 뷰포트·키보드·다운로드·저장 동작을 확인 |
| P32 | 태블릿 사용자 | 넓은 화면·방향 전환 | 가로/세로 전환과 레이아웃 재배치를 확인 |
| P33 | 다크모드 고정 사용자 | 테마 일관성 | 모든 화면·모달·오류 상태의 대비를 확인 |
| P34 | 큰 글자 선호 사용자 | 150~200% 글자 크기 | 확대 시 잘림·겹침·가로 스크롤을 확인 |
| P35 | 매일 같은 시간 쓰는 사용자 | 반복 사용·습관 | 연속된 날짜와 날짜 경계에서 기록이 정확한지 확인 |
| P36 | 일정이 자주 바뀌는 사용자 | 수정·취소·재배치 | 일정 변경과 삭제가 연결된 화면에 반영되는지 확인 |
| P37 | 여러 기기를 오가는 사용자 | 동기화·충돌 | 두 기기에서 같은 데이터를 바꾸는 상황을 검증 |
| P38 | 사진을 많이 찍는 사용자 | 대량 미디어·메타데이터 | 많은 사진·큰 파일·중복 파일·날짜 정보를 다룸 |
| P39 | 일기를 쓰지만 공개는 싫은 사용자 | 사생활·삭제 | 공개 범위·백업 파일·계정 연결·삭제 범위를 확인 |
| P40 | 알람을 절대 놓치면 안 되는 사용자 | 정확한 시간·복구 | 권한 거부·절전·재부팅·중복 알람 상황을 확인 |
| P41 | 알람을 자주 미루는 사용자 | 스누즈·반복·피로 | 연속 미루기·해제·다음 알람 계산을 검증 |
| P42 | 알림을 전부 꺼 둔 사용자 | 권한 회복·대체 경로 | 권한을 거부한 상태에서 안내와 복구를 확인 |
| P43 | 수학 개념을 시각적으로 배우는 사용자 | 시각 피드백·예측 | 조작 전 결과를 예측하고 화면 모델과 비교 |
| P44 | 게임을 거의 하지 않는 학습자 | 낮은 난도·명확한 목적 | 실패 원인과 다음 행동이 분명한지 확인 |
| P45 | 성취·랭킹에 민감한 사용자 | 공정성·기록 신뢰 | 점수·순위·초기화·중복 기록의 경계를 확인 |
| P46 | 경쟁보다 혼자 탐색하는 사용자 | 압박 없는 진행 | 랭킹·연속 기록 없이도 핵심 콘텐츠에 접근 |
| P47 | 한국어가 익숙하지 않은 사용자 | 쉬운 한국어·용어 | 전문 용어·줄임말·모호한 안내를 만났을 때 수행 |
| P48 | 주의가 쉽게 분산되는 사용자 | 짧은 단계·복귀 단서 | 중간 이탈 후 현재 위치와 다음 행동을 찾음 |
| P49 | 완벽주의 성향의 사용자 | 되돌리기·수정 | 잘못 입력한 데이터를 안전하게 고치고 취소 |
| P50 | 제품을 처음 보는 냉정한 평가자 | 첫인상·가치 전달 | 설명 없이 60초 사용 후 가치와 막힌 지점을 기록 |

## Execution protocol

1. Each persona is a distinct test lens, not a claim of a distinct human or an independent AI model. Run each app flow in a fresh browser context/profile where supported.
2. The full design space is 50 personas × 7 apps = **350 persona-app sessions**. Record each session independently; do not infer that a persona passed because another persona passed.
3. Use only controls and text present in the built app. Do not invent selectors, routes, API endpoints, or expected UI copy.
4. For each session capture: app commit SHA, persona ID, device/viewport, starting state, action sequence, observed result, console/page errors, network failures, screenshots, persistence after reload, and severity.
5. Separate deterministic CI/browser automation, mocked external integrations, real-account tests, and physical-device tests. A mocked Drive/notification fixture is not evidence of real Google/Android behavior.
6. A defect is confirmed only when a reproducible action sequence demonstrates incorrect behavior. Record expected behavior, actual behavior, reproduction rate, and the smallest failing test.
7. Never use real personal photos, diaries, credentials, or sensitive records in fixtures. Use synthetic data. Verify deletion and export with disposable test data.
8. Accessibility checks are task completion checks, not merely the presence of ARIA attributes. Test keyboard-only, screen-reader semantics, zoom, contrast, touch target size, and error recovery.
9. For games, test exploration, sequence breaking, repeat attempts, invalid inputs, save/load, controller and keyboard. Do not reduce the evaluation to tutorial completion.
10. For alarm/scheduler apps, real-device validation is mandatory for timing, background execution, permission revocation, reboot, and OEM battery management.

## App-specific evidence already present in repository

- **foxletter**: Godot contracts cover gameplay, stage progression, save validation, keyboard/gamepad and UI modal focus. Persona-specific blind-play fairness and clue discoverability still require recorded play sessions.
- **bored-platform**: Playwright E2E covers exported routes/games, responsive layouts, favorites, history, backup controls, reset confirmation and daily stamping. Shared cross-user ranking/voting must not be presented as real backend behavior without a server implementation.
- **brain-explorer**: Browser suite covers web and offline package, four age modes, seven regions, fourteen games, responsive widths, themes, CSP and records. Cognitive/medical efficacy is outside what these tests establish.
- **moreum**: Existing browser/API tests do not establish that people who cannot answer self-reflection questions can complete the journey. The highest-value persona tests are P07/P08/P48/P49, including skip, uncertainty, contradiction, revision and AI-inference labeling.
- **curriculum-routine-v3**: Browser suite covers five main screens, responsive widths, themes, enlarged text, dialogs and theme persistence. Multi-device conflict and production push behavior require separate environments.
- **photo-diary**: Browser suite uses a fake Drive fixture and covers search, mood/todo filters, editing, lightbox keyboard controls, calendar, ZIP export, account panel and deletion cancellation. It does not prove real Google OAuth/Drive sync.
- **bbok-alarm**: Browser suite covers demo notification examples, duplicate suppression, keyboard activation, privacy copy and responsive pages. It does not prove Android alarm delivery under real background/Doze/OEM restrictions.

## Automated execution record — 2026-12-29

The following counts are based on completed GitHub Actions persona-test steps, not on test design alone. Each session used a fresh browser context (or a fresh Godot scene lifecycle).

| App | Designed | Executed | Result | Evidence |
|---|---:|---:|---|---|
| foxletter | 50 | 50 | **50 gameplay sessions passed** | Godot CI #52452385064 completed successfully; title and gameplay lifecycle sessions passed, along with existing room/boss/ending/save/audio contracts. |
| bored-platform | 50 | 50 | **50 passed** | Latest CI #52451762714; 50 isolated contexts rotate through the full page/game catalog, with six widths, light/dark and reduced-motion variants. |
| brain-explorer | 50 | 50 | **50 passed** | App CI #52452876165; logs confirm 10/20/30/40/50 session milestones. Android API 34/36 also passed. |
| moreum | 50 | 50 | **50 passed** | Checks #52451108046; pytest reported 115 passed, 1 warning. |
| curriculum-routine-v3 | 50 | 50 | **50 passed** | Latest CI #52451674698; 50 isolated contexts × five navigation screens with alternating navigation order. Existing frontend tests: 50 passed. |
| photo-diary | 50 | 50 | **50 passed** | Browser job #162257664345 in test run #52451259031; synthetic Drive fixture, six widths, themes and motion variants. |
| bbok-alarm | 50 | 50 | **50 passed** | Latest CI #52451686923; 50 isolated Chromium contexts with varied family-text, delivery and filtered-ad notification flows. |

**Current verified persona-session result: 350/350 passed.** All seven persona suites completed successfully. This is automated UI coverage, not a human usability study.

## Result ledger

| App | Persona sessions designed | Sessions actually executed | Confirmed app defects | Fixed + regression-tested | Remaining blockers |
|---|---:|---:|---:|---:|---|
| foxletter | 50 | 50 (50 passed) | — | — | Full Godot CI completion; deeper clue-discovery and controller sessions beyond current action smoke |
| bored-platform | 50 | 50 (50 passed) | — | — | Real multi-user backend behavior and physical-device accessibility |
| brain-explorer | 50 | 50 (50 passed) | — | — | Cognitive/medical efficacy is not established by UI tests; Android API 34/36 emulators passed |
| moreum | 50 | 50 (50 passed) | — | 3 persona regressions added and passing | Android API 34 retry in progress after emulator ADB timeout (API 36 passed); human usability and contradiction/revision depth |
| curriculum-routine-v3 | 50 | 50 (50 passed) | — | — | Multi-device conflict and production push behavior (API 34/36 emulators passed) |
| photo-diary | 50 | 50 (50 passed) | — | — | Real Google OAuth/Drive account testing (API 34/36 emulators passed with fake Drive fixture) |
| bbok-alarm | 50 | 50 (50 passed) | — | — | Real alarm delivery under Doze/reboot/OEM battery policies |

## Exit criteria

- No P0/P1 defect remains in a core journey.
- Every confirmed P1/P2 defect has a regression test and a linked commit.
- No claim of real account, notification delivery, cross-device sync, accessibility conformance, or learning efficacy without the corresponding evidence.
- All 350 designed sessions have a result, or an explicit blocked/not-applicable reason. Do not convert unrun sessions into passes.


## 2단계 행동 기반 UX 검증

기존 350/350은 자동화 회귀 결과이며, 서로 다른 50개 성향의 실제 사용성 평가로 해석하지 않는다. 각 앱의 현재 페르소나 테스트는 화면·경로·행동 일부를 순환하므로 목표·탐색 전략·실패 대응·신뢰 기준이 서로 다른 행동 기반 시나리오가 추가로 필요하다.

2단계 설계와 앱별 시나리오, 세션 기록 스키마, 심각도 기준, 실제 참가자 평가 프로토콜은 [USER_EXPERIENCE_VALIDATION_PHASE2.md](USER_EXPERIENCE_VALIDATION_PHASE2.md)에 기록했다. 이 문서는 테스트 설계이지, 2단계 시나리오가 이미 실행되었거나 실제 참가자 평가가 끝났다는 의미가 아니다.
