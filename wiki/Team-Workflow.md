# Team Workflow

## 역할

| 역할 | 책임 |
|---|---|
| Team Lead | 일정, 우선순위, 규정 해석, 최종 merge 판단 |
| Part Owner | perception, planning, control, infra, testing 등 파트별 설계와 리뷰 |
| Task Owner | Issue 단위 구현, 테스트 결과, PR 설명 책임 |
| Reviewer | 코드 품질, 요구사항 충족, 실행 재현성 확인 |
| Operator | 대회 당일 PC 실행 절차와 네트워크 확인 |

한 사람이 여러 역할을 맡을 수 있다. 다만 PR 작성자와 최종 승인자는 가능한 분리한다.

## 작업 흐름

```
Idea / Rule / Bug
        ↓
Issue 작성
        ↓
Backlog
        ↓
Ready
        ↓
In progress
        ↓
Draft PR
        ↓
Ready for review
        ↓
CI / review / 실행 결과 확인
        ↓
Merge
        ↓
Done
```

## Issue 작성 기준

Issue는 작업을 맡길 수 있는 크기로 작성한다. 한 Issue에는 하나의 명확한 결과물이 있어야 한다.

좋은 Issue의 조건:

- 목적이 한 문장으로 설명된다.
- 완료 조건이 체크리스트로 보인다.
- 관련 규정, 요구사항, sensor/topic, branch가 연결된다.
- 검증 방법이 있다.
- 막히는 조건과 필요한 입력이 분리되어 있다.

## Project 상태

| 상태 | 의미 |
|---|---|
| Backlog | 할 수는 있지만 아직 팀장이 시작 승인하지 않은 작업 |
| Ready | 지금 시작해도 되는 작업 |
| In progress | 담당자가 작업 중인 작업 |
| In review | PR 또는 결과물이 검토 중인 작업 |
| Done | merge, 문서 반영, 테스트 증거까지 끝난 작업 |

팀원은 `Ready` 상태의 Issue만 잡는다. `Backlog`에 있는 작업은 규정 해석, 의존성, 우선순위가 아직 확정되지 않았을 수 있다.

## PR 기준

- PR은 기본적으로 draft로 시작한다.
- PR 본문에는 관련 Issue, 변경 요약, 테스트 결과, 남은 리스크를 적는다.
- `dev`에 직접 commit하지 않는다.
- 작은 수정도 대회 실행 경로에 영향을 주면 PR로 남긴다.
- 센서 설정, launch, 네트워크 값 변경은 코드 변경과 같은 수준으로 리뷰한다.

## 리뷰 기준

Reviewer는 다음을 본다.

- 규정 위반 가능성이 없는가
- MORAI topic, 좌표계, 단위가 convention과 일치하는가
- 실행 방법이 README, launch, script 중 하나에 남아 있는가
- 실패했을 때 원인을 좁힐 로그가 남는가
- 같은 결과를 다른 PC에서 재현할 수 있는가

## 회의와 기록

| 상황 | 기록 위치 |
|---|---|
| 규정 해석 결정 | [[Requirements]] 또는 관련 Issue |
| 센서 배치 변경 | [[MORAI-Sensor-and-Network-Conventions]]와 sensor JSON |
| 주행 실패 원인 | Issue comment 또는 test log |
| 대회 운영 절차 변경 | [[MORAI-Environment]] 또는 [[Testing-and-Verification]] |
| 우선순위 변경 | GitHub Project Priority field |

결정은 채팅에만 두지 않는다. 결정 후 24시간 안에 Issue, PR, Wiki 중 하나에 반영한다.

## 신규 합류 체크리스트

- GitHub 계정과 repo 권한 확인
- Ubuntu 20.04 / ROS1 Noetic 환경 확인
- 기본 branch와 PR 흐름 확인
- MORAI 공식 문서와 센서 convention 확인
- `/Ctrl_cmd`, GPS, IMU, LiDAR, Camera topic 확인
- 로컬에서 최소 하나의 launch/test 실행

