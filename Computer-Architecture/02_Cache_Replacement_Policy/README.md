# SimpleScalar Cache Replacement Policy (MRU Implementation)

SimpleScalar 3.0 시뮬레이터에 MRU 캐시 교체 정책을 직접 추가하고, 연관도(Associativity)에 따른 LRU · Random · MRU의 미스율을 비교한 컴퓨터 구조 수업 개인 프로젝트입니다.

| 항목 | 내용 |
|---|---|
| 시뮬레이터 | SimpleScalar 3.0 (`sim-cache`, Alpha 타겟) |
| 언어 · 환경 | C, Ubuntu 22.04 (VirtualBox), GCC 3.4 |
| 벤치마크 | `mcf`, `gcc` |
| 보고서 | [보고서 PDF](./Report.pdf) |

<br/>

## Repository Contents

SimpleScalar 전체 소스는 용량과 라이선스 문제로 포함하지 않고, 직접 수정한 파일만 올렸습니다.

| 파일 | 내용 |
|---|---|
| `src/cache.c` | `cache_access()`의 교체 정책 분기에 MRU 추가, `cache_char2policy()`에 `'m'` 옵션 추가 |
| `src/cache.h` | `cache_policy` enum에 MRU 추가 |
| `Report.pdf` | 실험 설계와 결과 분석 보고서 |

<br/>

## Implementation

### 1. 레거시 빌드 환경 구축
- SimpleScalar 3.0은 오래된 C 코드라 최신 GCC에서 컴파일 오류가 발생했습니다.
- GCC 3.4를 설치해 컴파일러를 지정하고, `make config-alpha`로 Alpha 타겟을 설정해 빌드했습니다.

### 2. MRU 정책 추가
SimpleScalar는 같은 Set의 블록을 연결 리스트로 관리하며, Head가 가장 최근에 사용한 블록, Tail이 가장 오래된 블록입니다.

```c
switch (cp->policy) {
    case LRU:
    case FIFO:
        repl = cp->sets[set].way_tail;               // 가장 오래된 블록 선택
        update_way_list(&cp->sets[set], repl, Head);  // 리스트 맨 앞으로 이동
        break;

    case MRU:                                         // 추가한 부분
        repl = cp->sets[set].way_head;               // 가장 최근 블록 선택
        break;                                        // 이미 Head에 있어 이동 불필요
    ...
}
```

- 실행 옵션에서 `m`을 MRU로 인식하도록 `cache_char2policy()`와 `cache_policy` enum도 함께 수정했습니다.

<br/>

## Experiment

| 구분 | 설정 |
|---|---|
| 대상 | L1 Data Cache |
| 고정 | 용량 16KB, 블록 32B, 최대 10억 명령어 |
| 변수 | 연관도 2 · 4 · 8 · 16 · 32-way (Set 수를 조정해 용량 유지), 정책 LRU · Random · MRU |
| 횟수 | 5 × 3 × 2 벤치마크 = 30회 |

```bash
# 예: 4-way(128 Sets), MRU 정책, mcf 벤치마크
./sim-cache -redir:sim result.txt -max:inst 1000000000 \
  -cache:dl1 dl1:128:32:4:m \
  <벤치마크 실행 파일> <입력 파일>
```

<br/>

## Results

### 미스율

| 연관도 | mcf LRU | mcf Random | mcf MRU | gcc LRU | gcc Random | gcc MRU |
|---|---|---|---|---|---|---|
| 2-way | 0.1202 | 0.1215 | 0.1275 | 0.0363 | 0.0385 | 0.0668 |
| 4-way | 0.1201 | 0.1218 | 0.1463 | 0.0333 | 0.0359 | 0.0932 |
| 8-way | 0.1202 | 0.1220 | 0.1710 | 0.0324 | 0.0350 | 0.1269 |
| 16-way | 0.1202 | 0.1221 | 0.2272 | 0.0321 | 0.0345 | 0.1716 |
| 32-way | 0.1203 | 0.1222 | 0.3032 | 0.0320 | 0.0344 | 0.2366 |

<p align="center">
  <img src="https://github.com/user-attachments/assets/66f3a3f9-2286-4acc-8b15-51d89da3696d" alt="gcc 정책별 미스율" width="80%">
  <br><sub>gcc 벤치마크의 정책별 미스율</sub>
</p>

### 관찰한 것
- **LRU와 Random**: 두 정책의 미스율 차이는 mcf에서 약 `0.13~0.19%p`, gcc에서 약 `0.22~0.26%p`였습니다. 이 범위에서는 구현이 단순한 Random도 LRU와 큰 차이가 없었습니다.
- **MRU**: 연관도가 높아질수록 미스율이 크게 올랐습니다(gcc 0.0668 → 0.2366). 가장 최근 블록을 내보내는 방식이라, 시간적 지역성이 강한 일반 프로그램에서는 불리하다는 점을 확인했습니다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/988cd348-84e1-49dc-a89c-afc9ca18cb78" alt="MRU 미스율 비교" width="40%">
  <br><sub>mcf, gcc에서의 MRU 미스율</sub>
</p>

### 결과 해석의 한계
- 처음 세운 가설은 "연관도가 높아지면 LRU와 Random의 미스율이 같아진다"였지만, 이 수렴은 관찰되지 않았습니다.
- 16KB는 벤치마크의 작업 집합에 비해 작아서, 연관도로 줄일 수 있는 충돌 미스보다 용량 미스가 대부분을 차지한 것으로 판단했습니다. 특히 mcf는 연관도를 높여도 LRU 미스율이 거의 변하지 않았습니다.
- 절대 차이는 0.2%p 수준이지만, gcc 32-way 기준으로 Random의 미스율은 LRU보다 상대적으로 약 7% 높습니다. 따라서 "Random으로 충분하다"보다는 "하드웨어 비용과 성능 차이를 함께 따져 볼 여지가 있다" 정도로 해석했습니다.
- 다음 실험에서는 캐시 용량을 늘려 충돌 미스 비중이 큰 조건에서 다시 비교해 볼 수 있습니다.
