# Testing and Verification

## 테스트 레벨

| Level | 목적 | 예시 |
|---|---|---|
| L0 Static | 코드와 설정의 명백한 오류 제거 | lint, type check, YAML/JSON validation |
| L1 Node | node 단위 동작 확인 | parser, controller, transform unit test |
| L2 Replay | rosbag 기반 재현성 확인 | sensor replay, control dry-run |
| L3 Simulator | MORAI에서 closed-loop 확인 | lane following, obstacle, mission segment |
| L4 Competition Dry-run | 대회 절차 기준 확인 | PC 제출 절차, network/judge check |

MORAI license를 받기 전에는 L0~L2를 최대한 채운다. License 이후 L3~L4를 빠르게 반복한다.

## 제출 후보 gate

| Gate | 통과 기준 |
|---|---|
| Environment | Ubuntu 20.04, ROS1 Noetic, GPU driver, MORAI 실행 확인 |
| Network | sensor topic과 command path 연결 확인 |
| Sensor | GPS/IMU/LiDAR/Camera 수신, topic rate 기록 |
| Control | `/Ctrl_cmd` longi type 1, steering/accel/brake command 확인 |
| Scenario | scenario JSON load, sensor JSON load, map 확인 |
| Operator | 문서화된 절차로 1회 이상 실행 성공 |
| Freeze | commit, config, checksum, log 고정 |

## Topic rate check

```bash
rostopic hz /gps
rostopic hz /Imu
rostopic hz /lidar3D
rostopic hz /image_jpeg/compressed
```

rate는 평균만 보지 않는다. drop, burst, stale timestamp를 함께 기록한다.

## Control safety check

- command timeout 시 throttle/brake policy 확인
- steering limit 적용 확인
- accel/brake 동시 명령 방지
- stale vehicle status 처리
- ExternalCtrl 전환 전후 command publish 상태 확인

## Rosbag replay

Replay는 regression test로 사용한다.

- bug가 발생한 run은 rosbag과 config를 같이 저장한다.
- 수정 PR에는 수정 전/후 replay 결과를 첨부한다.
- sensor frame이나 topic 이름이 바뀌면 기존 rosbag 재생 가능 여부를 확인한다.

## 대회 직전 checklist

- 제출 PC 부팅 후 자동 시간 동기화 확인
- network adapter 이름 확인
- MORAI license login 또는 offline 상태 확인
- sensor JSON checksum 확인
- launch command 확인
- judge/practice network 연결 확인
- HDMI 출력 포트와 젠더 확인
- operator 절차 rehearsal

