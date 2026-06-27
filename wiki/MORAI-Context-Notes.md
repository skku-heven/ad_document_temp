# MORAI Context Notes

## 적용 범위

MORAI 관련 보유 context는 AI/SW 자율주행 부문에서만 사용한다. 자작자율차 부문은 MORAI를 운영 기준으로 사용하지 않는다.

## 장비 context

현재 사용할 수 있는 고성능 데스크톱 후보:

| CPU/GPU | RAM | 용도 |
|---|---:|---|
| i9 14세대 K + RTX 4070 | 32GB | 대회 실행 후보, 고부하 sensor 구성 검증 |
| i9 14세대 K + RTX 3070 | 32GB | 대체 실행 후보, 성능 비교 |

두 PC 모두 Ubuntu 20.04 / ROS1 Noetic / MORAI 실행 경로를 같은 방식으로 맞춘다.

## 참고 repository

| Repository | 용도 |
|---|---|
| `MORAI-Autonomous/MORAI-ROS_morai_msgs` | MORAI ROS message 확인 |
| `MORAI-Autonomous/MORAI-NetworkModule` | UDP/network module 참고 |
| `MORAI-Autonomous` | 공식 예제와 integration 참고 |
| `MORAI-EDU` | 학습용 예제 참고 |

외부 예제 코드는 구조 학습에 사용한다. 제출 코드에는 그대로 복사하지 않고 팀 설계와 review 이력을 남긴다.

## 과거 대회 context 사용 기준

2025년 simulator 부문 자료에는 다음 내용이 포함되어 있다.

- Ubuntu 20.04 / ROS1 Noetic
- 데스크톱 PC 제출
- Server PC, Client PC, Participant PC network 구성
- sensor JSON, scenario JSON, judge Unity program
- `ExternalCtrl` 전환
- `/Ctrl_cmd` longi type 1 accel/brake
- GPS, IMU, Camera, 3D LiDAR network 사용
- `R-KR_PG_K-City_2025` map

이 항목들은 2026년 규정과 일치하는 경우에만 요구사항으로 사용한다. 과거 자료의 AI mission sensor 제한이나 세부 미션 내용은 2026년 공지 전까지 확정 요구사항으로 보지 않는다.

## 문서 반영 기준

- 규정과 일치하는 내용은 [[Rules-and-Constraints]]에 반영한다.
- MORAI 공식 문서와 일치하는 내용은 [[MORAI-Environment]] 또는 [[MORAI-Sensor-and-Network-Conventions]]에 반영한다.
- 실험으로 확인한 내용은 [[Testing-and-Verification]]와 Issue에 반영한다.
- 출처가 과거 context뿐인 내용은 현재 요구사항으로 승격하지 않는다.

