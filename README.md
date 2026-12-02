# 데이터 통신 · 분산 작업과 P2P 다운로드

한 컴퓨터에 몰린 일을 여러 작업자에게 나눠 주면, 누가 어떤 값을 저장했는지와 실패한 일을 누가 다시 맡는지를 추적해야 합니다. 데이터통신 수업에서 TCP 메시지를 이용해 Master가 작업을 배분하고 네 Worker가 결과를 돌려주는 분산 저장 시스템을 구현했습니다.

후속 과제에서는 파일 전체를 한 서버에서 받는 대신 여러 Peer가 조각을 나눠 전송하고, 끊겼던 Peer가 Tracker에 다시 등록하는 흐름으로 확장했습니다. 아래 실행은 기본 브랜치의 분산 저장 과제입니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/Data_Communication@0d02c7b69153a3e4a2a61ee3ea594d1dd837b798/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="실제 로컬 실행 로그 발췌 · 작업자 4개, 저장 완료 24건, 재할당 4회"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/Data_Communication@0d02c7b69153a3e4a2a61ee3ea594d1dd837b798/docs/demo/walkthrough.mp4) · 실제 로컬 실행 로그 발췌 · 작업자 4개, 저장 완료 24건, 재할당 4회

[영상에 사용한 실행 로그](docs/demo/run-excerpt.txt)

## 두 과제에서 통신 방식이 어떻게 달라졌나요?

| 과제 | 구현한 흐름 | 확인할 자료 |
| --- | --- | --- |
| 분산 Key-Value 저장 | Master가 작업을 배분하고 Worker가 결과를 돌려줍니다. 작업이 몰리면 Worker끼리 직접 넘깁니다. | [메시지 규격](protocol.py) · [P2P 통신](p2p.py) · [제출 실행 기록](Readme.txt) |
| 파일 조각 다운로드 | Peer가 필요한 조각을 여러 곳에서 병렬로 받습니다. 중단 후 돌아온 Peer가 Tracker에 다시 등록하도록 했습니다. | [황대겸의 HW6 구현·검증 PR #47](https://github.com/He6venly/Data_Communication/pull/47) |

기본 브랜치에서는 첫 과제의 [Master](master.py)와 [Worker](worker.py)를 함께 볼 수 있습니다. 후속 과제의 구현과 테스트는 해당 PR의 변경 파일에서 확인할 수 있습니다.

## 내 컴퓨터에서 24개 작업 처리하기

저장소 루트에서 터미널 두 개를 엽니다. 첫 번째 터미널에서 Master가 연결을 기다리면 두 번째 명령으로 Worker 네 개를 시작합니다. 통신은 모두 로컬에서 이뤄집니다.

```sh
python master.py --host 127.0.0.1 --port 5000 --count 24 --seed 7
```

```sh
python run_workers.py --master-host 127.0.0.1 --master-port 5000 --peer-host 127.0.0.1 --seed 7
```

실행별 로그의 `Master.txt`에서 최종 성공 수와 재할당 수를 확인합니다. 동시 접속 순서에 따라 Worker별 처리 건수는 달라질 수 있습니다. 황대겸은 통신·P2P 파트를 맡았습니다.

[팀 원본 저장소](https://github.com/He6venly/Data_Communication) · [기존 팀 README](https://github.com/unknownamed/Data_Communication/blob/1ae2c16a0348c2c4f9e2144c1e8415f6e0c6097f/README.md)
