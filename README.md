# 데이터 통신 · 분산 작업과 P2P 다운로드

여러 컴퓨터에 일을 나눠 주는 방법부터, 파일을 여러 Peer에서 조각 단위로 받는 방법까지 구현한 데이터통신 수업 프로젝트입니다. 황대겸은 노드 사이에서 주고받는 메시지와 P2P 통신을 맡았습니다.

## 두 과제에서 통신 방식이 어떻게 달라졌나요?

| 과제 | 구현한 흐름 | 확인할 자료 |
| --- | --- | --- |
| 분산 Key-Value 저장 | Master가 작업을 배분하고 Worker가 결과를 돌려줍니다. 작업이 몰리면 Worker끼리 직접 넘깁니다. | [메시지 규격](protocol.py) · [P2P 통신](p2p.py) · [제출 실행 기록](Readme.txt) |
| 파일 조각 다운로드 | Peer가 필요한 조각을 여러 곳에서 병렬로 받습니다. 중단 후 돌아온 Peer가 Tracker에 다시 등록하도록 했습니다. | [황대겸의 HW6 구현·검증 PR #47](https://github.com/He6venly/Data_Communication/pull/47) |

기본 브랜치에서는 첫 과제의 [Master](master.py)와 [Worker](worker.py)를 함께 볼 수 있습니다. 후속 과제의 구현과 테스트는 해당 PR의 변경 파일에서 확인할 수 있습니다.

[팀 원본 저장소](https://github.com/He6venly/Data_Communication) · [기존 팀 README](https://github.com/unknownamed/Data_Communication/blob/1ae2c16a0348c2c4f9e2144c1e8415f6e0c6097f/README.md)
