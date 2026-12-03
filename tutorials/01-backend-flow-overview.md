# 디지털 백엔드 흐름 한눈에 보기 (RTL → GDS)

**튜토리얼 1 · 합성부터 사인오프까지, 단계마다 무엇을 하고 무엇을 넘기는가**

디지털 백엔드를 처음 시작하면 단계도 많고 툴마다 읽고 쓰는 파일도 달라서, 지금 보고 있는 숫자가 어느 단계의 것인지부터 헷갈립니다. 이 페이지는 한 블록을 RTL에서 GDS까지 끝까지 가져가는 흐름을 단계별로 정리합니다. 단계마다 무엇을 왜 하는지, 무엇을 받아 무엇을 넘기는지, 다음 단계로 가기 전에 무엇을 확인하는지, 어디서 자주 막히는지를 적었습니다.

내용은 32-tap FFT를 예제로 백엔드 전 과정을 처음 돌려 본 [TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md)과, TSMC 28 nm에서 쓰던 원래 흐름을 Samsung 28 nm로 옮기는 [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md) 작업을 하면서 정리했습니다. 포팅의 진행 상황은 그 페이지에 적었습니다. **특정 공정 키트나 설계에 묶인 값은 빼고, 어느 프로젝트에나 쓸 수 있는 흐름만 남겼습니다.**

이 페이지는 전체 지도입니다. 1–3절(합성 · 라이브러리 준비 · PnR)은 단계마다 확인할 것과 자주 막히는 곳까지 적었고, 4–8절(추출부터 IR · EM까지)은 하는 일 · 주고받는 파일 · 넘어가기 전에 확인할 것만 짧게 적은 뒤 튜토리얼 5 [사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM](05-signoff-prep.md)의 해당 절로 연결했습니다. PnR 단계를 띄우고 판정하는 자세한 방법은 튜토리얼 3 [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md)에 있습니다.

| | |
|---|---|
| 대상 | 디지털 백엔드를 처음 시작하는 학생 |
| 범위 | 합성 → 라이브러리 준비 → PnR → 기생 추출 → STA · ECO → DRC · LVS → gate-level 시뮬레이션 → IR · EM |
| 도구 | Synopsys Design Compiler · Library Compiler · Formality · IC Compiler II · StarRC · PrimeTime, Siemens Calibre · Questa, Ansys RedHawk |

---

## 전체 흐름

```mermaid
flowchart TD
  RTL["RTL"] --> SYN["합성<br/>Design Compiler"]
  SDC["제약(SDC)"] --> SYN
  KIT["공정사 셀 라이브러리<br/>.lib · LEF · tech · GDS · CDL"] --> LIB["라이브러리 준비<br/>.db · NDM"]
  LIB -->|셀 .db| SYN
  SYN -.->|netlist · SVF| FM["등가성 검사<br/>Formality"]
  RTL -.-> FM
  SYN -->|netlist| PNR["PnR · IC Compiler II<br/>init_design → place_opt → clock_opt_cts → clock_opt_opto<br/>→ route_auto → route_opt → chip_finish → write_data"]
  LIB -->|NDM| PNR
  SDC --> PNR
  PNR -->|DEF| EXT["기생 추출<br/>StarRC"]
  EXT -->|SPEF| STA["STA<br/>PrimeTime"]
  PNR -->|netlist · SDC| STA
  STA -->|위반이 있으면 ECO 변경 목록| PNR
  PNR -->|병합 GDS · LVS netlist| PV["DRC · LVS<br/>Calibre"]
  STA -->|SDF| SIM["gate-level 시뮬레이션<br/>Questa"]
  SYN -.->|netlist · SDF| SIM
  RTL -.->|RTL sim 결과가 정답| SIM
  PNR -->|DEF| IR["IR · EM<br/>RedHawk"]
  EXT -->|SPEF| IR
  STA -->|timing window| IR
  SIM -->|VCD| IR
```

실선은 단계 사이에 차례로 넘기는 파일이고, 점선은 곁가지(등가성 검사, 합성 netlist로 하는 시뮬레이션, 비교 기준)입니다. STA에서 위반이 나오면 ECO로 PnR에 되돌아가는 고리가 생깁니다.

| 단계 | 도구 | 하는 일 |
|---|---|---|
| 1. 합성 | Design Compiler (+ Formality) | RTL을 표준셀 netlist로 바꾸고, 클럭 제약에 맞는 셀을 고릅니다 |
| 2. 라이브러리 준비 | Library Compiler · IC Compiler II Library Manager | 셀 타이밍과 물리 모양을 각 툴이 읽는 형식으로 만듭니다 |
| 3. PnR | IC Compiler II (Reference Methodology) | 셀을 배치하고 클럭 트리와 배선을 만듭니다 |
| 4. 기생 추출 | StarRC | 배선의 R · C를 공정사 모델로 다시 뽑습니다 |
| 5. STA · ECO | PrimeTime (+ IC Compiler II) | 사인오프 타이밍을 재고, 위반을 국소적으로 고칩니다 |
| 6. DRC · LVS | Calibre | 공정 규칙과 회로 일치를 검사합니다 |
| 7. gate-level 시뮬레이션 | Questa | netlist가 RTL과 같은 동작을 하는지 지연을 붙여 확인합니다 |
| 8. IR · EM | RedHawk | 전원망의 전압 강하와 전류 밀도를 봅니다 |

---

## 1. 합성 — Design Compiler

RTL은 동작을 적은 코드입니다. 합성은 이것을 표준셀(INV · NAND · flip-flop 같은 작은 회로)을 이어 붙인 gate-level netlist로 바꿉니다. 이때 목표 클럭 주기를 맞추도록 셀 종류와 크기를 고르고, clock gating 셀(ICG)을 넣어 클럭 전력을 줄입니다. Design Compiler를 topographical 모드로 돌리면 물리 라이브러리와 RC tech 파일(TLU+)로 배선 지연을 미리 추정해서, 뒤에서 PnR이 보는 타이밍과의 차이를 줄일 수 있습니다.

| 입력 | 출력 |
|---|---|
| RTL, 제약(SDC), 셀 타이밍 라이브러리(`.db`), dont_use 목록, (topographical 모드) 물리 라이브러리 · TLU+ | netlist (`.v`), 코너별 SDC · SDF, DDC (재시작점), SVF (Formality guide), 리포트(qor · area · timing · clock gating · check_timing · power) |

제약에서 정하는 것은 다음과 같습니다.

| 명령 | 정하는 것 |
|---|---|
| `create_clock` · `set_clock_uncertainty` | 주기와 여유. CTS 전에는 아직 없는 클럭 skew를 예산으로 uncertainty에 미리 넣습니다 |
| `set_input_delay` · `set_output_delay` | 블록 밖에서 쓰는 시간 몫. 주기에 대한 비율로 정의해 두면 주파수를 바꿔도 같이 따라갑니다 |
| `set_false_path` · `set_multicycle_path` | 준정적 설정 신호, 여러 사이클에 한 번만 쓰는 경로 같은 예외 |
| `set_max_fanout` · `set_max_transition` | 설계 규칙(DRV) |
| `set_clock_gating_check` | ICG enable 신호의 setup · hold 여유 |

**합성과 PnR이 같은 제약 파일을 읽게 하면 두 단계의 기준이 어긋나지 않습니다.** PnR이 합성이 써 준 SDC 대신 원래 제약 파일을 다시 읽도록 해 두는 방법입니다.

clock gating은 이렇게 동작합니다. `if en then q <= d` 꼴의 레지스터 묶음을 gating 없이 합성하면 D 앞에 되먹임 mux가 생기고 클럭은 매 사이클 토글합니다. `compile_ultra -gate_clock`으로 합성하면 같은 enable을 쓰는 flip-flop 묶음 앞에 ICG(latch + AND) 하나를 넣고 mux를 없애므로 클럭 전력이 줄어듭니다. 몇 비트 이상 묶음에만 넣을지, ICG 하나가 구동할 flip-flop 수의 상한은 얼마인지는 `set_clock_gating_style`로 정합니다.

### 넘어가기 전에 확인할 것

- 로그가 끝까지 정상 종료했고 `^Error` 줄이 0인지 봅니다. 설정 블록 안의 명령 하나가 Error를 내면, 그 블록 전체가 건너뛰어진 채로 합성은 끝까지 돌 수 있습니다.
- ICG 수가 0이 아닌지 봅니다 (`report_clock_gating`). 0이면 clock gating 설정이 실제로 걸리지 않은 것입니다.
- 예외(multicycle 등)를 레지스터 이름으로 걸었다면, 몇 개 레지스터가 잡혔는지 로그에 찍어 확인합니다. 0개면 예외가 걸리지 않은 것입니다.
- `check_timing`에 unconstrained endpoint 같은 경고가 없는지 봅니다.
- setup 결과를 기록합니다. 이 숫자는 ideal clock과 추정 배선으로 계산한 합성 추정입니다.
- (선택) Formality로 RTL과 netlist의 등가성을 확인합니다. 합성 중 `set_svf`로 남긴 SVF를 guide로 넣습니다.

### 자주 막히는 곳

- dont_use 목록이 PnR과 다름 — 합성이 쓴 셀을 PnR이 dont_use로 막으면, PnR은 그 셀을 새로 넣거나 크기를 바꿀 대상으로 쓰지 않을 뿐, 이미 netlist에 있는 인스턴스는 최적화가 지우거나 바꾸지 않는 한 그대로 남습니다. 그래서 PnR에서 막은 셀도 최종 레이아웃까지 남을 수 있습니다. 합성과 PnR이 같은 목록을 읽게 합니다.
- 이름 바꾸기(`change_names`) — 배치 bound나 시뮬레이션의 timing check 예외처럼 뒤 단계 스크립트가 레지스터를 이름으로 찾는다면, 합성에서 이름을 바꾸는 순간 그 스크립트가 일부만 잡거나 아무것도 못 잡습니다.
- SDC 와일드카드 — `get_cells *name*_reg*` 같은 패턴은 합성기가 만든 clock gate 셀(`clk_gate_<name>_reg...`)까지 잡을 수 있습니다. 컬렉션을 한 번 찍어 보고 레지스터만 남깁니다.
- 예외의 전제 — multicycle이나 false path는 '이 레지스터는 설정할 때만 바뀐다' 같은 전제 위에 서 있습니다. 동작 중에 칩 안에서 쓰는 경로가 섞여 있지 않은지 확인합니다.
- ICG enable 경로 — CTS 뒤에는 ICG가 클럭 트리 앞쪽에 있어 ICG의 클럭이 flip-flop보다 일찍 도착하므로, enable 경로의 setup 여유가 레지스터 사이 경로보다 작아질 수 있습니다. 합성은 ideal clock이라 이 차이를 보지 못하니, 필요하면 합성 스크립트에서 `set_clock_gate_latency`로 미리 넣어 둡니다.
- hold — 합성은 보통 ideal clock으로 setup만 맞추고 hold는 고치지 않습니다. hold는 클럭 트리가 생기는 PnR에서 다룹니다.
- 상수 처리 — 라이브러리에 따라 tie 셀이 합성에서 막혀 있어 PnR이 넣기도 합니다. 상수가 어느 단계에서 tie 셀로 묶이는지 확인해 둡니다.
- 덮어쓰기 — 다시 합성하면 netlist를 덮어씁니다. PnR이 그 netlist를 기준으로 진행 중이라면 같은 폴더에서 다시 돌리지 말고, 옵션 실험은 다른 run 폴더에서 합니다.

---

## 2. 라이브러리 준비 — .db와 NDM

공정사가 주는 표준셀 라이브러리는 여러 파일로 옵니다. Liberty (`.lib`, 셀의 delay · power 표), LEF (셀 크기 · 핀 위치 · 배선 금지 영역), tech 파일(층 · via · site 규칙), GDS (셀 안 도형), CDL (셀 안 트랜지스터 회로)입니다. 툴마다 읽는 형식이 달라서 백엔드를 시작하기 전에 맞춰 둡니다.

| 툴 | 읽는 것 | 만드는 법 |
|---|---|---|
| Design Compiler · PrimeTime | `.db` (PVT 코너마다) | 공정사가 준 `.db`를 그대로 씁니다. `.lib`만 있거나 NDM에 넣을 PnR 전용 사본을 고쳐야 하면 Library Compiler로 `.lib`를 읽어 (`read_lib`) `.db`로 씁니다 (`write_lib`) |
| IC Compiler II | NDM = 코너별 `.db` + LEF로 만든 셀 frame + tech 파일 | IC Compiler II Library Manager에서 workspace를 만들고 LEF · `.db`를 읽은 뒤 `check_workspace` → `commit_workspace` |
| StarRC · RedHawk | LEF (+ 각자의 공정 파일) | NDM을 만들 때 쓴 것과 같은 LEF를 씁니다 (PnR 전용 사본을 만들었다면 그 사본) |
| Calibre | 셀 GDS · 셀 CDL | 그대로 씁니다 (PnR 뒤 GDS 병합과 LVS 소스에 사용) |

Design Compiler는 (topographical 모드가 아니면) `.db`만으로 합성하지만, IC Compiler II는 셀을 실제로 놓고 배선해야 해서 셀의 평면도가 더 필요합니다. 이 평면도를 LEF에서 읽어 셀마다 frame으로 만들고, 타이밍 · tech 정보와 함께 NDM 하나로 묶습니다.

**여러 코너를 NDM 하나에 넣으면 PnR이 시나리오의 전압 · 온도에 맞는 타이밍을 골라 씁니다.** setup을 볼 느린 쪽 코너와 hold를 볼 빠른 쪽 코너를 모두 넣습니다. 저전압에서는 온도 역전 때문에 고온이 아니라 저온 쪽이 더 느릴 수 있으므로, 온도도 양쪽을 다 넣어 두는 편이 안전합니다.

타이밍 정보가 없는 physical-only 셀(filler · well-tap · endcap)은 `.lib`에 없고 LEF에만 있는 경우가 많습니다. NDM을 만들 때 이 셀들을 지우지 않도록 설정합니다 (`lib.workspace.keep_all_physical_cells true`). 빠지면 PnR이 탭 · 필러를 넣지 못해 DRC(탭 간격)나 LVS에서 문제가 납니다.

### 넘어가기 전에 확인할 것

- 완료 표시 줄, 결과 라이브러리 폴더, 모든 로그(Library Compiler · Library Manager)의 `^Error` 0 — 셋을 같이 봅니다. 완료 줄 하나만 믿지 않습니다.
- 만들어진 셀 frame 수가 LEF의 셀(MACRO) 수와 같은지 봅니다. 타이밍이 있는 셀과 physical-only 셀을 더한 수입니다.
- 설계 netlist가 쓰는 셀이 라이브러리 사본에서 빠지지 않았는지 봅니다.

### 자주 막히는 곳

- 코너 일치 확인 — 한 NDM에 넣는 코너들은 셀과 핀 정의가 서로 같아야 하므로, 만들기 전에 코너끼리 셀 · 핀 목록을 비교해 둡니다. 공정사 파일을 고쳐야 할 때는 PnR 전용 사본에서만 고치고 원본은 그대로 둡니다. 사인오프 STA는 원본 `.db`를 씁니다.
- site symmetry — tech 파일의 site 정의에 symmetry 정보가 없으면 뒤집힌 행에 셀을 놓는 것이 불법이 됩니다. NDM을 만들 때 symmetry를 지정합니다.
- 뒤로 넘길 경고 — 이 단계 경고 중에는 결과가 뒤에서야 드러나는 것이 있습니다. tech 파일의 일부 규칙을 툴이 읽지 못해 무시했다는 경고는 Calibre DRC에서, 셀 안의 큰 routing blockage 경고는 배선 뒤 pin access DRC에서 확인합니다.
- 다시 만드는 시점 — 라이브러리(전압 · Vt) · tech 파일 · LEF가 바뀔 때만 다시 만듭니다. PnR이 이 라이브러리를 열어 둔 동안에는 덮어쓰지 않습니다.

---

## 3. PnR — IC Compiler II Reference Methodology

netlist를 실제 칩 면적 위에 놓고 (placement), 클럭 트리를 만들고 (CTS), 선으로 잇는 (routing) 단계입니다. IC Compiler II의 Reference Methodology (RM)는 이 과정을 단계별 Tcl 스크립트와 `make <step>` 대상으로 나눠 둡니다. 각 단계는 앞 단계가 저장한 블록을 복사해서 시작하고 끝에 자기 이름으로 저장하므로, 단계마다 결과를 열어 보고 비교할 수 있습니다.

| 단계 | 하는 일 | 끝나고 볼 것 |
|---|---|---|
| `init_design` | design library 생성, netlist 읽기, 코너별 시나리오(MCMM)와 제약, floorplan (die · core · 행), 핀 배치, (필요하면) 입출력 flip-flop을 핀 근처에 묶는 bound, 전원망, 탭 · 경계 셀, PG 연결 검사 | floorplan 값, 핀 배치 불일치 0, PG 연결 이상 없음, 탭 · 경계 셀 수 |
| `place_opt` | 표준셀 배치와 타이밍 최적화(클럭은 아직 ideal), tie 셀 삽입 | setup WNS · TNS, utilization, congestion (GRC overflow), max transition · capacitance, 막힌 핀 경고 |
| `clock_opt_cts` | 클럭 트리 합성, CCD (useful skew), 클럭 배선(NDR) | useful skew 채택 여부, hold 위반 수, `report_clock_qor` (단 수 · repeater · latency), 클럭 transition 위반 |
| `clock_opt_opto` | 실제 클럭으로 다시 최적화: setup, hold 수리(지연 셀), 면적 · 전력 회수 | hold, 클럭 transition, utilization, congestion |
| `route_auto` | global route → track assignment → detail route (안테나 수리), redundant via, `check_routes` · `check_lvs` | open net 0, DRC 수, 안테나 0, Short 0 |
| `route_opt` | 배선 RC로 다시 최적화: setup · hold · transition, 배선 보수 | 배선 뒤 setup · hold, DRC, Short |
| `chip_finish` | decap · filler 셀로 빈자리 채우기, 위반 필러 제거, 재배선 | Short (`route_opt` 대비), 지운 필러 수 |
| `write_data` | 다른 툴이 읽을 파일 쓰기: netlist 여러 판, DEF, 코너별 SDC, GDS 등 | 결과 파일과 그 시각, 정상 종료 |

floorplan에서 정하는 die · core 크기와 utilization, 핀 위치, 전원망 구조는 뒤 단계 전부에 영향을 줍니다. utilization이 높을수록 면적은 줄지만 배치 · 배선이 어려워지고, 핀 위치는 이 블록에 연결되는 쪽과 협의해서 정해야 하는 값입니다.

clock uncertainty는 단계에 따라 바뀝니다. CTS 전에는 아직 없는 skew를 예산으로 넣고, CTS 뒤에는 실제 skew를 계산하므로 그 몫을 뺍니다. 그래서 CTS 전후 TNS를 비교하면 개선분의 상당 부분이 uncertainty가 줄어든 몫일 수 있습니다.

### 넘어가기 전에 확인할 것 (모든 단계 공통)

**판정은 완료 표시 파일(마커 파일)이 아니라 로그로 합니다.** 로그 끝의 정상 종료 문구, `^Error` 줄 수 (RM이 자기 형식으로 찍는 오류 줄도 같은 방식으로), 로그 끝 메시지 요약표 (`print_message_info`)의 Error 줄을 함께 봅니다. 판정 명령과 통과 기준은 [튜토리얼 3 · ICC2 Reference Methodology](03-icc2-rm-run-and-check.md#5-성공-판정)의 5절에 모아 두었습니다.

- 로그 끝 메시지 요약표의 Error 줄은 0이 아니라 기준 run의 같은 단계와 비교합니다. 정상 run에도 늘 남는 줄이 있기 때문입니다. CMD-013 (스크립트 명령 실패를 감싸는 메시지)처럼 문구가 숨겨진 채 요약표에만 집계되는 메시지는 기준 run과 수가 같을 때만 정상으로 보고, 기준에 없던 Error가 생기면 그 앞 줄부터 읽습니다 ([튜토리얼 3 · ICC2 Reference Methodology](03-icc2-rm-run-and-check.md)의 7절).
- 로그에는 스크립트 원문도 찍히므로 grep은 `^Error`처럼 줄 앞에 고정합니다.
- 숫자는 단계 로그 중간의 요약 대신 `report_qor -summary`로 기록하고, 최악 경로는 `report_timing`으로 교차 확인합니다. `report_qor -summary`의 Design TNS는 시나리오를 더한 값이 아니라, endpoint마다 가장 나쁜 시나리오 하나로 합친 (merge) 값입니다.

단계를 띄우는 법 (한 번에 make 하나, DISPLAY 없이 batch로)과 단계별로 볼 숫자는 [튜토리얼 3 · ICC2 Reference Methodology](03-icc2-rm-run-and-check.md)에서 더 자세히 다룹니다.

### 자주 막히는 곳

- 완료 표시 파일 — 오류가 나도 스크립트를 끝까지 가게 한 흐름에서는 단계 끝의 완료 표시 파일이 실패해도 생깁니다. 블록 label이 생겼다는 것도 단계를 시작했다는 뜻일 뿐입니다.
- 한 번에 한 단계 — 화면에 아무것도 안 보인다고 같은 명령을 다시 치면 두 run이 같은 라이브러리를 씁니다. 뒤 단계 대상을 치면 완료 표시가 없는 앞 단계부터 다시 돕니다. 특히 `init_design`을 다시 돌리면 design library를 새로 만들어 뒤 단계 블록이 모두 사라집니다. 로그도 덮어쓰므로 필요하면 먼저 복사합니다.
- 가져온 설정의 블록 이름 — 다른 프로젝트에서 가져온 설정에서 '어느 블록에서 시작할지'를 정하는 변수가 이 run에 없는 블록을 가리키면, 복사가 실패해도 완료 표시는 생기고 결과는 비어 있습니다.
- 탭 · 경계 셀 뒤 PG 재연결 — 전원망을 만든 다음에 넣은 셀은 PG 핀이 이어지지 않을 수 있습니다. PG 검사 전에 `connect_pg_net -automatic`을 한 번 더 합니다.
- setup 위반을 안고 CTS에 들어가기 — CCD는 flip-flop마다 클럭 도착을 당기거나 늦춰 (useful skew) setup을 메웁니다. 큰 setup 위반이 남은 채로 들어가면 setup은 거의 그대로인데 hold만 크게 나빠질 수 있습니다. `report_clock_qor`의 skew는 이 의도된 offset을 뺀 값이라, 실제 이웃 flip-flop 사이의 클럭 차와 다를 수 있습니다.
- 면적 · 전력 회수 — `clock_opt_opto`의 면적 · 전력 회수는 클럭 셀 크기도 줄일 수 있습니다. opto 뒤 클럭 transition 위반 수를 CTS 뒤와 비교하되, 두 보고서의 RC 기준(클럭 net이 배선된 상태인지)이 같은지 먼저 봅니다. hold와 클럭 DRC는 배선 뒤에 다시 판정합니다.
- 배선 직후 숫자 — `route_auto`의 기본 타이밍 리포트는 crosstalk (SI)를 켠 값이라 일시적으로 크게 나빠 보일 수 있습니다. setup 판단은 `route_opt` 뒤에 합니다.
- Short — PnR 툴의 DRC와 Calibre의 규칙은 서로 달라 한쪽에만 나오는 위반이 있습니다. 최종판 기준으로는 Short를 PnR에서 먼저 0으로 만들고 넘어갑니다. 1차(흐름 검증)에서는 Short를 고칠지 기록만 할지를 미리 정해 둡니다. Short가 하나라도 있으면 멈추는 스크립트가 흐름에 있다면 특히 그렇습니다.
- DISPLAY — GUI 없이 batch로 돌릴 때는 DISPLAY를 비워 둡니다. DISPLAY가 잡혀 있으면 단계 끝에 GUI를 띄워 그림을 저장하는 단계 스크립트도 있습니다.

---

## 4. 기생 추출 — StarRC

배선마다 실제 R · C를 다시 계산하는 단계입니다. PnR 툴이 최적화 중에 쓰는 RC는 근사라서, 사인오프 타이밍과 IR 분석은 StarRC가 공정사 RC 모델로 뽑은 SPEF를 씁니다.

- **입력** — PnR이 쓴 DEF, tech LEF · 셀 LEF, 코너별 RC 모델과 층 mapping 파일
- **출력** — 코너별 SPEF
- **넘어가기 전에** — 코너마다 summary의 Error가 0이고 SPEF가 이번 run에서 새로 써졌는지 봅니다. 코너 짝 (setup 코너는 RC가 큰 모델, hold 코너는 작은 모델)은 PnR 시나리오와 같게 둡니다.
- **자세히** — [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#1-기생-추출--starrc)의 1절 (DEF에 via 정의를 같이 쓰는 이유, 코너 짝, 코너별 명령 파일 틀)

---

## 5. STA와 ECO — PrimeTime

사인오프 타이밍을 재는 단계입니다. PrimeTime이 코너마다 SPEF와 공정사 원본 `.db`로 setup · hold를 다시 계산하고, 판정은 PnR 툴의 내부 추정이 아니라 이 숫자로 합니다. 위반이 남으면 ECO로 PnR에 되돌아갑니다 (맨 위 흐름도의 고리). PrimeTime이 셀 크기 변경 · 버퍼 삽입 목록을 쓰면 IC Compiler II가 그것을 적용해 바뀐 둘레만 다시 배선하고, 그 블록으로 추출 · STA를 다시 돌립니다. ECO는 작은 잔여 위반을 닫는 도구라서, 큰 setup 위반은 합성 · RTL · 목표 주파수로 돌아가 닫습니다.

- **입력** — PnR이 쓴 STA용 netlist와 코너별 SDC, SPEF, 셀 `.db` (공정사 원본)
- **출력** — 코너별 위반 리포트, 코너별 SDF (gate-level 시뮬레이션용), ECO 변경 목록
- **넘어가기 전에** — 코너마다 로그의 진단 요약 (Diagnostics summary)에 Error가 없는지, 기생값이 안 붙은 net이 0인지 (`report_annotated_parasitics -check`) 봅니다. 위반 수는 단계 · 도구 · 코너와 SI · derate 설정을 꼬리표로 붙여 기록합니다.
- **자세히** — [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#2-sta--primetime)의 2절 (사인오프 설정, PnR이 다시 쓴 SDC, run마다 태그 붙이기)과 3절 [ECO 기초 — 위반 경로만 고치기](05-signoff-prep.md#3-eco-기초--위반-경로만-고치기) (여러 코너를 같이 보는 DMSA, 고치는 순서, 손으로 고칠 때). 리포트 숫자를 읽는 법은 [튜토리얼 4 · 타이밍 결과 읽기](04-reading-timing-results.md)에 있습니다.

---

## 6. DRC · LVS — Calibre

공정사 rule deck으로 최종 도형을 검사하는 단계입니다. DRC는 GDS 도형이 폭 · 간격 · 밀도 · 안테나 같은 공정 규칙을 지키는지, LVS는 레이아웃에서 뽑은 트랜지스터 회로가 netlist와 같은지 봅니다. PnR 툴의 tech 파일에 없는 규칙도 있으므로, PnR 툴에서 깨끗해도 판정은 Calibre로 합니다.

- **입력** — 표준셀 안 도형까지 합친 병합 GDS (`write_gds -merge_files`), LVS용 netlist를 `v2lvs`로 SPICE로 바꾸고 셀 CDL을 붙인 LVS 소스. **둘은 반드시 같은 블록에서 만듭니다.**
- **출력** — 규칙별 DRC 결과 수, LVS 판정 (`CORRECT` · `INCORRECT` · `NOT COMPARED`)
- **넘어가기 전에** — LVS가 `CORRECT`인지, DRC에서 결과가 0이 아닌 규칙이 무엇인지 봅니다.
- **자세히** — [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#4-drc--lvs--calibre)의 4절 (병합 GDS를 따로 쓰는 이유와 옵션, LVS 소스 정리, LVS가 틀렸을 때의 증상과 원인)

---

## 7. gate-level 시뮬레이션 — SDF 붙이기

지연을 붙인 netlist가 RTL과 같은 출력을 내는지 실제 입력 벡터로 확인하는 단계입니다. 셀 Verilog 모델로 netlist를 돌리고, 셀 · 배선 지연은 SDF에서 읽어 붙이며 (annotate), RTL sim 출력을 정답으로 둡니다. **통과해도 타이밍이 보증되지는 않습니다.** 벡터가 지나간 경로만 본 것이므로 타이밍 판정은 STA로 합니다.

- **입력** — 합성 또는 PnR netlist, 셀 Verilog 모델, SDF (합성 SDF 또는 사인오프 SDF), 테스트벤치와 RTL sim 정답
- **출력** — 정답과 비교한 결과, timing check 메시지, (IR용) VCD
- **넘어가기 전에** — 출력이 RTL 정답과 같고 X가 없는지, SDF annotation 리포트로 지연이 실제로 붙었는지 봅니다.
- **자세히** — [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#5-게이트-레벨-시뮬레이션)의 5절 (sim 종류별 SDF, 합성 SDF를 ideal clock으로 고치는 법과 그 검사, X와 timing check 다루기, 느린 클럭 run에서도 hold가 남는 이유)

---

## 8. IR · EM — RedHawk

전원망을 검사하는 단계입니다. 셀이 끌어 쓰는 전류 때문에 전원망의 금속 · via에서 전압이 떨어지면 (IR drop) 셀이 느려져 타이밍이 깨질 수 있고, 전류 밀도가 한도를 넘으면 (EM) 금속 · via의 수명이 줄어듭니다. RedHawk는 셀 평균 전류로 static IR과 EM을, VCD의 토글에 맞춘 셀 전류 파형으로 dynamic IR을 봅니다.

- **입력** — 전원망이 들어간 DEF, LEF와 IR용 tech 파일, 셀 lib와 셀 전류 모델 (APL), SPEF, STA timing window, VCD, 전원 입구 위치
- **출력** — static · dynamic IR과 EM 결과 (지도 · 최악 지점), 판정 줄 (PASS / FAIL)
- **넘어가기 전에** — 판정 기준은 돌리기 전에 VDD 대비 비율로 정해 두고, IR 옆에 EM도 PASS / FAIL 줄로 둡니다.
- **자세히** — [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#6-ir--em--redhawk)의 6절 (입력별 확인할 것, 실행 순서, RC 짝, 판정 지표, 결과 지도에서 원인을 좁히는 순서)

---

## 단계 사이에 넘기는 파일

| 파일 | 담긴 것 | 만드는 단계 | 받는 단계 |
|---|---|---|---|
| RTL (Verilog / VHDL) | 동작 기술 | 설계 | 합성, RTL sim |
| SDC (제약) | 클럭 · IO delay · 예외 · DRV | 설계자 | 합성, PnR |
| `.db` | 셀 타이밍 · 전력(코너별) | 라이브러리 준비 | 합성, STA |
| NDM | 셀 타이밍 + 물리 frame + tech | 라이브러리 준비 | PnR |
| 합성 netlist (`.v`) | 표준셀 연결 | 합성 | PnR, netlist sim, Formality |
| SVF | 합성 중 변환 기록 | 합성 | Formality |
| 합성 SDF | 셀 지연(ideal clock으로 편집해 사용) | 합성 | netlist sim |
| STA용 netlist (`.v`) | 신호 연결. 전원 연결과 모델 없는 physical-only 셀은 빠짐 | PnR `write_data` | STA, post-layout sim, IR |
| LVS용 netlist (`.v`) | 전원 연결과 physical-only 셀까지 포함 | PnR `write_data` | LVS |
| DEF | 셀 위치, 배선 · 전원망 도형 | PnR `write_data` | 추출, IR |
| 코너별 SDC | PnR이 다시 쓴 제약 | PnR `write_data` | STA, IR |
| filler를 뺀 DEF | ECO 셀을 놓을 빈자리 | PnR | PrimeTime ECO |
| SPEF | net마다 R · C (코너별) | StarRC | STA, IR |
| 사인오프 SDF | 코너별 셀 · 배선 지연 | PrimeTime | post-layout sim |
| ECO 변경 목록(Tcl) | 셀 크기 변경 · 버퍼 삽입 | PrimeTime | PnR |
| 병합 GDS | 배선 + 표준셀 안 도형 | PnR (표준셀 GDS 병합) | DRC, LVS |
| LVS 소스(SPICE) | `v2lvs`로 바꾼 netlist + 셀 CDL | LVS 준비 | LVS |
| STA 파일(timing window) | 셀 스위칭 시간 창 · slew | PrimeTime | IR (dynamic) |
| VCD | 신호 토글 기록 | post-layout sim | IR (dynamic) |

**PnR 결과를 다시 쓰면 그 뒤의 파일은 모두 낡은 것이 됩니다.** SPEF · STA 결과 · SDF · 시뮬레이션 · IR 입력을 다시 만들어야 하므로, 파일을 넘길 때는 시각과 '어느 블록에서 쓴 것인지'를 같이 확인합니다.

---

## 위반은 언제 보이나

같은 설계라도 단계마다 다른 가정으로 타이밍과 DRC를 계산하므로, 위반은 한꺼번에 보이지 않고 단계를 지나면서 드러납니다. [TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md)에서도 합성에서 보이지 않던 hold가 STA에서, PnR에서 보이지 않던 위반이 사인오프 추출 뒤에 나타났습니다.

| 시점 | 계산의 근거 | 여기서 보이는 것 | 아직 안 보이는 것 |
|---|---|---|---|
| 합성 | ideal clock, 추정 배선 RC | setup, 논리 깊이, 면적 | hold, 실제 skew, 실제 배선 RC |
| 배치(`place_opt`) | ideal clock + skew 예산, 추정 RC | 배치 뒤 setup, congestion, DRV | 실제 hold |
| CTS 뒤(`clock_opt_cts` · `clock_opt_opto`) | 실제 클럭 트리 | hold, 클럭 transition, 실제 skew | 신호선의 실제 배선 RC |
| 배선 뒤(`route_auto` · `route_opt`) | 실제 배선 + 툴 내부 추출 | 배선 DRC · open · 안테나, 배선 RC를 반영한 타이밍 | 공정사 RC 모델, PnR tech 파일 밖의 규칙 |
| 사인오프 추출 + STA | 공정사 RC로 다시 뽑은 SPEF, 모든 코너 | 사인오프 setup · hold, DRV | 벡터에 따른 기능 문제, IR drop의 영향 |
| Calibre | 공정사 rule deck 전체 | PnR 툴이 모르는 DRC, LVS 불일치 | — |
| gate-level 시뮬레이션 | 입력 벡터 + SDF | 초기화 · X 전파 · 비동기 경계 문제 | 벡터가 지나가지 않은 경로 |
| IR · EM | 실제 전원망 + 동작 전류 | 전압 강하, 전류 밀도 | — |

**숫자를 볼 때는 어느 단계 · 어느 도구 · 어떤 가정의 숫자인지를 같이 봐야 합니다.**

- 같은 'WNS'라도 합성 추정, PnR 내부 추정(사인오프 전), 사인오프(추출 + STA)는 서로 다른 숫자입니다. 기록할 때 단계 · 도구 · 코너를 꼬리표로 붙입니다.
- 단계 사이를 비교할 때는 clock uncertainty, RC 상태(추정 · 배선), SI · derate 설정이 같은지 먼저 봅니다. 기준이 다르면 좋아지거나 나빠진 것처럼 보이기만 할 수 있습니다.
- 위반이 처음 보인 단계와 원인이 있는 단계는 다를 수 있습니다. 합성에서 이미 보인 큰 setup 위반은 PnR이나 ECO에서 닫히지 않으므로 합성 · RTL · 목표 주파수로 돌아가야 하고, 사인오프에서 처음 보인 작은 위반은 ECO로 정리합니다.

---

## 첫 번째 pass — 고치기 전에 끝까지 한 번

새 공정이나 새 설계로 흐름을 처음 세울 때는, 단계마다 위반을 다 잡고 넘어가려 하기보다 **먼저 흐름을 끝까지 한 번 뚫는 편이 낫습니다.** 1차는 '흐름 검증', 다음 판은 '최종판'으로 나눕니다.

이렇게 나누는 이유는 세 가지입니다.

1. 뒤 단계 스크립트(추출 · STA · ECO · DRC / LVS · 시뮬레이션 · IR)의 문제는 그 단계에 실제로 도착해야 드러납니다. 앞에서 오래 다듬다가 뒤에서 막히면 그만큼 늦게 알게 됩니다.
2. 앞쪽(RTL · 합성 · floorplan)을 바꿔야 닫히는 위반은 뒤에서 아무리 고쳐도 최종판에서 다시 해야 합니다.
3. 끝까지 가 보면 모든 단계의 문제 목록이 한 번에 모입니다. 이 목록으로 최종판을 시작하기 전에 무엇을 바꿀지 정할 수 있습니다.

| | 1차(끝까지 한 번) | 최종판 |
|---|---|---|
| 목표 | 모든 단계 스크립트가 끝까지 돌고 결과 파일을 내는지 검증 | 위반 없이 끝까지 |
| 위반 처리 | DRC · LVS · 타이밍 위반은 고치지 않고 수와 위치를 기록 | 모두 잡고 반복 |
| 1차에도 고치는 것 | 흐름을 멈추거나, 다음 단계가 읽을 결과를 비게 하거나 깨뜨리는 문제. Short는 고칠지 기록만 하고 넘길지를 시작 전에 정함 (Short에서 멈추는 스크립트가 흐름에 있을 때는 특히) | — |
| 끝 기준 | 단계마다 정상 종료, 결과 파일 생성, 위반 기록 | DRC 0 · LVS CORRECT · STA setup / hold 0 · IR / EM 기준 통과 · gate-level 시뮬레이션 통과 |

1차에도 고쳐야 하는 문제는 결과를 비게 하거나 망가뜨릴 수 있는 것들입니다. 예를 들어 존재하지 않는 블록에서 시작하도록 된 설정(결과가 빈 채로 다음 단계로 넘어감), 추출 툴이 읽지 못하는 DEF, 채운 뒤 배선과의 위반을 검사하지 않는 필러 단계가 그렇습니다 (차례로 [튜토리얼 3 · ICC2 Reference Methodology](03-icc2-rm-run-and-check.md#6-마커-파일은-성공의-증거가-아니다)의 6절, [튜토리얼 5 · 사인오프 준비](05-signoff-prep.md#def에-via-정의를-같이-쓰기)의 1절, [튜토리얼 2 · 다른 공정으로 백엔드 흐름 옮기기](02-porting-a-backend-flow.md#6-필러도-채운-뒤-검사하기)의 6절).

최종판을 시작하기 전에는 1차에서 모은 항목을 점검 목록으로 만들어 하나씩 확인합니다. 혼자 정할 수 없는 사양 값이 있다면 이때 관련된 사람과 함께 확정합니다. 이미 돌던 흐름을 다른 공정으로 옮길 때 1차에서 무엇을 찾게 되는지는 [튜토리얼 2 · 다른 공정으로 백엔드 흐름 옮기기](02-porting-a-backend-flow.md)에서 다룹니다.

---

## 단계 판정 습관

어느 툴이든 다음 단계로 넘어가기 전에 같은 습관으로 확인하면 실수가 줄어듭니다.

1. 완료 표시, 로그, 결과 파일을 같이 봅니다. 완료 표시 파일이나 마지막 줄 하나로 성공이라고 하지 않습니다.
2. 0이 아니라 기준과 비교합니다. 정상 run에도 남는 Error · Warning이 있으므로 같은 단계의 기준 run과 메시지 ID별로 비교합니다.
3. grep은 줄 앞에 고정합니다. 로그에 스크립트 원문이 찍히므로 고정하지 않으면 스크립트 안의 문자열까지 셉니다.
4. 한 번에 하나만 띄우고, 결과를 지우는 정리 명령(clean류)은 무엇을 지우는지 확인한 뒤에 씁니다.
5. 숫자를 남길 때는 단계 · 도구 · 코너를 같이 적습니다.

---

## 용어

| 용어 | 뜻 |
|---|---|
| WNS · TNS · NVE | 가장 나쁜 slack · 음수 slack의 합 · 위반 endpoint 수 |
| MCMM | multi-corner multi-mode. 여러 코너 · 모드를 시나리오로 두고 동시에 분석 · 최적화 |
| PVT | process · voltage · temperature. 라이브러리 코너를 정하는 세 조건 |
| OCV | on-chip variation. 같은 칩 안의 지연 편차를 derate로 반영 |
| CTS | clock tree synthesis. 클럭을 모든 flip-flop에 고르게 나눠 주는 버퍼 트리 만들기 |
| CCD | concurrent clock and data optimization. 클럭 도착을 일부러 당기거나 늦추는 useful skew를 데이터 경로 최적화와 함께 함 |
| NDR | non-default rule. 클럭처럼 중요한 net을 기본보다 넓은 폭 · 간격으로 까는 배선 규칙 |
| GRC | global routing cell. global route가 배선 수요와 용량을 세는 격자 칸. overflow는 수요가 용량을 넘은 칸 |
| DRV | design rule violation. max transition · capacitance · fanout 위반 |
| ECO | engineering change order. 다 만든 레이아웃을 국소적으로 고치기 |
| SI | signal integrity. 여기서는 이웃 배선 사이 crosstalk로 바뀌는 지연 |
| CRPR | clock reconvergence pessimism removal. launch · capture 클럭이 공유하는 구간에서 생기는 비관적 차이를 빼기 |
| site | 표준셀을 놓는 행의 최소 칸 |
| 블록 label | 같은 블록을 단계마다 따로 저장할 때 붙이는 이름 |
| LEF | 셀 크기 · 핀 · 배선 금지 영역과 층 · via 규칙을 담은 물리 추상 |
| DEF | 배치 · 배선 결과(셀 위치, 배선 · 전원망 도형) |
| SPEF | net마다 기생 R · C |
| SDF | 셀 · 배선 지연. 시뮬레이션에 붙여 씀 |
| NDM | IC Compiler II의 라이브러리 · 설계 데이터 형식(New Data Model) |

---

## 다음 튜토리얼

| # | 튜토리얼 | 다루는 것 |
|---|---|---|
| 2 | [다른 공정으로 백엔드 흐름 옮기기 — 체크리스트](02-porting-a-backend-flow.md) | 이미 돌던 흐름을 다른 공정으로 옮길 때 바꿔야 하는 곳 |
| 3 | [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md) | 단계를 띄우는 법, 성공 판정, 기준 run과 비교하는 법 |
| 4 | [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md) | `report_qor` · `report_timing` 숫자를 읽는 법 |
| 5 | [사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM](05-signoff-prep.md) | 추출 · STA · DRC / LVS · 시뮬레이션 · IR을 돌리기 전에 준비할 것 |

---

← [디지털 백엔드 튜토리얼](README.md) · [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md) · [TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md)
