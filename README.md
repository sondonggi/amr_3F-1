# AMR 3F 1호기 (`AMR#1`)

3층 현장 **1호기** 전용 저장소입니다. 주행 코드, 현재 지도, 목적지 그래프, 호출벨 매핑, 레이아웃을 여기서 관리합니다.

원래 이름은 `amr_3F#1`이지만 GitHub 레포 이름에는 `#`를 쓸 수 없어 `amr_3F-1`로 만들었습니다.

## 들어 있는 내용

- 기존 `amr-amc` 작업공간 전체 이력과 코드
- 1호기에서 실제로 쓰는 `src/hero/config/local_graph.json`
- 현재 지도 `src/hero/maps/map/`
- 1호기 호출벨 매핑
- 3층 레이아웃 PDF
- 1호기 URDF 수정 (`caster_wheels.xacro`, `inwheels.xacro`)
- 호기 홈 설정 복사본 `robot/`

## 로봇에서 쓰는 위치

아래 파일은 로봇마다 달라서 실행 중에는 홈 디렉터리를 봅니다. 이 저장소의 `robot/`은 1호기 백업입니다.

| 저장소 | 로봇 |
|---|---|
| `robot/robot_name` | `~/.hero/robot_name` |
| `robot/bell_map.yaml` | `~/.hero/bell_map.yaml` |
| `robot/call_dispatch.json` | `~/.hero/call_dispatch.json` |

새 디스크나 다른 PC에 1호기를 복원할 때:

```bash
mkdir -p ~/.hero
cp robot/robot_name robot/bell_map.yaml robot/call_dispatch.json ~/.hero/
```

## GitHub에 올리지 않은 것

GitHub는 파일 하나당 100MB를 넘기면 push를 거절합니다. 아래는 로봇 디스크에만 있습니다.

- `src/hero/maps/map/scans_before_edit.pcd` (144MB)
- `src/hero/maps/map_backup_20261021_144407/`
- `src/hero/maps/map_backup_20261021_151521/`
- `src/hero/maps/map_backup_20261022_145215/`
- `build/`, `install/`, `log/`
- `~/.hero/lost_bags/` (약 1.8GB)
- `~/.hero/last_pose.txt` (운행 중 위치)

## 기존 공용 저장소

이전 공용 저장소는 https://github.com/sondonggi/amr-amc 입니다. 이 레포는 1호기 전용입니다.
