# SRR Outline

SRR은 요구사항을 완성된 문서로 포장하는 회의가 아니라, 팀이 같은 제약을 보고 같은 구현 방향으로 가는지 확인하는 절차다.

## 1. Scope

- 대상 대회 부문
- 대상 코드 저장소와 branch
- 검토 대상 milestone
- 검토에서 제외하는 항목

## 2. Source Documents

- 2026 AI융합자율주행 부문 규정
- MORAI SIM 공식 문서
- 대회 공지
- 팀 sensor JSON, launch, 실험 로그

## 3. Competition Constraints

- 일정
- 배점
- PC 제출 조건
- OS/ROS/MORAI 조건
- 주행 기회와 판정 프로그램 조건
- 금지된 센서, 네트워크, 외부 정보

## 4. System Context

```text
MORAI Server/Client
        ↓ sensor/network
Participant PC
        ↓ ROS nodes
Perception → Localization → Planning → Control
        ↓
Ego Ctrl Cmd / Vehicle Status
```

## 5. Functional Requirements

| Area | 확인할 질문 |
|---|---|
| Perception | 허용 센서만 사용하고 topic/frame이 일관되는가 |
| Localization | GPS/IMU/map 좌표계가 명확한가 |
| Planning | 미션 공개 전후 로직을 분리했는가 |
| Control | steering, accel, brake limit이 차량 모델과 일치하는가 |
| Operator | 대회 당일 실행 절차가 사람에게 의존하지 않는가 |

## 6. Interface Requirements

- ROS topic 이름
- UDP packet 사용 여부
- `rosbridge` 사용 여부
- sensor frame ID
- `/Ctrl_cmd` command type
- log/rosbag 저장 위치

## 7. Non-functional Requirements

- topic rate
- control latency
- CPU/GPU 사용률
- restart time
- launch reproducibility
- PC 제출 후 수정 없이 실행 가능 여부

## 8. Verification Matrix

| Requirement | Test | Evidence | Owner |
|---|---|---|---|
| AD-ENV-001 | OS/ROS version check | terminal log | infra |
| AD-SENS-003 | LiDAR JSON review | sensor JSON checksum | perception |
| AD-CTRL-001 | command test | rosbag + judge connection | control |

## 9. Risks and Decisions

- 미션 공개 전까지 확정할 수 없는 항목
- MORAI license 수령 이후 검증할 항목
- PC 성능 병목 가능성
- 규정 해석이 필요한 항목
- 기술 부채로 남겨도 되는 항목

## 10. Exit Criteria

- P0 요구사항이 모두 owner를 가진다.
- 규정 기반 요구사항의 source가 연결되어 있다.
- sensor/network convention이 하나로 정리되어 있다.
- 테스트 불가능한 요구사항은 test 가능하게 다시 쪼개진다.
- 다음 milestone의 P0/P1 Issue가 Project에 반영되어 있다.

