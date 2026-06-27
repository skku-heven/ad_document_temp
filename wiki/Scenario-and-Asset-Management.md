# Scenario and Asset Management

## 관리 대상

| 대상 | 예시 | 관리 기준 |
|---|---|---|
| Scenario | mission `.json`, `.xosc` | 원본 보존, 수정본 version 관리 |
| Sensor setting | MORAI sensor `.json` | 제출 후보 checksum |
| Launch/config | ROS launch, YAML | branch와 PR review |
| Rosbag | sensor/control replay | 실험 결과 evidence |
| Log | topic rate, CPU/GPU, error log | Issue/PR에 연결 |
| Screenshot | sensor placement, MORAI UI | 규정 확인 evidence |

## 디렉터리 convention

실제 코드 저장소 생성 후 다음 구조를 기본으로 사용한다.

```text
competition/
  morai/
    sensor/
    scenario/
    launch/
    maps/
  logs/
    env/
    runs/
    judge/
  bags/
    raw/
    curated/
```

대용량 rosbag과 map asset은 Git LFS 또는 외부 storage 정책을 따로 정한다.

## 파일명

```text
<track>_<map>_<purpose>_v<NNN>.<ext>
ad_kcity2025_sensor_baseline_v001.json
ad_kcity2025_autonomous_mission_practice_v003.bag
ad_kcity2025_operator_dryrun_2026-09-20.log
```

파일명만 보고 대회 부문, map, 목적, version을 알 수 있어야 한다.

## Sensor JSON 변경 절차

1. 변경 목적을 Issue에 기록한다.
2. 기존 JSON을 복사해 version을 올린다.
3. MORAI UI에서 load/save round trip을 확인한다.
4. 변경된 sensor pose, topic, rate를 표로 정리한다.
5. 관련 code config를 같은 PR에 포함한다.
6. `rostopic hz`와 screenshot을 첨부한다.

## Scenario 변경 절차

- 주최 측이 제공한 scenario는 원본으로 보관한다.
- 연습용 scenario는 별도 prefix를 사용한다.
- 공개 미션이 아닌 과거 자료의 미션 조건은 현재 요구사항으로 승격하지 않는다.
- scenario runner, rosbag replay를 사용할 경우 tool version을 기록한다.

## Rosbag 기준

rosbag은 "성공 기록"보다 "원인 분석 가능한 기록"을 우선한다.

필수 topic 후보:

```text
/gps
/Imu
/lidar3D
/image_jpeg/compressed
/tf
/tf_static
/Ctrl_cmd
/vehicle_status
```

실제 topic 이름은 sensor JSON과 bridge 설정에 맞춘다.

## 제출 후보 고정

제출 후보는 다음 정보를 한 번에 고정한다.

- git commit
- sensor JSON checksum
- launch/config checksum
- 실행 명령
- OS/ROS version
- MORAI version/license
- 마지막 dry-run 결과

