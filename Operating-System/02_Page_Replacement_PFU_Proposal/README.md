# Page Replacement Policy Simulator

FIFO, LFU, MFU와 직접 설계한 PFU 정책을 비교하는 Java Swing 기반 페이지 교체 시뮬레이터입니다.
운영체제 수업 프로젝트로, 프로그램의 지역성(Locality)에 따라 각 정책의 성능이 어떻게 달라지는지 확인했습니다.

| 항목 | 내용 |
|---|---|
| 언어 · 환경 | Java 17, Java Swing |
| 비교 정책 | FIFO, LFU, MFU, PFU(직접 설계) |
| 평가 지표 | Fault Rate = Fault / (Hit + Fault) |
| 보고서 | [보고서 PDF](./Report.pdf) |

<br/>

## PFU (Probabilistic Frequently Used)

### 설계 배경
- **LFU**는 참조 횟수가 적은 페이지를 내보냅니다. 지역성이 이동하면, 예전에 많이 쓰였던 페이지가 메모리에 계속 남아 교체를 방해할 수 있습니다.
- **MFU**는 참조 횟수가 많은 페이지를 내보냅니다. 프로그램 전반에서 중요한 페이지를 너무 빨리 내보낼 수 있습니다.
- 두 정책의 약점을 줄여 보기 위해, 둘 중 하나를 확률적으로 고르는 정책을 설계했습니다.

### 동작 방식
- 교체가 필요할 때, 메모리 안에서 참조 횟수가 가장 적은 페이지와 가장 많은 페이지를 찾습니다.
- 둘 중 하나를 확률(`PFU_PROBABILITY = 0.5`)에 따라 골라 내보냅니다.
- 특정 페이지가 계속 남는 것을 막기 위해 참조 횟수는 최대 10으로 제한했습니다. (모든 정책 공통)

<br/>

## Experiment

지역성 조건을 네 가지로 나누고, 조건마다 참조 문자열 5개로 실행한 Fault Rate의 평균을 비교했습니다.

| 조건 | 문자열 구성 | FIFO | LFU | MFU | PFU |
|---|---|---|---|---|---|
| 지역성 낮음 | 무작위 50자 | 85.20% | 88.00% | **83.20%** | 84.40% |
| 지역성 보통 | 무작위 문자열에 A·B·C를 일정 간격으로 배치 | 80.00% | **64.00%** | 79.20% | 76.80% |
| 지역성 높음 | A~H를 반복하고 일부 문자 삽입 | 48.68% | **39.08%** | 45.08% | 43.05% |
| 지역성 이동 | 초반 A·B → 중반 C → 후반 D·E·F 위주 | 23.83% | 32.23% | 27.71% | **23.41%** |

- 지역성이 낮을 때는 MFU, 높을 때는 LFU가 가장 낮은 Fault Rate를 보였습니다.
- 지역성이 이동하는 조건에서는 LFU의 Fault Rate가 가장 높았습니다. 예전에 자주 참조된 페이지가 남아 교체를 방해한 것으로 보입니다.
- PFU는 고정된 지역성 조건에서 대체로 LFU와 MFU 사이의 값을 보였고, 지역성이 이동하는 조건에서 평균이 가장 낮았습니다.

### 결과 해석의 한계
- 지역성 이동 조건에서 PFU(23.41%)와 FIFO(23.83%)의 차이는 0.42%p로 매우 작습니다.
- PFU는 확률적 정책이라 같은 입력에서도 실행할 때마다 결과가 달라집니다. 예를 들어 `ABBBCDEFB`, 프레임 4에서 77.78%와 66.67%가 모두 나왔습니다. 이번 실험은 문자열마다 한 번씩만 실행해, 이 차이를 PFU의 우위로 단정하기는 어렵습니다.
- 직접 만든 짧은 문자열과 프레임 4라는 제한된 조건에서 진행한 실험입니다.
- 개선 방향으로는 문자열마다 반복 실행해 평균과 분산을 함께 보는 것, 그리고 선택 확률을 0.5 외의 값으로 바꿔 비교하는 것을 고려했습니다.

<br/>

## Preview

동일한 조건(참조 문자열 `ABBBCDEFB`, 프레임 4)에서 정책별 실행 결과입니다.

<table border="0">
  <tr>
    <td align="center" width="50%">
      <img width="100%" src="https://github.com/user-attachments/assets/63a87d11-2568-47a4-b899-22115237c67f" alt="FIFO 결과"/>
      <br><b>FIFO</b>
    </td>
    <td align="center" width="50%">
      <img width="100%" src="https://github.com/user-attachments/assets/ceb06bce-6c92-49ea-b8f8-4573054243d4" alt="LFU 결과"/>
      <br><b>LFU</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img width="100%" src="https://github.com/user-attachments/assets/eba70205-ce12-43db-8705-4dd7d49dc5a9" alt="MFU 결과"/>
      <br><b>MFU</b>
    </td>
    <td align="center" width="50%">
      <img width="100%" src="https://github.com/user-attachments/assets/9d56d5c8-e5a2-4afa-bfa4-0a7e742dece0" alt="PFU 결과"/>
      <br><b>PFU</b>
    </td>
  </tr>
</table>

<br/>

## Project Structure

| 파일 | 역할 |
|---|---|
| `src/Page.java` | 페이지 정보(ID, 데이터, 상태, 참조 횟수) |
| `src/Core.java` | 정책별 교체 로직, Hit · Fault · Migration 집계와 Fault Rate 계산 |
| `src/GUI.java` | 입력 화면과 실행 결과 표시 (실행 진입점) |

<br/>

## How to Run

1. `src/GUI.java`를 컴파일하고 실행합니다.
2. 참조 문자열과 프레임 수를 입력합니다.
3. 정책(FIFO, LFU, MFU, PFU)을 선택하고 실행합니다.
4. 오른쪽 화면에서 Hit, Migration, Fault 횟수와 Fault Rate를 확인합니다.
