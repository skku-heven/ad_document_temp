# AI/SW 자율주행 운영 기준

## 기본 정보

| 항목 | 기준 |
|---|---|
| 대회 부문 | 대학생 AI·S/W 모빌리티 경진대회 AI융합자율주행 부문 |
| 대상 프로젝트 | 실제 코드 저장소 생성 후 연결 |
| 실행 환경 | MORAI SIM, Ubuntu 20.04, ROS1 Noetic |
| 대회 맵 | `R-KR_PG_K-City_2025` |
| 차량 모델 | `2023_Hyundai_ioniq5` |
| 평가 구조 | 자율주행미션 70%(700점), AI미션 30%(300점) |

## 운영 원칙

1. 규정 제약을 먼저 고정하고, 구현은 그 제약 안에서 선택한다.
2. 센서, 네트워크, 제어, 좌표계는 팀 공통 convention으로 유지한다.
3. GitHub Issue는 작업 단위, Project는 우선순위와 상태, PR은 검증 단위로 사용한다.
4. 대회 당일 PC 제출 이후 코드는 수정할 수 없으므로 실행 재현성과 환경 점검을 개발 기준에 포함한다.
5. 2025년 자료와 MORAI context는 참고 정보로만 사용하고, 2026년 규정과 공식 MORAI 문서가 우선한다.

## 처음 합류한 사람이 읽을 순서

1. [[Rules-and-Constraints]]
2. [[Team-Workflow]]
3. [[MORAI-Environment]]
4. [[MORAI-Sensor-and-Network-Conventions]]
5. [[Coordinate-and-Unit-Conventions]]
6. [[Testing-and-Verification]]
7. [[Code-Conventions]]
8. [[Branching-and-Releases]]

## 문서 맵

| 문서 | 목적 |
|---|---|
| [[Rules-and-Constraints]] | 대회 일정, 실행 환경, 배점, 센서/네트워크 제한 |
| [[Team-Workflow]] | 팀장, 파트장, 작업자, 리뷰어가 같은 방식으로 일하기 위한 절차 |
| [[Planning-and-Priorities]] | GitHub Project 상태와 Priority field 운용 기준 |
| [[Requirements]] | 요구사항을 가볍게 관리하는 방식과 예시 |
| [[SRR-Outline]] | 요구사항 검토 회의에서 확인할 항목 |
| [[MORAI-Environment]] | MORAI SIM 실행 환경, 버전, PC 제출 리스크 |
| [[MORAI-Sensor-and-Network-Conventions]] | 센서 배치, topic, UDP/ROS, 제어 명령 convention |
| [[Coordinate-and-Unit-Conventions]] | MORAI/ROS 좌표계, 단위, heading 기준 |
| [[Scenario-and-Asset-Management]] | 시나리오, 센서 JSON, rosbag, 실행 산출물 관리 |
| [[MORAI-Context-Notes]] | MORAI 관련 보유 context에서 반영할 기준 |
| [[Testing-and-Verification]] | 라이선스 확보 전후 테스트 게이트 |
| [[Code-Conventions]] | Python, C++, ROS, Markdown, commit 기준 |
| [[Branching-and-Releases]] | branch, PR, release 흐름 |
| [[External-References]] | 원문 규정과 공식 문서 링크 |

## 현재 가장 중요한 리스크

| 리스크 | 관리 기준 |
|---|---|
| PC 제출 후 코드 수정 불가 | 실행 스크립트, launch 파일, 환경 변수, 네트워크 설정을 사전 점검 목록에 포함 |
| 네트워크/센서 지연 | rosbag 기록, topic rate 측정, CPU/GPU 사용률 기록 |
| MORAI 버전 차이 | 공식 release notes 변경점을 convention에 반영 |
| 센서 JSON 불일치 | 센서 설정 파일을 버전 관리하고 대회 제출본을 tag로 고정 |
| 좌표계 혼동 | MORAI ENU, GPS UTM, LiDAR/ROS frame 변환을 문서와 코드에서 동일하게 사용 |

