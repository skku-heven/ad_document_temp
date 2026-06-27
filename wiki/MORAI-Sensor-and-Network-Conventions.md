# MORAI Sensor and Network Conventions

## 기본 원칙

1. 규정에서 허용한 센서와 네트워크만 사용한다.
2. sensor JSON이 source of truth다.
3. topic name, frame ID, coordinate transform은 코드에 하드코딩하지 않고 config로 관리한다.
4. sensor rate와 algorithm rate는 분리해서 측정한다.
5. 대회 제출 후보는 sensor JSON checksum을 남긴다.

## 센서 구성

| 센서 | 수량 | 기본 topic | frame 예시 | 확인 명령 |
|---|---:|---|---|---|
| GPS | 최대 1 | `/gps` | `GPS-1` | `rostopic echo /gps` |
| IMU | 최대 1 | `/Imu` | `IMU-1` | `rostopic echo /Imu` |
| 3D LiDAR | 최대 2 | `/lidar3D` | `Lidar3D-1` | `rostopic hz /lidar3D` |
| Camera | 미션별 공지 | `/image_jpeg/compressed` | `Camera-1` | `rostopic hz /image_jpeg/compressed` |

기본 topic은 MORAI 공식 문서 기준이다. 대회 sensor JSON에서 topic을 변경하면 code config와 wiki를 같이 갱신한다.

## 3D LiDAR

- 허용 모델은 VLP16, HDL32이다.
- ROS 통신을 사용할 경우 ROS-Velodyne driver를 설치하고 launch 파일을 사용한다.
- MORAI의 Rotation Rate와 Velodyne driver RPM 설정을 맞춘다.
- 공식 문서 기준 RPM은 `Rotation Rate * 60`으로 계산한다.

```bash
sudo apt install ros-noetic-velodyne
roslaunch velodyne_pointcloud VLP16_points.launch
```

모델별 launch 파일은 실제 사용 모델에 맞춘다.

## Camera

- 해상도와 frame rate는 자유지만 PC 성능과 judge 동작을 함께 고려한다.
- Camera pitch는 ±30 deg 이내로 유지한다.
- default compressed image topic은 `/image_jpeg/compressed`이다.
- image pipeline은 compressed/raw 변환 비용을 측정한 뒤 선택한다.

## GPS와 IMU

- GPS는 MORAI 기준 UTM52N WGS84 좌표를 사용한다.
- IMU orientation은 quaternion으로 처리한다.
- heading, yaw, vehicle frame 변환은 [[Coordinate-and-Unit-Conventions]]를 따른다.
- GPS blackout 또는 음영 구간이 미션에 포함될 수 있으므로 localization은 GPS 단독 의존을 피한다.

## Control command

| 항목 | 기준 |
|---|---|
| 명령 | Ego Ctrl Cmd |
| 제어 | longitudinal + lateral |
| 위치 | `Network Settings > Ego-0 > Cmd Control` |
| `/Ctrl_cmd` | `longi type 1` |
| longitudinal | accel, brake |
| mode | `AV-ExternalCtrl` |

제어 node는 다음 상태를 log로 남긴다.

- current mode
- command timestamp
- steering command
- accel command
- brake command
- vehicle status timestamp
- dropped/stale message count

## Network convention

| 종류 | 사용 기준 |
|---|---|
| UDP | command, collision, competition vehicle status 기본 경로 |
| ROS | sensor topic, algorithm integration |
| rosbridge | 대회 환경에서 필요할 경우 실행, optional |

IP와 port는 코드에 직접 박지 않는다. 설정 파일 예시는 다음 구조를 사용한다.

```yaml
morai:
  host: 192.168.0.0
  rosbridge_port: 9090
  ego:
    command_mode: external_ctrl
topics:
  gps: /gps
  imu: /Imu
  lidar3d: /lidar3D
  camera_front: /image_jpeg/compressed
```

## Sensor JSON naming

```text
sensor/
  ad_kcity_2025_baseline_v001.json
  ad_kcity_2025_lidar2_camera2_v002.json
```

파일명에는 부문, map, 목적, version을 넣는다. 제출 후보는 `competition-candidate` tag와 checksum을 남긴다.

