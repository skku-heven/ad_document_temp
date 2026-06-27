# Coordinate and Unit Conventions

## 단위

| 물리량 | 단위 |
|---|---|
| distance | meter |
| velocity | m/s |
| acceleration | m/s² |
| angle | radian in code, degree only in UI/config comments |
| angular velocity | rad/s |
| time | ROS time, seconds |

코드 내부는 radian을 기본으로 사용한다. MORAI UI, sensor JSON, 규정 문서의 degree 값은 load 단계에서 변환한다.

## MORAI map coordinate

MORAI의 map 기준 ground truth는 ENU 좌표계를 사용한다.

| Axis | 의미 |
|---|---|
| +X | East |
| +Y | North |
| +Z | Up |

Heading은 East가 0 deg이고, counter-clockwise가 양의 방향이다.

## Vehicle-relative sensor position

MORAI sensor position은 차량 기준 상대 위치로 관리한다. 차량 기준 원점은 rear wheel axle 중심으로 본다.

| Axis | 의미 |
|---|---|
| +X | 차량 진행 방향 기준 전방 |
| +Y | 좌측 |
| +Z | 상방 |

sensor JSON의 roll, pitch, yaw는 실제 장착 의도와 함께 표로 관리한다.

## GPS

| 항목 | 기준 |
|---|---|
| 좌표계 | UTM52N WGS84 |
| EPSG | 32652 |
| 단위 | meter |

GPS 좌표를 map/local 좌표로 변환하는 코드는 변환 source와 datum을 명시한다.

## IMU

IMU message는 다음 convention으로 해석한다.

| 항목 | 기준 |
|---|---|
| linear acceleration X | forward positive |
| linear acceleration Y | left positive |
| linear acceleration Z | up positive |
| angular velocity | roll/pitch/yaw 축 기준 |
| orientation | quaternion x/y/z/w |

IMU yaw를 vehicle heading으로 바로 쓰지 않는다. sensor mounting pose와 coordinate transform을 거친다.

## Velodyne LiDAR

MORAI Velodyne LiDAR 자체 좌표와 ROS Velodyne driver 출력 좌표는 다르다.

| 구분 | Forward | Left/Right | Up |
|---|---|---|---|
| MORAI Velodyne raw | +Y | +X right | +Z |
| ROS Velodyne driver | +X | +Y left | +Z |

ROS algorithm은 REP-103 convention을 기준으로 작성한다. raw UDP를 직접 처리할 때는 변환을 명시한다.

## Frame naming

| Frame | 의미 |
|---|---|
| `map` | MORAI map/world 기준 |
| `odom` | local odometry 기준 |
| `base_link` | vehicle body 기준 |
| `gps_link` | GPS mounting frame |
| `imu_link` | IMU mounting frame |
| `lidar_front` | front LiDAR frame |
| `camera_front` | front camera frame |

frame 이름은 sensor JSON의 frameID와 1:1로 맞추거나, bridge node에서 명시적으로 변환한다.

