# 데이터 통신 · 분산 작업과 P2P 다운로드

한 컴퓨터에 몰린 일을 여러 작업자에게 나눠 주면, 누가 어떤 값을 저장했는지와 실패한 일을 누가 다시 맡는지를 추적해야 합니다. 데이터통신 수업에서 TCP 메시지를 이용해 Master가 작업을 배분하고 네 Worker가 결과를 돌려주는 분산 저장 시스템을 구현했습니다.

후속 과제에서는 파일 전체를 한 서버에서 받는 대신 여러 Peer가 조각을 나눠 전송하고, 끊겼던 Peer가 Tracker에 다시 등록하는 흐름으로 확장했습니다. 아래 실행은 기본 브랜치의 분산 저장 과제입니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="실제 로컬 실행 로그 발췌 · 작업자 4개, 저장 완료 24건, 재할당 4회">

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/Data_Communication@0d02c7b69153a3e4a2a61ee3ea594d1dd837b798/docs/demo/walkthrough.mp4) · 실제 로컬 실행 로그 발췌 · 작업자 4개, 저장 완료 24건, 재할당 4회

[영상에 사용한 실행 로그](docs/demo/run-excerpt.txt)

## 팀이 다룬 여섯 과제

| 팀 과제 | 해결하려는 문제 |
| --- | --- |
| [1. 분산 저장](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW1/README.md) | 여러 Worker에 키·값 작업을 나누고 실패한 작업을 다시 배정합니다. 위 영상의 과제입니다. |
| [2. 좌석 예매](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW2/README.md) | 여러 사용자가 동시에 좌석을 예약할 때 스레드 풀에서 요청을 처리합니다. |
| [3. Worker Ring](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW3/Readme.txt) | Worker를 고리로 연결하고 참여자가 끊기는 상황을 다룹니다. |
| [4. ASCII Evolution](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW4/README.md) | 여러 Worker가 문자 그림의 후보를 나눠 개선합니다. |
| [5. 카드 대전 리그](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW5/README.md) | 열 명이 카드 대전에 참가하고 서버가 라운드와 결과를 관리합니다. |
| [6. Mini-Torrent](https://github.com/He6venly/Data_Communication/blob/22f1e0938a50eb4ffc43acfc12b6f7dfd30c0338/HW6/README.md) | Tracker가 참여자를 관리하고 Peer는 필요한 파일 조각을 서로 요청합니다. |

이 포크의 기본 브랜치에서는 1번을 직접 실행할 수 있습니다. 로컬에서 Worker 네 개가 작업 24개를 완료했습니다. 2번은 Java 서버와 클라이언트 30개를 연결해 요청 3,000건의 응답을 확인했고, 3번은 Coordinator·Worker·Launcher 테스트를 실행했습니다. 5번은 수업 배포 키트로 카드 대전의 참가자·서버·장애 처리·도구 테스트 58개를 통과했습니다. 6번은 수업에서 받은 환경 설정으로 공통 통신·Tracker·Peer·프로세스 통합 테스트 69개를 통과했습니다.

4번은 작업 배분과 결과 도구를 검증했습니다. 공식 예시 G11과 라운드별 그림이 정확히 일치하는지는 원본 배포팩을 확보하지 못해 확인하지 못했습니다. Windows에서 전송 제한 0.08초를 검사하는 테스트도 소수점 오차로 실패했습니다.

## 두 과제에서 통신 방식이 어떻게 달라졌나요?

| 과제 | 구현한 흐름 | 확인할 자료 |
| --- | --- | --- |
| 분산 Key-Value 저장 | Master가 작업을 배분하고 Worker가 결과를 돌려줍니다. 작업이 몰리면 Worker끼리 직접 넘깁니다. | [메시지 규격](protocol.py) · [P2P 통신](p2p.py) · [제출 실행 기록](Readme.txt) |
| 파일 조각 다운로드 | Peer가 필요한 조각을 여러 곳에서 병렬로 받습니다. 중단 후 돌아온 Peer가 Tracker에 다시 등록하도록 했습니다. | [황대겸의 HW6 구현·검증 PR #47](https://github.com/He6venly/Data_Communication/pull/47) |

기본 브랜치에서는 첫 과제의 [Master](master.py)와 [Worker](worker.py)를 함께 볼 수 있습니다. 후속 과제의 구현과 테스트는 해당 PR의 변경 파일에서 확인할 수 있습니다.

## 작업은 24개인데 실패가 4번 기록된 이유

기본 브랜치의 실행 예시는 Master가 키·값 작업 **24개**를 네 Worker에 나눠 주는 실험입니다. 마지막 통계의 `success=24`와 `fail=4`는 대상이 다릅니다. 작업을 수행하는 도중 실패한 시도는 다시 배정할 수 있기 때문에 실패 횟수를 최종 누락 건수로 읽으면 안 됩니다.

| 로그에서 읽을 값 | 이 실행에서의 의미 |
| --- | --- |
| Worker별 성공 7·6·5·6건 | 최종 성공 합계가 처음 생성한 24건과 일치합니다. |
| 실패 4회, 재할당 4회 | 실패한 시도가 있었고 Master가 작업을 다시 배정했습니다. |
| P2P 이벤트 0건 | 이 로그는 기본 브랜치의 분산 저장 실행입니다. 후속 P2P 다운로드의 성능은 별도로 살펴봐야 합니다. |

TCP는 전송한 JSON 한 개와 수신 호출 한 번이 일치한다고 보장하지 않습니다. 이 코드에서는 JSON 뒤에 줄바꿈을 붙이고 수신 버퍼로 메시지 경계를 복원합니다. 한 연결에서 여러 스레드가 동시에 보낼 때는 송신 잠금을 사용합니다. 위 수치는 저장된 한 실행의 기록이며 시간 값은 실험의 비용 모델을 따릅니다. [실행 로그](docs/demo/run-excerpt.txt) · [메시지 송수신 규약](protocol.py)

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
