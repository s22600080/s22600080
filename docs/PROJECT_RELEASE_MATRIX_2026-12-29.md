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

## 이번 작업의 범위

- 11개 저장소 각각의 기본 브랜치에서 새 작업 브랜치 `work/dec29-release-audit`를 만들었다.
- 각 저장소에 `docs/RELEASE_AUDIT_2026-12-29.md`를 추가했다.
- 각 저장소에 감사 PR을 열었다. 기본 브랜치에 직접 푸시하거나 병합하지 않았다.
- 이전 `work/release-hardening` 브랜치는 기본 브랜치와 분기된 저장소가 있어 이번 작업의 기반으로 재사용하지 않았다.

## 남은 출시 게이트

1. 모든 감사 PR의 새 CI 실행이 끝나고 성공하는지 확인한다.
2. 모름도 괜찮아 Android ANR 진단 PR #14의 재실행 결과를 확인한다. 진단용 PR #15와 별개다.
3. 실제 기기·실제 계정·실제 현장·실제 물리 센서가 필요한 검증은 자동 CI로 대체하지 않는다.
4. 개인정보, 법률 분류, 심리/인지 효능, 사용자 파일럿은 해당 분야의 별도 검토와 증거가 필요하다.

## 판단 원칙

기능이 구현되어 있다는 사실, 자동 테스트가 통과했다는 사실, 실제 사용 환경에서 검증되었다는 사실을 서로 다른 상태로 취급한다. 증거가 없는 항목은 완료로 표시하지 않는다.
