# MORAI Environment

## 실행 기준

| 항목 | 기준 |
|---|---|
| OS | Ubuntu 20.04 |
| ROS | ROS1 Noetic |
| Simulator | 공식 K-City Competition License |
| Map | `R-KR_PG_K-City_2025` |
| Vehicle | `2023_Hyundai_ioniq5` |
| Judge | Unity 기반 판정 프로그램, ROS1 통신 |

MORAI license와 대회용 judge program을 받기 전에는 실행 경로를 stub, rosbag, 공식 예제, local simulator 가능 범위 안에서 준비한다.

## 대회 네트워크 구조

```text
Server PC
  - simulator dynamics
  - multiplayer control
        │ Ethernet
Client PC
  - simulator client
  - judge program
        │ Ethernet
Participant PC
  - autonomous driving algorithm
  - rosbridge optional
```

대회 환경에서는 화면 송출, judge, network traffic으로 PC 부하가 커질 수 있다. 개발 PC에서 정상 동작한 알고리즘도 제출 PC에서 topic rate가 떨어질 수 있으므로 rate 측정을 기본 테스트에 포함한다.

## PC 제출 리스크

PC 제출 이후에는 코드 수정이 불가능하다. 따라서 제출 후보는 다음을 만족해야 한다.

- 모든 launch/script가 절대 경로에 의존하지 않는다.
- 필요한 environment variable이 문서화되어 있다.
- sensor JSON, scenario JSON load 절차가 분리되어 있다.
- network IP/port 변경이 코드 수정 없이 가능하다.
- operator가 실행할 명령은 3개 이하로 정리한다.
- 실패 시 확인할 log 위치가 고정되어 있다.

## MORAI 24.R2 기준 변경점

공식 release notes 기준으로 다음 변경점은 convention에 반영한다.

| 영역 | 반영 기준 |
|---|---|
| 제어 모드 명칭 | `Manual Keyboard`, `Manual GameWheel`, `AV-MORAI Built-In`, `AV-ExternalCtrl` 명칭 사용 |
| `ctrl_cmd` steering | 이전 버전과 sign mismatch 이슈가 있었으므로 버전별 검증 run을 남김 |
| 3D LiDAR ROS timestamp | timestamp 관련 hotfix가 있으므로 rosbag replay에서 시간 기준 확인 |
| 3D LiDAR rotation rate | 변경 후 crash hotfix가 있으므로 rate 변경은 별도 테스트 |
| IMU placement | crash 이후 IMU location 관련 hotfix가 있으므로 sensor pose 변경 후 IMU frame 확인 |
| Occupancy Grid | `Cell Size`, `Number of cells per row/column` 용어 사용 |

## 로컬 확인 명령

```bash
lsb_release -a
rosversion -d
roscore
rostopic list
rostopic hz /gps
rostopic hz /Imu
rostopic hz /lidar3D
rostopic hz /image_jpeg/compressed
```

대회 실행 PC에서는 명령 결과를 `logs/env/<YYYY-MM-DD>/`에 저장한다.

## License 수령 후 확인할 것

- K-City Competition License 실행 여부
- 대회 map load 여부
- sensor JSON save/load round trip
- Server/Client/Participant 구조의 network latency
- practice judge program network check
- `ExternalCtrl` 전환 시 control node 동작
- PC 제출 절차 dry-run

