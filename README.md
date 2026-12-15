# 데이터 통신 · 분산 Key-Value 저장과 Worker 간 P2P 작업 이전

Master 한 대가 Key-Value 저장 작업을 만들어 TCP로 Worker 네 대에 나눠 주고, 실패한 작업은 다른 Worker에 다시 배정하는 Python 분산 시스템입니다. 한 Worker에 작업이 몰리면 Worker끼리 직접 연결해 대기 작업을 넘기는 P2P 통신까지 구현했습니다. 데이터통신 수업 1번 과제(HW1)이며, 이 저장소에는 그 코드가 들어 있습니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="Master를 실행하고 Worker 네 대를 접속시킨 뒤, 로그에서 접속·재할당과 최종 통계를 확인하는 시연">

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/Data_Communication@d912869a1da6e398dba6b6415965d65d96e695e8/docs/demo/walkthrough.mp4)

작업 24개로 줄여 한 컴퓨터(WSL Ubuntu, Python 3.14.4)에서 Master와 Worker 네 개를 실행했을 때의 Master 로그입니다. 24개가 모두 저장됐고, 실패한 시도 4번은 모두 다른 Worker에 재할당됐습니다.

```text
[0.0] Master | INIT | INFO | KV 24개 생성, 시간 모델=전역 비용 누적
[1.0] Master | HELLO | SUCCESS | Worker3 연결
[2.0] Master | HELLO | SUCCESS | Worker4 연결
[3.0] Master | HELLO | SUCCESS | Worker2 연결
[4.0] Master | HELLO | SUCCESS | Worker1 연결
...
[284.0] Master | STAT | INFO | Worker1 {"throughput": 7, "success_count": 7, "failure_count": 0, ... "reassignment_count": 1, ...}
[284.0] Master | STAT | INFO | Worker2 {"throughput": 7, "success_count": 7, "failure_count": 1, ... "reassignment_count": 2, ...}
[284.0] Master | STAT | INFO | Worker3 {"throughput": 5, "success_count": 5, "failure_count": 2, ... "reassignment_count": 1, ...}
[284.0] Master | STAT | INFO | Worker4 {"throughput": 5, "success_count": 5, "failure_count": 1, ... "reassignment_count": 0, ...}
[284.0] Master | STAT | INFO | {"success": 24, "fail": 4, "average_waiting_time": 99.28571428571429, "p2p_events": 0, "reassignments": 4, "work_completed_at": 272.0, "total_execution_time": 284.0}
[284.0] Master | STOP | SUCCESS | 정상 종료
```

로그의 시각은 실제 시간이 아니라 Master가 비용을 더해 가며 관리하는 가상 시각입니다. 이 실행에서는 P2P 이전(`p2p_events`)이 0건이었습니다.

`Python` · `TCP Socket` · `Thread`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 9월 ~ 11월 (원본 저장소 기준, 과제 6개) |
| 형태 | 수업 팀 과제 3명 (데이터통신 2조) |
| 맡은 부분 | HW1 통신·P2P 파트: 공통 소켓 프로토콜, 로그, Worker 간 작업 이전 |

## 주요 기능

| 구성 | 역할 |
| --- | --- |
| Master (`master.py`) | 작업 생성·분배, 실패 재할당, 가상 시각 관리, 통계 집계 |
| Worker (`worker.py`, `run_workers.py`) | 독립 스레드 4개, 대기 큐(최대 10개), 작업 처리·저장·결과 보고 |
| P2P (`p2p.py`) | 큐가 몰린 Worker가 여유 있는 Worker에게 작업을 직접 전송, 수신 확인 |
| 프로토콜 (`protocol.py`) | 줄바꿈으로 구분한 JSON 메시지의 TCP 송수신 |
| 로그 (`logger.py`) | 노드별 로그 파일과 이벤트 명세(`AllDefinedLogs.txt`) |

- 작업 처리는 시도마다 가상 1~3초이고 성공 확률은 80%입니다. 큐 크기가 8개 이상이면 경고를 남기고, 10개를 넘는 요청은 거절합니다.
- TCP는 JSON 한 개와 수신 호출 한 번이 일치하지 않으므로 메시지 끝에 줄바꿈을 붙이고 수신 버퍼에서 메시지 경계를 복원합니다. 한 연결에서 여러 스레드가 동시에 보낼 때는 송신 잠금을 사용합니다.

## 내가 한 일

HW1에서 Master와 Worker가 공통으로 쓰는 통신·로그 모듈과 Worker 간 P2P 통신을 맡았습니다. 이후 과제에서도 통신 계층을 구현했습니다.

| 과제 | 구현한 부분 | 근거 |
| --- | --- | --- |
| HW1 분산 Key-Value 저장 | 공통 JSON 소켓 프로토콜 | [PR #1](https://github.com/He6venly/Data_Communication/pull/1) |
| | 노드별 로그 기록과 통합 명세 | [PR #2](https://github.com/He6venly/Data_Communication/pull/2) |
| | Worker 간 P2P 통신 모듈, 직접 전송 ID 전달 | [PR #7](https://github.com/He6venly/Data_Communication/pull/7) · [PR #8](https://github.com/He6venly/Data_Communication/pull/8) |
| HW2 좌석 예매 (Java) | 클라이언트와 공통 로그, 인기 좌석 비율 판정 수정 | [PR #19](https://github.com/He6venly/Data_Communication/pull/19) · [PR #22](https://github.com/He6venly/Data_Communication/pull/22) |
| HW3 Worker Ring | Worker 구현 | [PR #29](https://github.com/He6venly/Data_Communication/pull/29) |
| HW4 ASCII Evolution | Worker 규칙·TCP 통신, 독립 검증 | [PR #37](https://github.com/He6venly/Data_Communication/pull/37) |
| HW5 Card Duel League | Player·bot·장애 제어, 독립 검증 | [PR #40](https://github.com/He6venly/Data_Communication/pull/40) |
| HW6 Mini-Torrent | Peer 제어·다운로드·장애 복귀 | [PR #47](https://github.com/He6venly/Data_Communication/pull/47) |

HW2~HW6의 코드는 원본 팀 저장소에 있고, 이 저장소의 기본 브랜치에는 HW1만 들어 있습니다.

## 실행 방법

외부 패키지 없이 Python 3.10 이상이 필요합니다. 터미널 두 개에서 실행합니다. 첫 번째로 Master를 시작하고, 연결을 기다리면 두 번째 터미널에서 Worker 네 개를 시작합니다. 위 로그는 WSL Ubuntu(Python 3.14.4)에서 이 명령으로 얻었습니다.

```sh
python master.py --host 127.0.0.1 --port 5000 --count 24 --seed 7
```

```sh
python run_workers.py --master-host 127.0.0.1 --master-port 5000 --peer-host 127.0.0.1 --seed 7
```

로그는 실행마다 `logs/<시각>-<id>/` 아래 새로 만들어지며 Master 쪽 `Master.txt`에서 최종 성공 수와 재할당 수를 확인합니다. `--count`를 생략하면 제출 때의 5,000개 작업을 처리합니다. 제출 환경(AWS Master와 로컬 Windows Worker)의 실행 순서와 결과는 [Readme.txt](Readme.txt)에 있습니다.

## 구조

```text
Data_Communication/
├── master.py         작업 생성·분배·재할당, 가상 시각, 통계
├── worker.py         Worker 큐·저장소·작업 처리
├── run_workers.py    Worker 4개를 스레드로 실행
├── p2p.py            Worker 간 큐 조회와 작업 이전
├── protocol.py       JSON 줄 단위 TCP 송수신
├── logger.py         노드별 로그와 이벤트 명세
├── Readme.txt        제출용 설명서와 실행 기록
└── docs/demo/        시연 영상, GIF, 로그 발췌
```

## 참고

- 원본 팀 저장소 (HW1~HW6): [He6venly/Data_Communication](https://github.com/He6venly/Data_Communication)

| 과제 | 주제 | 언어 |
| --- | --- | --- |
| HW1 | 분산 Key-Value 저장 시스템 | Python |
| HW2 | Thread Pool 기반 실시간 좌석 예매 시스템 | Java |
| HW3 | Fault-Tolerant 협업 Worker Ring | Python |
| HW4 | ASCII Evolution - N-Worker 협업 진화 | Python |
| HW5 | Card Duel League - 10-Player 동시 대전 리그 | Python |
| HW6 | Mini-Torrent - 4-Peer 하이브리드 P2P 파일 공유 | Python |

- 팀이 작성한 원래 README: [보기](https://github.com/unknownamed/Data_Communication/blob/1ae2c16a0348c2c4f9e2144c1e8415f6e0c6097f/README.md)
