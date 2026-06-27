# Planning and Priorities

## Project Priority field

Priority는 "중요해 보이는 정도"가 아니라 "지금 처리하지 않으면 전체 일정이나 대회 점수에 미치는 영향"으로 정한다.

| Priority | 기준 | 예시 |
|---|---|---|
| P0 | 대회 참가, 실행, 안전, 규정 준수를 막는 항목 | PC 제출 실행 불가, `/Ctrl_cmd` 미동작, 센서 JSON load 실패 |
| P1 | 점수에 직접 영향을 주거나 핵심 경로를 막는 항목 | localization 불안정, LiDAR topic 지연, controller 발산 |
| P2 | 성능, 품질, 유지보수를 개선하는 항목 | 로그 개선, parameter tuning, test coverage 보강 |
| P3 | 있으면 좋지만 일정 리스크가 낮은 항목 | 문서 polish, 개발 편의 script, minor cleanup |

Priority field는 Project board의 단일 기준으로 유지한다. label과 milestone은 보조 정보로만 사용한다.

## Issue 분류

| 분류 | 의미 |
|---|---|
| `rule` | 규정 해석, 대회 공지 반영 |
| `infra` | PC, ROS, MORAI, CI, launch, script |
| `perception` | camera, LiDAR, object/lane perception |
| `localization` | GPS, IMU, map, pose estimation |
| `planning` | route, behavior, mission logic |
| `control` | steering, accel, brake, safety limit |
| `test` | replay, rosbag, scenario, validation |
| `docs` | wiki, README, onboarding |

GitHub native Issue Type은 도입 전까지 필수로 사용하지 않는다. 하나의 Issue에 한 가지 대표 분류만 필요하면 Issue Type, 여러 관점의 태그가 필요하면 label이 더 적합하다.

## Milestone

| Milestone | 완료 기준 |
|---|---|
| Environment Ready | 대회 PC 기준 ROS/MORAI/네트워크 실행 경로 확인 |
| Sensor Baseline | GPS, IMU, LiDAR, Camera 수신과 rate 확인 |
| Control Baseline | ExternalCtrl 입력으로 안정적인 주행 가능 |
| Mission Baseline | 공개된 미션 요구사항에 대한 최소 완주 경로 확보 |
| Freeze Candidate | 제출 가능한 branch, sensor JSON, launch, script 고정 |
| Competition Build | 제출 PC에서 최종 dry-run 완료 |

마일스톤은 일정이 아니라 "통과해야 하는 상태"로 관리한다.

## Ready로 올리기 전 확인

- 규정상 허용되는 작업인가
- 필요한 입력 파일이나 계정 권한이 있는가
- 완료 조건이 관찰 가능한가
- 테스트 방법이 있는가
- 다른 Issue에 막혀 있지 않은가

## Done 기준

Issue는 코드가 merge되었다는 이유만으로 Done이 아니다. 다음 중 해당되는 항목이 끝나야 Done이다.

- PR merge 또는 문서 반영
- 실행 결과, test log, screenshot, rosbag 중 필요한 증거 첨부
- 변경된 convention이 wiki에 반영
- 후속 리스크가 새 Issue로 분리

