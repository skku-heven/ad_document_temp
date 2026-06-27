# Branching and Releases

## Branch

| Branch | 역할 | Base | Merge |
|---|---|---|---|
| `main` | stable, release 기준 | - | - |
| `dev` | 통합 branch | `main` | - |
| `feat/issue-<N>-<slug>` | Issue 기반 기능 작업 | `dev` | squash merge |
| `fix/issue-<N>-<slug>` | Issue 기반 버그 수정 | `dev` | squash merge |
| `experiment/<slug>` | 짧은 검증 실험 | `dev` | 필요 시 PR |
| `hotfix/<slug>` | 대회 직전 긴급 수정 | `main` 또는 freeze branch | main/dev 반영 |

실제 코드 저장소 생성 후 이 기준을 기본 branch policy로 적용한다.

## Branch naming

- lower `kebab-case`를 사용한다.
- Issue가 있으면 번호를 포함한다.
- slug는 40자 이하로 유지한다.

예시:

```text
feat/issue-12-add-ctrl-cmd-publisher
fix/issue-28-lidar-frame-transform
experiment/camera-rate-benchmark
```

## PR

- 기본 base는 `dev`이다.
- 처음에는 draft PR로 만든다.
- 완료 조건, 테스트 결과, 남은 리스크를 본문에 적는다.
- Issue와 연결되면 `Resolves #N`을 사용한다.
- sensor JSON, launch, config 변경은 코드 변경과 같은 PR review를 받는다.

## Freeze branch

대회 제출 후보가 생기면 freeze branch를 만든다.

```text
freeze/ad-competition-candidate-YYYY-MM-DD
```

Freeze branch에서는 다음 변경만 허용한다.

- 실행을 막는 P0 fix
- 주최 측 공지 반영
- sensor JSON 또는 network 설정의 규정 대응
- operator script 오류 수정

## Release tag

대회 제출 후보에는 tag를 남긴다.

```text
ad-candidate-YYYYMMDD-N
ad-competition-final-YYYYMMDD
```

Tag에는 commit, sensor JSON checksum, launch/config checksum, dry-run 결과를 release note에 적는다.

