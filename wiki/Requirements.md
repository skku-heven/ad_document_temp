# Requirements

## 요구사항을 관리하는 이유

대회 프로젝트의 어려움은 알고리즘 자체보다 "규정, 센서, 네트워크, 실행 환경, 테스트 조건이 동시에 바뀐다"는 점에 있다. 요구사항을 가볍게 관리하면 다음 문제가 줄어든다.

- 누가 어떤 규정을 기준으로 구현했는지 불명확한 상황
- 센서 JSON과 코드의 topic/frame 가정이 어긋나는 상황
- 대회 당일 PC에서는 되지 않는 실행 경로
- 같은 버그를 perception, control, infra가 서로 다른 문제로 보는 상황
- 미션 공개 후 우선순위를 다시 잡지 못하는 상황

모든 문장을 번호로 만들 필요는 없다. 번호는 규정 준수, 인터페이스, 테스트, 대회 실행에 직접 연결되는 항목에만 붙인다.

## 요구사항 ID

| Prefix | 범위 |
|---|---|
| `AD-RULE` | 대회 규정에서 직접 온 제약 |
| `AD-ENV` | OS, ROS, MORAI, PC, network 환경 |
| `AD-SENS` | 센서 구성, 배치, topic, frame |
| `AD-CTRL` | 제어 명령, vehicle status, safety limit |
| `AD-DATA` | scenario, sensor JSON, rosbag, log |
| `AD-TEST` | 검증 방법과 통과 기준 |

예시: `AD-SENS-003`, `AD-CTRL-001`.

## Requirement Card

```markdown
### AD-SENS-001: GPS 수신 기준

- Source: 2026 AI융합자율주행 규정 2.5
- Statement: 차량은 GPS 센서를 최대 1대만 사용한다.
- Rationale: 규정에서 허용한 센서 수량을 초과하지 않기 위함.
- Verification: sensor JSON review, MORAI sensor active list 확인, `/gps` topic 수신 확인.
- Owner: localization
- Status: Draft / Approved / Implemented / Verified
- Linked Issues: #...
```

## 초기 요구사항 목록

| ID | Statement | Verification |
|---|---|---|
| AD-ENV-001 | 대회 실행 PC는 Ubuntu 20.04와 ROS1 Noetic을 사용한다. | `lsb_release -a`, `rosversion -d` |
| AD-ENV-002 | 대회 실행 경로는 가상머신 의존성을 갖지 않는다. | 제출 PC dry-run |
| AD-ENV-003 | 자율주행 알고리즘, `rosbridge`, sensor/network 연결을 한 절차에서 재현한다. | operator checklist |
| AD-SENS-001 | GPS는 최대 1대만 사용한다. | sensor JSON review |
| AD-SENS-002 | IMU는 최대 1대만 사용한다. | sensor JSON review |
| AD-SENS-003 | 3D LiDAR는 최대 2대, VLP16 또는 HDL32만 사용한다. | sensor JSON review |
| AD-SENS-004 | Camera pitch는 ±30 deg 이내로 설정한다. | sensor JSON review |
| AD-SENS-005 | 센서는 차량 외부 body 기준 0.4 m 이내에 설치한다. | sensor JSON + screenshot |
| AD-CTRL-001 | `/Ctrl_cmd` 제어는 `longi type 1`의 accel/brake 방식을 사용한다. | command packet/topic test |
| AD-CTRL-002 | 대회 주행 시작은 Server PC의 `ExternalCtrl` 전환을 기준으로 한다. | practice judge run |
| AD-DATA-001 | 제출 sensor JSON은 version tag로 고정한다. | git tag + checksum |
| AD-DATA-002 | 모든 실험 run은 launch config, git commit, 주요 topic rate를 남긴다. | test log review |
| AD-TEST-001 | 제출 후보는 네트워크 연결 확인 프로그램에서 통과해야 한다. | practice judge result |

## 변경 관리

요구사항이 바뀌면 다음 순서로 처리한다.

1. 변경 이유와 source를 Issue에 기록한다.
2. 영향받는 코드, sensor JSON, launch, test를 나열한다.
3. Priority를 다시 정한다.
4. PR 또는 wiki 변경으로 반영한다.
5. 기존 요구사항이 폐기되면 `Deprecated`로 표시하고 삭제하지 않는다.

