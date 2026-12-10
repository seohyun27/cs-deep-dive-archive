# Computer Science Deep Dive Archive

학부 과정에서 수행한 운영체제, 컴퓨터 구조, 네트워크 프로젝트와 기술 보고서를 정리한 저장소입니다.
이론을 정리하는 데서 그치지 않고, 직접 구현하고 측정하며 각 설계의 트레이드오프를 비교했습니다.

<br/>

## 1. Operating System

### CPU Scheduler Analysis & Design
- **내용**: FCFS, SJF, RR 등 스케줄링 알고리즘을 시뮬레이션해 성능을 비교했습니다.
- **배운 점**: 모든 상황에 맞는 알고리즘은 없고, 응답 속도와 처리량 중 무엇을 우선하느냐에 따라 적합한 스케줄러가 달라집니다.
- [보고서 PDF](./Operating-System/01_CPU_Scheduling_Analysis.pdf)

### PFU(Probabilistic Frequently Used) 페이지 교체 정책 제안 및 구현
- **문제 인식**: LFU는 지역성이 이동하면 예전에 자주 쓰인 페이지가 남아 교체를 방해하고, MFU는 계속 필요한 페이지를 너무 빨리 내보낼 수 있습니다.
- **제안**: 참조 횟수가 가장 적은 페이지와 가장 많은 페이지 중 하나를 확률적으로 골라 내보내는 PFU를 설계했습니다.
- **실험**: Java Swing 시뮬레이터로 FIFO · LFU · MFU · PFU를 구현하고, 지역성 조건 4가지에서 Fault Rate를 비교했습니다.
- **결과**: 지역성이 낮을 때는 MFU, 높을 때는 LFU가 유리했고, 지역성이 이동하는 조건에서는 LFU가 가장 불리했습니다. PFU는 이동 조건에서 평균이 가장 낮았지만 FIFO와의 차이가 0.42%p로 작고, 확률적 정책이라 반복 실험 없이 우위를 단정하기는 어렵습니다.
- **배운 점**: 교체 정책의 성능은 데이터 접근 패턴에 따라 달라지며, 이는 캐시의 Eviction 정책을 고를 때도 같은 기준이 됩니다.
- [소스 코드 및 보고서](./Operating-System/02_Page_Replacement_PFU_Proposal/)

<br/>

## 2. Computer Architecture

### Processor System Comparison (ARM vs Intel vs NVIDIA)
- **내용**: 임베디드(ARM), PC(Intel Skylake), 슈퍼컴퓨터(NVIDIA A100) 프로세서를 비교해, 사용 목적에 따라 ISA와 파이프라인 설계가 어떻게 달라지는지 분석했습니다.
  - **ARM**: 처리량보다 전력·비용 효율을 우선한 단순한 파이프라인
  - **Intel**: 전력 소모를 감수하고 비순차 실행으로 단일 스레드 성능 극대화
  - **NVIDIA**: 단일 스레드 속도 대신 SIMT 기반 대규모 병렬 처리와 지연 시간 은닉
- **배운 점**: 워크로드가 단일 연산 중심인지 병렬 처리 중심인지에 따라 적합한 하드웨어가 다르며, 서버 인스턴스 타입을 고를 때도 같은 판단이 필요합니다.
- [보고서 PDF](./Computer-Architecture/01_Processor_System_Comparison.pdf)

### High-Associativity 캐시 교체 정책 성능 분석 및 구현
- **내용**: `SimpleScalar` 시뮬레이터를 수정해 MRU 정책을 직접 구현하고, 연관도(Associativity)에 따른 LRU · Random · MRU의 성능을 `gcc`, `mcf` 벤치마크로 측정했습니다.
- **결과**: L1 16KB 조건에서 LRU와 Random의 미스율 차이는 약 0.13~0.26%p였고, MRU는 연관도가 높아질수록 미스율이 크게 올랐습니다. 다만 처음 가설이던 "연관도가 높아지면 LRU와 Random이 같아진다"는 용량 미스가 지배적이어서 관찰되지 않았습니다.
- **배운 점**: 더 정교한 알고리즘이 항상 큰 차이를 만드는 것은 아니며, 구현 복잡도와 성능 차이를 함께 따져 선택해야 합니다.
- [소스 코드 및 보고서](./Computer-Architecture/02_Cache_Replacement_Policy/)

<br/>

## 3. Network Programming

### 멀티 스레드 1:1 귓속말 채팅 서버
- **내용**: 브로드캐스트만 가능하던 채팅 서버를 확장해, `@수신자 메시지` 형식의 1:1 귓속말 기능을 구현했습니다.
- **동시성 제어**: 접속자 수, 소켓 배열, 이름 배열을 여러 스레드가 동시에 추가 · 삭제 · 조회하므로, 세 자원을 하나의 Mutex 임계 영역 안에서만 다루도록 했습니다.
- **클라이언트**: 읽기 스레드와 쓰기 스레드를 분리해, 메시지를 입력하는 중에도 수신 메시지가 바로 출력되도록 했습니다.
- **배운 점**: 책으로 배운 Race Condition이 실제로 어떤 오동작을 만드는지 직접 확인했고, 이후 구현 전에 공유 자원과 락 범위를 먼저 정리하는 습관이 생겼습니다.
- [소스 코드 및 보고서](./Network-Programming/Multi-Thread-Chat/) · [시연 영상](https://youtu.be/AL-x_f4D28Y)
