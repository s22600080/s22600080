# 11개 프로젝트 출시 준비 현황 — 2026-12-29

이 표는 기본 브랜치의 최신 확인 커밋에 연결된 GitHub Actions 실행과 이번 출시 감사 PR을 기준으로 작성했다. "CI 통과"는 자동화 테스트 결과일 뿐, 실기기·실사용·법률·운영 검증 완료를 뜻하지 않는다.

| 프로젝트 | 최신 확인 자동 검증 | 출시 판단 | 주요 미검증 사항 | 감사 PR |
|---|---|---|---|---|
| [커리큘럼 루틴 v3](https://github.com/s22600080/curriculum-routine-v3) | CI #89 성공, Android #19 성공 | 제한 공개 후보 | 운영 DB 복원, 다중 기기 충돌, 실기기, 푸시, 파일럿 | [#52](https://github.com/s22600080/curriculum-routine-v3/pull/52) |
| [뾱알림](https://github.com/s22600080/bbok-alarm) | CI #46 성공, Android #52 성공 | Android 제한 베타 후보 | 제조사별 백그라운드 정책, 권한 철회, 오버레이 충돌, 실기기 | [#18](https://github.com/s22600080/bbok-alarm/pull/18) |
| [한동자리](https://github.com/s22600080/handong-university-web-projects) | CI #12 성공 | 현장 파일럿 전 제한 배포 | 실제 좌석/QR 배치, 다중 사용자 동시성, 운영 규칙, 배포 원본 통합 | [#6](https://github.com/s22600080/handong-university-web-projects/pull/6) |
| [BORED?](https://github.com/s22600080/bored-platform) | CI #41 성공, Android #25 성공 | 정적 콘텐츠 공개 가능, 베팅/커뮤니티 기능 제한 | 베팅형 게임 등급 검토, 로컬 데이터 복구, 봇 표시, 위기 안내 | [#17](https://github.com/s22600080/bored-platform/pull/17) |
| [Smart Math Paper](https://github.com/s22600080/smart-math-paper) | test #19 성공, phone #18 성공, Pages #7 성공 | 시뮬레이터 공개 가능, 센서 제품 보류 | 실제 센서, 물리 보정, 반복 측정, 오차/드리프트 | [#8](https://github.com/s22600080/smart-math-paper/pull/8) |
| [Knowledge Organizer](https://github.com/s22600080/knowledge-organizer) | test #41 성공, Windows package #16 성공 | 샘플 폴더 제한 베타 후보 | 실제 Vault 복제본, Windows 경로 경계, 중단 복구, 원본 보존 | [#9](https://github.com/s22600080/knowledge-organizer/pull/9) |
| [모름도 괜찮아](https://github.com/s22600080/moreum) | checks #15 성공, Android #41 취소됨 | Android 안정성 재검증 필요 | ANR 재현/원인, 실기기, 사용자 이해도, 전문가 검토 | [#15](https://github.com/s22600080/moreum/pull/15), [ANR 진단 #14](https://github.com/s22600080/moreum/pull/14) |
| [찍으면 일기](https://github.com/s22600080/photo-diary) | test #50 성공 | 실제 계정 베타 보류 | 실제 Google OAuth/Drive, 실기기, 삭제·복구·동기화 | [#12](https://github.com/s22600080/photo-diary/pull/12) |
| [두뇌 탐험](https://github.com/s22600080/brain-explorer) | Android app #23 성공 | 교육용 게임 공개 가능 | 연령대 사용성, 접근성, 저사양 성능, 실기기 데이터 흐름 | [#11](https://github.com/s22600080/brain-explorer/pull/11) |
| [여우와 잊힌 글자](https://github.com/s22600080/foxletter) | Godot CI #19 성공 | 공개 프리뷰 가능 | 퍼즐 공정성, 단서 발견률, 힌트, 입력 장치별 실사용 | [#12](https://github.com/s22600080/foxletter/pull/12) |
| [프로필/포트폴리오](https://github.com/s22600080/s22600080) | 해당 커밋 SHA에 연결된 Actions 실행 없음 | 프로젝트 허브 | 데모 링크 접근성, 비공개 저장소 안내, 상태 메타데이터 | [#3](https://github.com/s22600080/s22600080/pull/3) |

## 유사 제품 조사에서 가져올 점

기능 목록을 그대로 복제하지 않고, 각 제품이 해결하는 사용자 문제와 신뢰 구조를 비교했다.

| 프로젝트 | 비교 대상 | 가져올 설계 원칙 | 피해야 할 모방 |
|---|---|---|---|
| 커리큘럼 루틴 | [TickTick](https://ticktick.com/), [MyStudyLife](https://mystudylife.com/) | 반복 일정·달력·집중 기록·학기/시험 맥락을 하나의 흐름으로 연결 | 기능을 많이 넣어 학습자가 매일 계획을 관리하는 데 시간을 쓰게 만들기 |
| 뾱알림 | [BuzzKill](https://buzzkillapp.com/), [NotiGuy](https://play.google.com/store/apps/details?id=com.dynamic.notifications) | 알림 규칙, 중복 억제, 사용자가 제어하는 시점과 표현, 기기 내 처리 | 알림 원문을 불필요하게 외부로 보내거나 운영체제 제한을 무시한 상시 오버레이 |
| 한동자리 | [UNIST 도서관 스터디룸 예약](https://library.unist.ac.kr/en/libraryservice/studyroom/) | QR 확인 시점, 예약 유효 시간, 미확인 취소 같은 운영 상태를 명확하게 표시 | 실제 학교 시스템과 연결되지 않은 상태에서 공식 예약처럼 보이게 만들기 |
| BORED? | [Poki](https://poki.com/) | 바로 시작, 모바일/데스크톱 일관성, 발견하기 쉬운 카테고리와 인기 콘텐츠 | 서버 없는 가상 랭킹을 실제 커뮤니티 경쟁으로 오인시키기 |
| Smart Math Paper | [Origami Simulator](https://origamisimulator.org/), [GeoGebra 3D](https://help.geogebra.org/hc/en-us/articles/8493632359069-3D-Calculator) | 사용자의 조작과 수학 모델 사이를 즉시 연결하고, 변화 과정을 관찰하게 하기 | 예쁜 3D 시각화만으로 물리 센서의 정확성이나 학습 효과를 주장하기 |
| Knowledge Organizer | [Obsidian](https://obsidian.md/help/data-storage), [Capacities](https://capacities.io/product) | 원본 데이터 소유권, 연결된 지식, 외부 변경 감지, 파일 기반 이동 가능성 | 사용자의 기존 Vault를 독자 포맷에 가두거나 자동 수정으로 원본을 위험하게 만들기 |
| 모름도 괜찮아 | [Reflection](https://www.reflection.app/feature/depth-ai-companion) | 한 줄 답에서 후속 질문으로 깊이를 더하고, 과거 패턴을 현재 맥락과 연결 | 질문에 답하지 못하는 사용자를 더 많은 질문으로 압박하거나 AI 해석을 사용자 사실로 저장하기 |
| 찍으면 일기 | [Day One](https://dayoneapp.com/) | 사진 외에도 검색·기억 회상·내보내기·백업·암호화를 일기 경험의 일부로 설계 | Drive 연동만으로 백업과 복구가 완성됐다고 간주하기 |
| 두뇌 탐험 | [Lumosity 연구 사례](https://pubmed.ncbi.nlm.nih.gov/28694338/) | 게임 자체의 재미와 과제별 연습 성과를 측정 | 특정 뇌 부위 훈련이 일반 지능·치매 예방으로 전이된다는 근거 없는 주장 |
| 여우와 잊힌 글자 | [TUNIC 힌트 설계 사례](https://gameinformer.com/tips-tricks/2022/03/17/tunic-spoiler-free-tips-and-tricks), [Animal Well](https://www.animalwell.net/) | 지식을 얻고, 기록하고, 다른 장소에서 재해석하는 퍼즐. 정답 대신 단계형 힌트 | 단서가 불충분한데 플레이어가 알아내지 못했다고 탓하는 설계 |

### 비교에서 드러난 공통 기준

1. **핵심 행동까지 짧아야 한다.** MyStudyLife와 TickTick은 일정과 할 일을 실제 하루의 흐름으로 연결한다. 커리큘럼 루틴도 설정 화면보다 오늘의 다음 행동에 먼저 도달해야 한다.
2. **기능보다 제어권이 중요하다.** BuzzKill은 규칙·시간·중복 억제를 사용자가 정한다. 뾱알림은 권한 철회와 일시 중지까지 제품의 정상 흐름으로 다뤄야 한다.
3. **데이터 신뢰는 기능이다.** Obsidian과 Day One은 사용자가 데이터의 위치·백업·내보내기를 이해할 수 있게 한다. 로컬 저장, Drive 저장, 서버 저장을 섞어 말하지 않는다.
4. **탐험 게임은 공정한 정보가 핵심이다.** TUNIC과 Animal Well의 강점은 관찰과 기록이 다음 문제를 푸는 지식으로 전환되는 데 있다. 여우와 잊힌 글자도 막힘을 단순 난이도 문제가 아니라 단서 전달 문제로 검증해야 한다.
5. **교육적 효능은 따로 입증해야 한다.** GeoGebra와 Origami Simulator는 조작 가능한 모델을 제공한다. 두뇌 탐험의 점수 향상이나 Smart Math Paper의 시각화가 곧 개념 이해 향상이라는 뜻은 아니다.

## 이번 작업의 범위

- 11개 저장소 각각의 기본 브랜치에서 새 작업 브랜치 `work/dec29-release-audit`를 만들었다.
- 각 저장소에 `docs/RELEASE_AUDIT_2026-12-29.md`를 추가했다.
- 각 저장소에 감사 PR을 열었다. 기본 브랜치에 직접 푸시하거나 병합하지 않았다.
- 포트폴리오 PR에는 이 매트릭스와 README 상태 업데이트를 포함했다.
- 이전 `work/release-hardening` 브랜치는 기본 브랜치와 분기된 저장소가 있어 이번 작업의 기반으로 재사용하지 않았다.

## 남은 출시 게이트

1. 모든 감사 PR의 새 CI 실행이 끝나고 성공하는지 확인한다.
2. 모름도 괜찮아 Android ANR 진단 PR #14의 재실행 결과를 확인한다. 진단용 PR #15와 별개다.
3. 실제 기기·실제 계정·실제 현장·실제 물리 센서가 필요한 검증은 자동 CI로 대체하지 않는다.
4. 개인정보, 법률 분류, 심리/인지 효능, 사용자 파일럿은 해당 분야의 별도 검토와 증거가 필요하다.

## 판단 원칙

기능이 구현되어 있다는 사실, 자동 테스트가 통과했다는 사실, 실제 사용 환경에서 검증되었다는 사실을 서로 다른 상태로 취급한다. 증거가 없는 항목은 완료로 표시하지 않는다.
