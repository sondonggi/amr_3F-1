# 1호기 홈 설정 백업

실행 중인 로봇은 이 폴더가 아니라 `~/.hero/` 를 읽습니다.

복원:

```bash
mkdir -p ~/.hero
cp robot/robot_name robot/bell_map.yaml robot/call_dispatch.json ~/.hero/
```
