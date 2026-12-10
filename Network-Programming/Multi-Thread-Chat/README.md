# Multi-Thread Chat Server with Private Messaging

C와 소켓 프로그래밍으로 만든 멀티 스레드 채팅 서버에 1:1 귓속말 기능을 추가한 프로젝트입니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2025.04 (컴퓨터네트워크 수업 연계) |
| 언어 · 환경 | C, POSIX Threads, Linux (Ubuntu 22.04.4) |
| 시연 영상 | [YouTube에서 보기](https://www.youtube.com/watch?v=AL-x_f4D28Y) |

<br/>

## Overview

전체 채팅(브로드캐스트)만 가능하던 기존 서버 코드를 확장해, 특정 사용자에게만 메시지를 보내는 귓속말 기능을 구현했습니다.
서버는 클라이언트마다 스레드를 하나씩 만들어 요청을 동시에 처리하고, 스레드가 함께 쓰는 자원은 Mutex로 보호합니다.

<br/>

## Implementation

### 1. 1:1 귓속말
- 클라이언트는 접속할 때 자신의 이름을 서버에 보냅니다.
- `@수신자 메시지` 형식의 메시지가 오면, 서버의 `send_whisper_msg()`가 이름 배열에서 수신자를 찾습니다.
- 수신자가 있으면 해당 소켓으로만 전송하고, 없으면 보낸 사람에게 오류 메시지를 돌려줍니다.

### 2. 동시성 제어
서버에는 여러 스레드가 함께 쓰는 공유 자원이 세 가지 있습니다.

| 자원 | 설명 |
|---|---|
| `clnt_cnt` | 접속자 수 |
| `clnt_socks[]` | 클라이언트 소켓 배열 |
| `clnt_names[]` | 클라이언트 이름 배열 (소켓 배열과 같은 인덱스로 짝지어짐) |

- 접속 추가는 main 스레드, 퇴장 삭제와 메시지 전송은 각 클라이언트 스레드가 처리하므로 추가 · 삭제 · 조회가 동시에 일어납니다.
- 귓속말을 위해 이름 배열을 추가하면서, 퇴장 처리로 배열을 한 칸씩 당기는 도중에 다른 스레드가 접근하면 이름과 소켓이 어긋날 수 있었습니다. 이 경우 귓속말이 다른 사람에게 가거나 유실됩니다.
- 그래서 세 자원은 하나의 Mutex 임계 영역 안에서만 함께 갱신하고 조회하도록 했습니다.

### 3. 클라이언트 읽기 · 쓰기 스레드 분리
- 입력을 기다리는 동안에도 다른 사용자의 메시지가 바로 출력되도록, 수신용 스레드와 송신용 스레드를 나눴습니다.

<br/>

## Preview

**일반 채팅 (Broadcast)**
<img width="100%" alt="일반 채팅" src="https://github.com/user-attachments/assets/14d63f64-b0e6-46d7-8bba-7e449cb8987d" />

**1:1 귓속말 (Whisper)**
<img width="100%" alt="귓속말" src="https://github.com/user-attachments/assets/575caa41-6d2f-4867-a398-661b56a7108c" />

**시스템 메시지**
<img width="100%" alt="시스템 메시지" src="https://github.com/user-attachments/assets/4f9e85f4-eb56-4ccf-8d72-773d47762e60" />

<br/>

## How to Run

Linux 환경에서 실행을 권장합니다. 스레드 라이브러리 링크를 위해 `-pthread` 옵션이 필요합니다.

```bash
# 컴파일
gcc chat_serv.c -o chat_serv -pthread
gcc chat_clnt.c -o chat_clnt -pthread

# 서버 실행 (포트 지정)
./chat_serv 8080

# 클라이언트 실행 (새 터미널에서 IP, 포트, 이름 입력)
./chat_clnt 127.0.0.1 8080 MyName
```

**사용법**
- 전체 채팅: 메시지를 입력하고 Enter
- 귓속말: `@수신자이름 메시지` (예: `@david 안녕?`)
