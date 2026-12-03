# 타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI

**튜토리얼 4 · WNS · TNS · 위반 수를 같은 기준으로 읽고, 숫자가 왜 움직이는지 가려내기**

Back-end에서는 단계마다 타이밍 숫자가 나옵니다. DC 합성, IC Compiler II(ICC2)의 PnR 단계들, StarRC 추출 뒤의 PrimeTime(PT)이 모두 WNS와 TNS를 보고합니다. 그런데 **같은 이름의 WNS라도 클럭(ideal / propagated), RC 상태, uncertainty, SI(signal integrity, 이웃 선과의 crosstalk) 설정에 따라 뜻이 다릅니다.**

이 페이지는 TSMC 28 nm에서 쓰던 원래 흐름을 Samsung 28 nm로 옮기는 [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md) 작업을 하면서 정리한 읽는 법입니다. 단계마다 보고서를 앞뒤 단계의 보고서와 나란히 놓고 읽었습니다. 단계 사이에서 숫자가 크게 움직인 경우를 따져 보면, 설계가 바뀐 것이 아니라 재는 기준(uncertainty, RC 상태, SI, 세는 방식)이 바뀐 경우가 여러 번 있었습니다. 그래서 단계 사이에서 숫자가 움직이면 먼저 기준을 맞춰 다시 재고, 그 뒤에도 남는 변화만 설계 문제로 다뤘습니다.

> 이 페이지의 숫자는 모두 설명용 **예시**입니다. 실제 설계의 숫자가 아닙니다.

| | |
|---|---|
| 다루는 도구 | Synopsys Design Compiler · IC Compiler II · StarRC · PrimeTime |
| 1차 · 다음 판 | 1차는 흐름을 끝까지 한 번 통과시키는 판, 다음 판은 위반을 닫아 최종판으로 가는 판입니다. |
| 먼저 볼 것 | 튜토리얼 3 · [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md). 실패한 단계의 보고서는 읽을 대상이 아니므로, 단계가 성공했는지부터 확인합니다. |
| 이어서 볼 것 | 튜토리얼 5 · [사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM](05-signoff-prep.md) |

---

## 숫자는 어디서 나오는가

```mermaid
flowchart LR
  DC["DC 합성<br/>ideal clock · 배선 추정"] --> PO["place_opt<br/>ideal clock · 추정 RC"]
  PO --> CTS["clock_opt_cts<br/>propagated clock<br/>uncertainty 바뀜 · CCD"]
  CTS --> OPT["clock_opt_opto<br/>hold 수리 · recovery"]
  OPT --> RA["route_auto<br/>배선 RC · SI 켬<br/>타이밍은 안 고침"]
  RA --> RO["route_opt<br/>배선 RC · SI 켠 채<br/>다시 최적화"]
  RO --> PT["StarRC + PrimeTime<br/>사인오프 추출 · PT 설정"]
```

| 단계 | 클럭 | 신호선 RC | 이 숫자로 판단할 것 |
|---|---|---|---|
| DC 합성 | ideal | 추정 | 넷리스트 자체의 setup. hold는 보통 보지 않음 |
| init_design · place_opt | ideal | 배선 전 추정 | 배치 뒤 setup. 셀을 놓기 전(init) 숫자는 뜻이 작음 |
| clock_opt_cts | propagated | 클럭 net 배선, 신호선 추정 | 클럭 트리와 hold. uncertainty가 바뀌는 구간 |
| clock_opt_opto | propagated | 보고서 시점에 모든 net을 다시 추정할 수 있음(5절) | hold 수리 뒤 숫자. 클럭 비교는 배선 뒤에서 |
| route_auto | propagated | 배선 RC, SI 켬 | 배선 DRC. 타이밍은 판정하지 않음 |
| route_opt 이후 | propagated | 배선 RC, SI 켬 | PnR 안에서의 setup · hold 판정 |
| PrimeTime | propagated | StarRC SPEF | 사인오프 판정. SI · CRPR · 분석 방식을 같이 기록 |

**ICC2의 숫자는 마지막 단계까지 ICC2 내부 추정이고, 사인오프 판정은 StarRC 추출을 읽은 PrimeTime에서 합니다.** 그래서 숫자를 적을 때마다 "DC 합성 추정 / ICC2 내부 추정(배선 전 · 후) / PT(StarRC 추출 뒤)" 중 어느 것인지 같이 적었습니다.

### 어떤 보고서로 읽나

흐름이 단계 끝에 써 둔 보고서 파일을 읽는 것이 가장 빠릅니다. 단계 로그 안에 찍히는 자체 QoR 요약표는 쓰지 않았습니다. 어떤 단계에서는 그 표의 타이밍 칸이 0으로 나왔는데, 좋아서가 아니라 계산하지 않은 값이었습니다.

```tcl
# ICC2: 단계가 끝난 블록에서
report_qor -summary                            ;# 시나리오별 줄 + Design (Setup) / Design (Hold) 줄
report_timing -delay_type max -max_paths 1     ;# 최악 setup 경로로 WNS를 한 번 더 확인
report_timing -delay_type min -max_paths 1     ;# 최악 hold 경로
report_clock_qor                               ;# 클럭 트리 단수 · latency · skew

# PrimeTime: 코너 하나
report_annotated_parasitics -check             ;# SPEF가 모든 net에 붙었는지
check_timing                                   ;# 제약이나 클럭이 빠진 endpoint
report_analysis_coverage                       ;# 검사되지 않은 setup / hold 항목
report_global_timing                           ;# WNS · TNS · 위반 수 요약
report_constraint -all_violators               ;# transition · capacitance 위반까지
report_timing -delay_type max -max_paths 20 -nosplit
```

---

## 1. 기본 세 숫자 — WNS · TNS · 위반 endpoint 수

setup slack은 요구 시간 − 도착 시간, hold slack은 도착 시간 − 요구 시간이고, 둘 다 음수면 위반입니다.

| 숫자 | 뜻 | 알려 주는 것 |
|---|---|---|
| WNS(worst negative slack) | 가장 나쁜 endpoint의 slack | 위반의 깊이 |
| TNS(total negative slack) | 위반 endpoint slack의 합 | 깊이와 넓이를 함께 |
| NVE(number of violating endpoints) | 위반 endpoint 수 | 위반의 넓이 |

**세 숫자는 같이 읽어야 합니다.** WNS만 보면 경로 하나의 문제인지 설계 전체의 문제인지 알 수 없습니다.

| 예시 | WNS (ns) | TNS (ns) | NVE | 읽는 법 |
|---|---|---|---|---|
| A | -0.30 | -2.4 | 15 | 깊은 경로 몇 개. 논리 깊이나 루프 같은 경로 구조를 의심 → RTL · 합성 |
| B | -0.02 | -18.0 | 2,500 | 얕은 위반이 넓게 퍼짐. 최적화와 ECO로 줄어들 여지가 있음 |

여기서 한 번 더 나눠 봅니다.

- **path group별** — 위반이 REG2REG에 있는지, IN2REG · REG2OUT에 있는지에 따라 볼 곳이 다릅니다. I/O 그룹이면 input / output delay 제약부터 봅니다.
- **모듈별** — 위반이 한 모듈에 몰렸는지, 여러 모듈에 퍼졌는지 봅니다. 퍼져 있으면 한 곳만 고쳐서는 닫히지 않습니다.
- **slack 분포** — hold 위반 수가 많아 보여도 대부분 수 ps 안쪽일 수 있습니다. setup은 깊은 위반(예: -0.1 ns보다 깊음)과 얕은 위반(예: -0.05 ns보다 얕음)을 나눠 세면, 원인이 다른 두 묶음이 보이곤 합니다.

단위도 확인합니다. DC의 `report_qor`는 path group별 **위반 경로 수**(violating paths)를, ICC2의 `report_qor -summary`는 **위반 endpoint 수**를 보여 줍니다. 그리고 사용자 path group에 들어가지 않은 endpoint는 클럭 이름의 기본 그룹에 남습니다. 제 경우 clock gating enable 검사가 REG2REG가 아니라 이 기본 그룹에 있어서, 그룹별 숫자를 더할 때 빠뜨리기 쉬웠습니다.

---

## 2. 시나리오별 숫자와 Design 숫자

MCMM(multi-corner multi-mode)에서는 시나리오(mode × corner)마다 slack이 따로 나옵니다. ICC2 `report_qor -summary`는 시나리오별 줄 아래에 `Design (Setup)` · `Design (Hold)` 줄을 보여 줍니다.

**Design 줄의 TNS와 NVE는 시나리오 줄을 더한 값이 아닙니다.** endpoint마다 가장 나쁜 시나리오의 slack을 한 번만 셉니다(merge).

| endpoint(예시) | 시나리오 A slack | 시나리오 B slack | Design(endpoint별 최악) |
|---|---|---|---|
| e1 | -0.20 | -0.15 | -0.20 |
| e2 | -0.10 | +0.05 | -0.10 |
| e3 | +0.02 | -0.08 | -0.08 |
| TNS | -0.30 | -0.23 | **-0.38** (더하면 -0.53) |
| NVE | 2 | 2 | **3** (더하면 4) |

PT는 보통 코너마다 따로 돌립니다. 이때 코너별 위반 수를 그냥 더하면, 두 코너에서 모두 위반인 endpoint가 두 번 세어집니다. 예를 들어 hold 코너 X에서 120개, 코너 Y에서 50개면 합은 170이지만 고유 endpoint는 140개일 수 있습니다(예시). 그래서 PT 결과는 **코너별 수와 고유 endpoint 수를 같이** 적었습니다.

스크립트가 내는 "위반 합계" 한 줄은 끝났는지 판정하기에는 편합니다. 하지만 같은 endpoint가 중복되고, max_transition · max_capacitance 같은 DRV(design rule violation)는 빠져 있을 수 있습니다. DRV는 `report_constraint -all_violators`로 따로 보고, 부하가 없는 출력 핀처럼 타이밍 뜻이 없는 항목이 섞였는지 종류별로 확인합니다.

---

## 3. setup 코너와 hold 코너

| | setup | hold |
|---|---|---|
| 나쁜 경우 | 데이터가 너무 늦게 도착 | 데이터가 너무 빨리 도착 |
| 셀 코너 | 느린 쪽 | 빠른 쪽 |
| RC 추출 코너 | RC가 큰 쪽 | RC가 작은 쪽 |
| 주로 고치는 법 | 셀 키우기 · 버퍼 · 논리 재구성 | 지연 셀 넣기 |

어느 셀 코너를 setup 판정에 쓸지는 설계의 사인오프 기준이 정합니다. 중요한 것은 **PnR의 MCMM과 StarRC · PT가 같은 셀 코너 − RC 코너 짝을 쓰는 것**입니다. 짝이 다르면 단계 사이 숫자를 비교할 수 없습니다.

hold를 보는 시나리오가 단계마다 바뀔 수도 있습니다. 제가 쓴 흐름에서는 CTS 전에는 hold 코너만, CTS 뒤에는 모든 시나리오가 hold를 봤습니다. 그래서 "hold 위반 수"는 CTS를 경계로 세는 범위가 달라졌습니다. 단계마다 `report_scenarios`로 어느 시나리오가 setup · hold를 보는지 확인하고, 단계 스크립트의 `set_scenario_status` 줄에서 어디서 바뀌는지 찾습니다.

- CTS 전 hold는 ideal clock 기준이라 거의 의미가 없습니다. hold는 클럭 트리가 생긴 뒤부터, 최종 판정은 배선 RC와 사인오프 추출에서 봅니다.
- hold uncertainty가 0이면 사인오프 hold에 따로 남긴 여유가 없다는 뜻입니다. 의도한 값인지 확인합니다.
- 한 코너만 보고 고치면 다른 코너가 깨질 수 있습니다. hold를 고치며 넣은 지연 셀이 setup 코너의 긴 경로를 늦추는 식입니다. ECO는 setup 코너와 hold 코너를 동시에 보며 합니다.

---

## 4. clock uncertainty — CTS 전과 후

uncertainty는 setup 요구 시간에서 미리 빼 두는 여유입니다. CTS 전후로 구성이 바뀝니다.

| 시점(예시, 주기 2.5 ns) | jitter | margin | skew 예산 | PnR 여유 | setup uncertainty |
|---|---|---|---|---|---|
| CTS 전(ideal clock) | 0.05 | 0.10 | 0.15 | – | 0.30 ns |
| CTS 뒤(propagated clock) | 0.05 | 0.10 | – | 0.04 | 0.19 ns |
| PT(StarRC 추출 뒤) | 0.05 | 0.10 | – | – | 0.15 ns |

CTS 전에는 클럭 트리가 없어 skew를 모르므로 예산으로 빼 둡니다. CTS 뒤에는 경로마다 실제 skew가 계산되므로 uncertainty에서 skew 예산을 덜어 냅니다. **CTS 뒤에도 skew 예산을 남겨 두면 실제 skew와 예산을 두 번 빼는 셈입니다.**

반대로 PnR의 uncertainty를 사인오프와 똑같이 두면, ICC2 내부 RC가 사인오프 추출과 달라서 ICC2에서 slack 0에 맞춰 멈춘 경로가 PT에서 다시 위반이 될 수 있습니다. 그래서 PnR 쪽에 작은 여유를 더 두기도 합니다. 이 차이 자체가 ICC2와 PT 숫자가 다른 이유 중 하나입니다.

### 단계 비교는 같은 uncertainty로

CTS 단계에서 TNS와 NVE가 크게 줄었다면 먼저 uncertainty가 바뀌었는지 봅니다. 위 표의 값(0.30 → 0.19 ns)을 쓴 예시입니다.

| 예시 | setup uncertainty | WNS (ns) | TNS (ns) | NVE |
|---|---|---|---|---|
| CTS 전 | 0.30 ns | -0.12 | -60 | 900 |
| CTS 뒤, 새 uncertainty | 0.19 ns | -0.12 | -10 | 150 |
| CTS 뒤, CTS 전 uncertainty로 다시 계산 | 0.30 ns | -0.23 | -52 | 820 |

둘째 줄만 보면 좋아진 것 같지만, 같은 0.30 ns로 다시 재면 TNS는 조금 줄었을 뿐이고 WNS는 오히려 나빠졌습니다. 줄어든 몫의 대부분은 여유를 바꾼 효과입니다. 저장하지 않는 보고서용 세션에서 uncertainty만 예전 값으로 바꿔 `report_qor`를 다시 찍으면 같은 기준으로 비교할 수 있습니다.

다시 잰 숫자는 검산할 수 있습니다. uncertainty가 0.11 ns 커지면 모든 endpoint의 slack이 0.11 ns씩 줄어듭니다. 그래서 WNS는 정확히 0.11 ns 나빠지고(−0.12 → −0.23), 다시 잰 TNS는 'CTS 뒤 TNS − CTS 뒤 위반 수 × uncertainty 차이'(여기서는 −10 − 150 × 0.11 = −26.5 ns)와 같거나 그보다 나빠야 합니다. 나머지(여기서는 약 −25.5 ns)는 새로 위반이 된 670개 endpoint의 몫이고, 그 하나하나는 0과 −0.11 ns 사이에 있어야 합니다.

### uncertainty를 거는 순서

CTS 뒤 uncertainty를 CTS 단계의 최적화(CCD 포함)가 **끝난 뒤에** 걸면, 그 최적화는 skew 예산이 들어간 CTS 전 값으로 돕니다. 클럭은 이미 propagated인데 skew를 또 세는 것이라 setup이 실제보다 나빠 보이고, 6절의 CCD가 클럭을 더 크게 옮기는 원인이 됩니다. CTS 뒤 uncertainty는 CTS 단계 최적화 **전에** 걸어 두는 것이 맞습니다.

### 합성의 uncertainty를 낮춰 숫자를 맞추지 않기

합성에서 uncertainty를 CTS 뒤 값으로 낮추면 합성 숫자는 깨끗해 보입니다. 하지만 그만큼의 위반은 숨어 있다가 CTS 뒤에 다시 나옵니다. 합성에서는 CTS 전 값(skew 예산 포함)을 그대로 둡니다.

### margin 이중 계상 — uncertainty와 derate

OCV(on-chip variation) derate는 경로 지연에 배수를 겁니다(예: late 1.08 / early 0.92). uncertainty 안에 margin을 넣어 두고 같은 흐름에 OCV derate도 걸면, 같은 비관을 두 번 셉니다.

```text
예시 (주기 2.5 ns, 데이터 경로 2.0 ns)
uncertainty 안의 margin (주기의 4 %)      0.10 ns
late derate 1.08이 데이터 경로에 붙이는 몫  약 0.16 ns
→ 한 번만 잡으려던 여유가 약 0.26 ns. capture 쪽 클럭에 early derate가 걸리면 더 커짐
```

여유를 어디서 잡을지 한 곳에서 정하고, 제약 파일에 그 이유를 적어 둡니다.

---

## 5. 단계 사이에서 숫자가 움직이는 이유

**숫자가 바뀌면 설계가 바뀐 것인지, 재는 방법이 바뀐 것인지부터 가립니다.**

| 원인 | 무엇이 바뀌나 | 읽는 법 |
|---|---|---|
| uncertainty 변경 | setup 요구 시간 | CTS 전후는 같은 uncertainty로 비교(4절) |
| 추정 RC → 배선 RC | 신호선 지연 | 배선 전 숫자는 추정이라는 것을 표에 적음 |
| 보고서 시점의 RC 상태 | 클럭 net이 배선값인지 추정값인지 | RC 상태가 같은 보고서끼리 비교 |
| SI 켬 / 끔 | crosstalk 지연. setup과 hold 모두 나빠짐 | SI를 끈 보고서와 같이 보고, 판정은 route_opt 뒤 |
| hold 수리 | 지연 셀이 많이 들어감 | setup 손해와 넣은 셀 수를 기록 |
| power / area recovery | 셀을 줄여 면적 · 누설을 회수. 여유가 작던 경로는 얕은 위반이 될 수 있고, 클럭 셀까지 줄이면 클럭 transition 위반이 늘 수 있음 | 클럭 쪽 DRV는 따로 봄 |
| hold를 보는 시나리오 | hold 위반을 세는 범위 | 시나리오 상태가 같은 단계끼리 비교(3절) |

몇 가지는 직접 겪은 것입니다.

- **RC 상태** — CTS 단계 보고서는 클럭 net이 배선된 상태였지만, 그다음 단계 보고서는 모든 net을 다시 추정한 상태였습니다. 이 두 보고서 사이의 클럭 latency · skew 변화에는 RC 기준 차이가 섞여 있어서, 클럭을 같은 기준으로 비교하는 것은 배선 단계에서 했습니다.
- **SI** — route_auto 보고서는 SI를 켠 값이라 setup과 hold가 나빠 보였고, SI를 끈 보고서는 그 앞 단계와 비슷했습니다. route_auto는 배선만 하고 타이밍을 고치지 않으므로, setup 판정은 SI를 켠 채 배선 RC로 다시 최적화하는 route_opt 뒤에 했습니다.
- **recovery** — 단계 끝의 power / area recovery는 앞에서 키운 셀을 다시 줄입니다. 클럭 셀 크기까지 줄이면 clock gating 셀 출력의 transition이 나빠지고 latency와 skew가 바뀔 수 있습니다.
- **얕은 위반** — 최적화 단계를 지나면서 얕은 위반이 새로 생기기도 했습니다. 이럴 때는 위반 수만 보지 않고 깊이 분포로 판단합니다.

전형적인 모양을 예시로 적으면 아래와 같습니다.

| 단계(예시) | 상태 | setup WNS (ns) / NVE | hold NVE | 움직인 이유 |
|---|---|---|---|---|
| place_opt | ideal clock · 추정 RC | -0.12 / 900 | 0 | ideal clock이라 hold는 거의 안 보임 |
| clock_opt_cts | propagated · uncertainty 바뀜 | -0.12 / 150 | 1,500 | NVE 감소는 대부분 uncertainty 몫. hold 증가는 트리 skew + CCD |
| clock_opt_opto | hold 수리 · recovery | -0.10 / 700 | 80 | 얕은 위반이 새로 생김. 지연 셀 삽입 |
| route_auto | 배선 RC · SI 켬 | -0.25 / 2,400 | 300 | SI 몫. SI를 끄면 -0.11 / 800, hold 90 |
| route_opt | 배선 RC · SI · 최적화 | -0.11 / 900 | 20 | 배선 RC와 SI로 opto보다 조금 나쁘게 끝남. PnR 안의 판정은 여기서 |
| PT | StarRC SPEF · 사인오프 분석 설정 | -0.08 / 350 | 40 | 툴과 설정 차이(SI · CRPR · GBA / PBA, 8절) |

---

## 6. CCD와 useful skew — setup을 사고 hold를 내준다

useful skew는 클럭 도착 시간을 일부러 옮겨 setup이 모자란 경로에 시간을 빌려 주는 것입니다. ICC2의 CCD(concurrent clock and data optimization)는 데이터 경로 최적화와 함께 flop마다 클럭을 당기거나(prepone) 늦춥니다(postpone).

```text
예시 (주기 1.0 ns, setup time · uncertainty는 생략)
경로        지연      B 클럭 그대로     B 클럭 +0.15 ns 늦춤
A → B       1.10      slack -0.10       slack +0.05
B → C       0.70      slack +0.30       slack +0.15
B의 hold    –         여유  0.20        여유  0.05
```

B의 클럭을 늦추면 A → B는 살아나지만, B에서 출발하는 B → C의 여유와 B의 hold 여유가 그만큼 줄어듭니다. **useful skew는 시간을 만들어 내는 것이 아니라 이웃 경로와 hold에서 빌려 오는 것입니다.**

루프는 밖에서 빌려 올 수 없습니다. A → B가 1.10 ns, B → A가 1.00 ns인 루프라면, 두 경로 slack의 합은 skew와 상관없이 2 × 1.0 − 2.10 = −0.10 ns입니다. skew로 나눠 가지면 두 경로 모두 −0.05 ns까지는 갈 수 있지만, 둘 다 0 이상으로 만들 수는 없습니다. 이처럼 루프의 slack 합이 음수이면 skew로 다 메울 수 없고, 레지스터 하나가 자기 자신으로 돌아오는 루프는 launch와 capture 클럭이 같아 skew가 아예 소용없습니다.

### setup 위반을 안고 CTS에 들어가면

setup 위반이 남은 채 CTS에 들어가면 CCD가 많은 flop의 클럭을 당기거나 늦추고, 결과는 보통 이런 모양이 됩니다.

- 최악 경로가 루프 안에 있거나 clock gating enable(7절)에서 끝나면 클럭을 옮겨서는 메울 수 없으므로, setup WNS는 거의 그대로 남습니다.
- TNS는 같은 uncertainty로 다시 재면 조금밖에 줄지 않는 경우가 많습니다(4절).
- hold 위반이 크게 늘 수 있습니다. 다음 단계의 hold 수리가 대부분을 지우더라도, 그 대가로 지연 셀이 많이 들어갑니다.

### CCD 결과를 읽는 법

1. CTS 로그에서 CCD 결과 줄을 찾습니다. useful skew를 채택했는지(committed / NOT committed), CCD 전후의 setup · hold 추정치가 어떻게 바뀌었는지 나옵니다.
2. CTS 뒤 hold 위반을 CCD 전부터 있던 것(트리 자체의 skew)과 CCD가 만든 것으로 나눕니다. 둘은 고치는 곳이 다릅니다.
3. CCD를 쓴 뒤 `report_clock_qor`의 skew는 CCD가 의도로 넣은 offset을 뺀 값입니다. 실제 이웃 flop 사이의 클럭 차이는 더 클 수 있으므로, 이 숫자를 "달성한 skew"로 인용하지 않습니다.

CCD가 hold를 크게 내줄 때 시험해 볼 설정은 아래와 같습니다. 직접 효과를 확인한 결과가 아니라, 흔히 쓰는 대응을 정리한 것입니다.

| 설정 | 기대하는 효과 |
|---|---|
| 합성 · RTL에서 setup을 먼저 닫기 | CCD가 클럭을 크게 옮길 이유를 없앰. 가장 근본적인 방법 |
| CTS 뒤 uncertainty를 CTS 단계 최적화 전에 걸기 | skew 이중 계상 제거(4절) |
| `ccd.hold_control_effort` 올리기 | CCD가 hold를 덜 희생하게 함 |
| `ccd.max_prepone` · `ccd.max_postpone` 제한 | 클럭을 옮기는 폭을 제한 |
| CCD를 끈 run과 비교 | CCD의 효과를 따로 확인 |

---

## 7. clock gating enable 경로 — ICG는 클럭을 먼저 받는다

ICG(integrated clock gating cell)는 자기가 클럭을 막아 주는 flop 묶음보다 트리 위쪽에 있습니다. 그래서 ICG의 클럭 핀에는 클럭이 flop보다 일찍 도착합니다. enable 신호는 트리 끝의 flop에서 출발하므로, **enable 경로는 보통의 flop → flop 경로보다 두 클럭 도착 시간의 차이만큼 시간이 짧습니다.**

```text
예시 (주기 1.0 ns)
enable을 내보내는 flop의 클럭 도착   0.50 ns (트리 끝)
ICG 클럭 핀 도착                     0.30 ns (트리 중간)
enable 경로 지연 0.65 ns, ICG setup 0.05 ns

도착 = 0.50 + 0.65         = 1.15 ns
요구 = 1.00 + 0.30 − 0.05  = 1.25 ns   → slack +0.10 ns
같은 경로가 flop에서 끝났다면: 1.00 + 0.50 − 0.05 − 1.15 = +0.30 ns
```

이 효과 때문에 생기는 일과 대응은 이렇습니다.

- CTS 뒤 uncertainty가 줄어도 enable 경로의 WNS는 그대로일 수 있습니다. ICG 클럭이 일찍 오는 만큼이 uncertainty가 줄어든 몫을 상쇄하기 때문입니다.
- 데이터 경로 지연과 ICG setup만 더해도 주기보다 길면, skew와 uncertainty가 0이어도 위반입니다. 이런 경로는 PnR이 아니라 RTL과 합성에서 풀어야 합니다.
- 합성은 이 효과를 모릅니다. DC에 `set_clock_gate_latency`로 ICG 클럭이 일찍 온다는 것을 알려 주면 enable 경로를 맞는 예산으로 최적화합니다. 이 명령은 합성 전용 스크립트에 넣고, PnR도 읽는 공용 제약 파일에는 넣지 않습니다. PnR은 실제 트리로 latency를 계산하기 때문입니다.
- 작은 ICG가 많은 flop을 몰면 ICG 출력 net의 transition이 나빠집니다. 데이터 경로 최적화가 세는 DRV에는 이런 클럭 net이 잡히지 않을 수 있어서, 클럭 쪽 transition 위반은 따로 확인합니다.
- 예외 제약을 레지스터 이름 패턴으로 걸면, 합성이 만든 clock gating 셀(이름에 레지스터 이름이 들어감)까지 같이 잡힐 수 있습니다. 패턴이 고른 컬렉션을 한 번 찍어 보고 레지스터만 남깁니다.

---

## 8. ICC2와 PrimeTime이 다른 이유

같은 블록이라도 ICC2의 마지막 숫자와 PT 숫자는 다릅니다. 무엇이 다른지 알고 있어야 어느 쪽 숫자를 믿을지, 차이가 정상 범위인지 판단할 수 있습니다.

| 항목 | ICC2(PnR 중) | PrimeTime(사인오프) | 확인할 것 |
|---|---|---|---|
| RC | 내부 추정 · 내부 추출 | StarRC SPEF | `report_annotated_parasitics -check`로 모든 net에 SPEF가 붙었는지 |
| SI(crosstalk) | route_auto부터 켬(끈 보고서는 route_auto에만) | `si_enable_analysis`를 켜지 않으면 꺼짐 | PT 숫자 옆에 SI on / off |
| CRPR | `time.remove_clock_reconvergence_pessimism` | `timing_remove_clock_reconvergence_pessimism` | 양쪽 설정이 같은지 |
| OCV derate | PnR 제약에 걸 수 있음 | 사인오프 스크립트에 따름 | 한쪽에만 걸렸는지 |
| setup uncertainty | PnR 여유 포함 | 사인오프 값 | 같은 값으로 바꿔 비교 |
| I/O 경로의 클럭 | 내부 latency에 맞춰 조정(`compute_clock_latency`) | propagated clock, I/O 예외는 SDC대로 | 8.3 |
| transition 한도 | PnR 목표(더 빡빡하게) | 사인오프 한도 | 8.4 |
| 제약(SDC) | 원래 제약 파일 | 보통 PnR 툴이 다시 쓴 SDC | 8.5 |
| 분석 방식 | – | GBA(graph-based analysis, 기본) / PBA(path-based analysis) | PBA는 경로마다 다시 계산해 덜 비관적 |

### 8.1 SI는 PT에서 기본으로 꺼져 있습니다

PT는 `si_enable_analysis`를 켜고 coupling capacitance가 들어 있는 SPEF를 읽어야 crosstalk을 계산합니다. SI 없이 본 PT 숫자에는 crosstalk 몫이 빠져 있습니다. ICC2는 route_auto부터 SI를 켠 상태로 보고하고 route_opt도 SI를 켠 채 최적화하며, SI를 끈 보고서는 route_auto에만 따로 남습니다. 그래서 SI 없이 본 PT 숫자를 route_opt · chip_finish 숫자와 그대로 비교하면 SI 몫만큼 어긋납니다.

PT 숫자 옆에는 SI on / off, GBA / PBA, CRPR 상태를 항상 같이 적습니다. SI를 켜면 crosstalk 몫이 더해지고 PBA로 바꾸면 GBA의 비관이 빠지므로, 같은 설계라도 이 상태에 따라 숫자가 달라집니다.

### 8.2 CRPR과 derate

launch 클럭과 capture 클럭은 트리 앞부분을 같이 지납니다. derate를 걸면 이 공통 구간이 launch 쪽에서는 느리게, capture 쪽에서는 빠르게 계산되는데, 실제로 한 구간이 동시에 빠르고 느릴 수는 없습니다. 이 가짜 비관을 빼는 것이 CRPR(clock reconvergence pessimism removal)입니다. 한쪽 툴에서만 켜져 있으면 derate가 걸린 경로마다 그만큼 slack이 달라집니다.

derate 자체도 어느 툴에 걸렸는지 확인합니다. PnR 제약에만 걸려 있으면 PnR 숫자가 PT보다 비관적으로 나옵니다.

### 8.3 I/O 경로 — ICC2가 latency를 맞춰 주면 입력 hold가 가려집니다

CCD 흐름에서 ICC2는 `compute_clock_latency`로 I/O 경로의 기준 클럭에도 내부 flop까지의 클럭 지연 L을 더해 줍니다. 그러면 입력 경로에서 L이 상쇄되어, **입력 hold가 ICC2에서는 실제보다 L만큼 여유 있게 보입니다.**

PT에서 propagated clock으로 보면 입력 쪽 기준 클럭에는 L이 없고, 받는 flop의 클럭만 L만큼 늦게 도착합니다. hold 여유가 L만큼 줄어든 실제 모습이 여기서 보입니다. 그래서 입력 hold는 ICC2 숫자로 판정하지 않고 PT에서 봅니다. I/O 예외(false path 등)가 필요한 hold 검사까지 빼 버리지 않았는지 `report_exceptions`와 `report_analysis_coverage`로 함께 확인합니다.

### 8.4 transition 한도와 계산 차이

PnR의 max_transition 목표는 사인오프 한도보다 빡빡하게 잡는 경우가 많고, PT는 사인오프 한도로 다시 판정합니다. 또 두 툴은 RC와 slew 계산이 달라서, 같은 net의 transition도 툴마다 다르게 나올 수 있습니다. 뒤 단계(recovery, 실제 배선)에서도 transition은 나빠지므로, CTS의 transition 목표는 PnR 한도에서 이 두 몫만큼 더 여유를 두고 잡습니다.

### 8.5 PT가 읽는 SDC

PT가 원래 제약 파일이 아니라 PnR 툴이 다시 쓴 SDC를 읽는 흐름이 많습니다. 이때 예외(multicycle, false path)가 원래 모양 그대로 옮겨졌는지 확인합니다. 다시 쓰는 과정에서 예외 줄이 합쳐지거나 줄어드는 일이 있어서, 원래 예외 파일과 대조하거나 PT에서 예외 파일을 다시 읽습니다.

---

## 9. 숫자를 믿기 전에

숫자를 읽기 전에 그 숫자가 전부를 센 것인지 확인합니다. 검사 보고서의 상한(`check_lvs`가 정해진 개수에서 멈추는 것)과, 로그 본문에는 찍히지 않고 로그 끝 메시지 요약표 (print_message_info)에만 잡히는 메시지는 [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md)의 7–8절에 정리했습니다. 타이밍 쪽에서는 아래 두 가지를 더 봅니다.

- **경고 하나로 끝나는 제약** — 제가 쓴 ICC2 버전은 `set_max_fanout`을 적용하지 않고 `CSTR-011` 경고만 남겼습니다. 이 경고를 놓치면 단계 보고서에도 PT 보고서에도 fanout 검사가 빠져 있을 수 있습니다(PT에서는 원래 제약을 읽혀 `report_constraint -max_fanout`으로 따로 볼 수 있습니다). 다른 run과 나란히 비교하는 방법은 두 run에 공통인 문제를 드러내지 못하므로, 단계 끝 경고는 ID별로 하나씩 읽습니다.
- **래퍼 스크립트의 종료값** — PT를 부르는 스크립트가 PT 출력을 `tee`로 넘기면, PT가 실패해도 파이프의 종료값은 마지막 명령인 `tee`의 0이 됩니다(`pipefail`을 켜지 않은 경우). 스크립트가 낸 합계만 믿지 말고 PT 로그 끝의 진단 요약(Diagnostics summary)과 Error 줄을 직접 봅니다.

---

## 10. 같은 기준으로 비교하는 체크리스트

두 숫자를 비교하기 전에 아래를 먼저 맞춥니다.

| 확인 | 왜 |
|---|---|
| 두 단계 모두 성공했는가 | 실패한 단계의 보고서는 비교 대상이 아님 |
| 같은 단계인가 | 원래 흐름과는 같은 단계끼리 비교 |
| uncertainty가 같은가 | CTS 전후로 바뀜 |
| RC 상태가 같은가 | 추정 / 배선 / StarRC 추출 |
| SI · CRPR · derate · GBA / PBA가 같은가 | 툴과 설정에 따라 다름 |
| 세는 방식이 같은가 | 시나리오 줄 / Design merge / 코너 합 / 고유 endpoint |
| 숫자의 출처가 같은가 | 보고서 파일 / 로그 안 QoR 요약표 / 스크립트 합계 |

숫자를 적을 때는 출처와 상태를 한 줄에 같이 적었습니다.

```text
setup WNS -0.08 ns · NVE 350 (예시) — PT, StarRC 추출, SI <on|off>, CRPR <on|off>, <GBA|PBA>, 고유 endpoint 기준
```

---

## 11. 1차 보고서 — 기록할 것과 고칠 것

**1차의 목표는 흐름을 끝까지 통과시키는 것이고, 위반은 원인과 함께 기록합니다. 그 자리에서 고치는 것은 흐름을 막거나 결과 파일을 망가뜨리는 것뿐입니다.** 예를 들어 내보내기 블록 이름이 틀린 설정이나 추출 툴이 via 정의를 찾지 못할 수 있는 DEF를 쓰는 설정은 그 자리에서 고치고, 위반은 고치지 않고 원인과 함께 기록합니다.

위반은 아래 순서로 분류했습니다.

```mermaid
flowchart TD
  A["위반 숫자"] --> B{"단계가 성공했나<br/>마지막 줄 · Error 0"}
  B -->|아니오| B1["이 보고서는 판정에 쓰지 않음<br/>run부터 다시 확인"]
  B -->|예| C{"같은 기준인가<br/>uncertainty · RC · SI · merge"}
  C -->|아니오| C1["기준을 맞춰 다시 비교"]
  C -->|예| D{"uncertainty 0 · ideal clock에서도<br/>남는가"}
  D -->|예| D1["경로 구조<br/>RTL · 합성에서"]
  D -->|아니오| E{"CTS 뒤에 생기거나<br/>커졌나"}
  E -->|예| E1["클럭 쪽<br/>CCD · uncertainty 순서 · 트리"]
  E -->|아니오| F{"한 툴에서만 보이나"}
  F -->|예| F1["툴 설정 차이<br/>SI · derate · I/O latency · SDC"]
  F -->|아니오| G["작고 얕으면<br/>route_opt · ECO"]
```

가장 먼저 쓰는 구분법은 **합성 넷리스트를 uncertainty 0, ideal clock으로 다시 재 보는 것**입니다. 이 조건에서도 남는 endpoint는 여유(uncertainty)를 줄여서는 닫히지 않습니다. 클럭으로 닫으려면 이웃 경로에서 시간을 빌려야 하고(6절), 루프 안에 있으면 그 루프의 다른 경로에서만 빌릴 수 있습니다. 그래서 이런 경로는 PnR이나 ECO로 닫으려 하기 전에, RTL과 합성에서 경로 자체를 바꾸는 방법(파이프라인 레지스터를 넣거나 논리 깊이를 줄이는 등)부터 봅니다. RTL을 바꾼 뒤에는 기능이 그대로인지(출력이 비트 단위로 같은지) 다시 확인합니다.

단계마다 남긴 기록의 틀은 아래와 같습니다.

```text
[단계]      <step>
[데이터]    ICC2 내부 추정 · 배선 전 | 배선 후 | PT(StarRC 추출 뒤)
[run 판정]  마지막 줄 정상 · ^Error 0 · 로그 끝 메시지 요약표 (print_message_info) = 원래 흐름과 같음
[기준]      setup uncertainty <u> · SI <on|off> · CRPR <on|off> · derate <있음|없음> · <GBA|PBA>
[setup]     시나리오별 WNS / TNS / NVE · Design WNS / TNS / NVE · path group별 · 모듈별 분포
[hold]      Design WNS / NVE · 시나리오별 NVE · 수 ps 안쪽 개수
[DRV]       max_transition (데이터 / 클럭 따로) · max_capacitance
[클럭]      단수 · latency · skew · CCD 채택 여부 · hold 수리로 넣은 셀 수
[분류]      경로 구조 (RTL · 합성) / 클럭 · PnR 설정 / 제약 / 작은 잔여 (ECO)
```

하지 않을 것도 정해 두었습니다.

- 합성 uncertainty를 낮춰 숫자를 맞추지 않습니다. 숨은 위반은 CTS 뒤에 돌아옵니다.
- 깊은 setup 위반을 ECO로 닫으려 하지 않습니다. ECO는 작은 잔여용이고, 여러 코너를 동시에 보며 해야 합니다.
- 단계 로그 안의 자체 QoR 요약표나 스크립트 합계 한 줄로 판정하지 않습니다.

---

## 정리

- 숫자가 바뀌면 **설계가 바뀐 것인지, 재는 방법(uncertainty · RC · SI · 세는 방식)이 바뀐 것인지부터** 가립니다.
- Design 줄의 TNS · NVE는 merge이고, PT 코너별 위반 수의 합은 같은 endpoint를 중복해서 셉니다.
- CTS 전후로 uncertainty의 구성이 바뀝니다. skew 예산과 실제 skew, margin과 derate가 겹치지 않는지 확인합니다.
- setup 위반을 안고 CTS에 들어가면 CCD가 hold를 내주고 setup을 삽니다. 루프의 slack 합이 음수이면 skew로 다 메울 수 없습니다.
- ICG는 클럭을 먼저 받으므로 enable 경로는 시간이 짧습니다. 합성 단계에서 미리 반영합니다.
- ICC2와 PT는 RC, SI, CRPR, derate, I/O latency, transition 한도, SDC가 다를 수 있습니다. PT 숫자에는 분석 상태를 같이 적습니다.
- 1차에서는 흐름을 막는 것만 고치고, 위반은 원인별로 분류해 기록합니다.

---

**관련 페이지**

- [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md)
- [TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md)
- 튜토리얼 1 · [디지털 백엔드 흐름 한눈에 보기 (RTL → GDS)](01-backend-flow-overview.md)
- 튜토리얼 2 · [다른 공정으로 백엔드 흐름 옮기기 — 체크리스트](02-porting-a-backend-flow.md)

| ← 이전 | 목록 | 다음 → |
|---|---|---|
| 튜토리얼 3 · [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md) | [디지털 백엔드 튜토리얼](README.md) | 튜토리얼 5 · [사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM](05-signoff-prep.md) |
