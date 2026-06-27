# Code Conventions

## Python

- Formatter: `black`, line length 88
- Import order: standard library, third-party, ROS, project local
- Naming: module/function/variable `snake_case`, class `PascalCase`, constant `UPPER_SNAKE_CASE`
- ROS node는 `rospy.loginfo`, `rospy.logwarn`, `rospy.logerr`를 사용한다.
- 단위 변환은 helper 함수로 분리하고 test를 붙인다.

## C++

- ROS1 Noetic 기준 C++14 이상을 사용한다.
- Formatter: `clang-format`, Google style base, line length 100
- Naming: class/struct `PascalCase`, function/variable `snake_case`, member variable trailing `_`
- Header guard는 `#pragma once`를 사용한다.
- Include order: module header, C/C++ standard, third-party, ROS, project local
- ROS node는 `ROS_INFO`, `ROS_WARN`, `ROS_ERROR`를 사용한다.

## ROS

- Package name: lower `snake_case`
- Topic name: `/snake_case`
- Frame name: REP-103/105 기준
- Launch argument는 기본값과 설명을 둔다.
- Parameter는 code default보다 YAML/launch에서 관리한다.
- sensor topic과 frame은 [[MORAI-Sensor-and-Network-Conventions]]를 따른다.

## Config

- YAML key는 `snake_case`로 작성한다.
- IP, port, topic, frame, path는 code에 하드코딩하지 않는다.
- 실험 parameter는 `config/experiments/`에 분리한다.
- 대회 제출 parameter는 `config/competition/`에 분리한다.

## Shell

- Shebang: `#!/usr/bin/env bash`
- 시작 옵션: `set -Eeuo pipefail`
- 변수 expansion은 항상 quote한다.
- 대회 operator script는 interactive prompt를 최소화한다.

## Markdown

- H1은 한 페이지에 하나만 둔다.
- 코드 fence에는 언어를 명시한다.
- 규정 값은 표로 정리한다.
- 채팅에서 결정된 내용은 문서나 Issue로 옮긴다.

## Commit

Conventional Commits를 사용한다.

| Type | 의미 |
|---|---|
| `feat:` | 기능 추가 |
| `fix:` | 버그 수정 |
| `docs:` | 문서 |
| `refactor:` | 동작 변경 없는 구조 개선 |
| `test:` | 테스트 추가/수정 |
| `chore:` | 도구, 설정, 의존성 |

Subject는 72자 이하로 작성한다. Body에는 "무엇"보다 "왜"를 적는다.

