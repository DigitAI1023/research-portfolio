# 사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM

**튜토리얼 5 · PnR이 끝난 블록을 사인오프 툴로 다시 측정하기**

PnR 툴 안에서 보는 타이밍 · DRC · LVS는 빠른 추정이거나 근사입니다. 최종 판정은 사인오프 툴로 다시 합니다. 배선의 기생 R · C를 공정사 모델로 다시 뽑고 (StarRC), 그 값으로 타이밍을 다시 계산하고 (PrimeTime), 실제 도형으로 공정 규칙과 회로 일치를 확인하고 (Calibre), 지연을 붙인 netlist로 기능을 보고 (Questa), 전원망의 전압 강하와 전류 밀도를 봅니다 (RedHawk).

이 페이지는 단계마다 **무엇을 넣고, 무엇을 보고 통과로 판단하며, 처음 돌릴 때 어디서 걸리는지**를 정리한 것입니다. TSMC 28 nm에서 쓰던 원래 흐름을 Samsung 28 nm로 옮기는 작업 ([Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md))을 하면서 정리했고, 단계마다 어디까지 돌렸는지는 그 페이지에 적었습니다. 공정 · 라이브러리 · 설계 고유의 이름과 값은 빼고 일반적인 형태로 적었습니다.

**사용 도구** — Synopsys IC Compiler II · StarRC · PrimeTime · Siemens Calibre · Questa · Ansys RedHawk

| | |
|---|---|
| 다루는 단계 | 기생 추출 → STA → ECO → DRC / LVS → 게이트 레벨 시뮬레이션 → IR / EM |
| 앞 튜토리얼 | 튜토리얼 3 · [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md)<br>튜토리얼 4 · [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md) |

---

## 전체 흐름

```mermaid
flowchart TD
  P["PnR 마지막 블록"] --> S["Short 관문<br/>check_routes"]
  S --> W["write_data<br/>netlist · DEF · SDC"]
  W --> X["기생 추출 · StarRC<br/>코너별 SPEF"]
  X --> T["STA · PrimeTime<br/>위반 표 · 코너별 SDF"]
  T -->|"위반 있음"| E["ECO<br/>PT 처방 → PnR 적용"]
  E --> S
  T -->|"위반 0 또는 기록"| G["병합 GDS"]
  G --> C["DRC / LVS · Calibre"]
  W -->|"LVS netlist"| C
  T -->|"SDF"| Q["게이트 레벨 시뮬레이션<br/>Questa"]
  Q -->|"VCD"| R["IR / EM · RedHawk"]
  W -->|"DEF · netlist"| R
```

ECO 고리는 위반이 0이 되거나 더 줄지 않을 때까지 되풀이합니다. 위반이 커서 ECO로 닫히지 않으면 합성 · RTL 단계로 돌아갑니다 ([3절의 'ECO로 안 되는 것'](#eco로-안-되는-것)).

---

## 0. 시작 전 — 넘길 조건과 내보낼 파일

이 흐름에서 사인오프 툴은 PnR 툴이 내보낸 파일로 블록을 다시 측정합니다. 그래서 넘기기 전에, 블록이 넘길 만한 상태인지와 내보낸 파일이 모두 같은 블록에서 나왔는지를 먼저 확인합니다.

PnR 마지막 단계가 성공했는지는 마커 파일이 아니라 로그의 마지막 줄, `^Error` 줄 수, 로그 끝 메시지 요약표 (print_message_info)로 판단합니다 ([튜토리얼 3 · 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md)). 그다음 관문이 하나 더 있습니다. 블록을 읽기 전용으로 열어 `check_routes`의 Short (서로 다른 net의 도형이 닿은 것)를 셉니다. Short는 사인오프 툴로 가기 전에 PnR 툴에서 0으로 만드는 것이 원칙입니다. 최종판에서는 Short가 하나라도 남은 블록을 사인오프로 넘기지 않고, 0일 때만 write_data로 갑니다. 1차처럼 흐름 검증이 목적이면 고칠지 기록만 할지를 미리 정합니다 ([튜토리얼 1의 '첫 번째 pass' 절](01-backend-flow-overview.md#첫-번째-pass--고치기-전에-끝까지-한-번)). write_data를 먼저 했다면 같은 블록을 열어 같은 검사를 하고, Short가 0일 때만 내보낸 파일을 씁니다.

write_data는 PnR 라이브러리 안에만 있는 블록을 다른 툴이 읽는 파일로 내보냅니다.

| 산출물 | 담긴 것 | 쓰는 곳 |
|---|---|---|
| 신호 netlist `<block>.pt.v.gz` | 신호 연결. 셀 모델에 모듈이 없는 physical-only 셀은 빠짐 | STA · 게이트 레벨 시뮬레이션 · IR |
| LVS netlist `<block>.lvs.v.gz` | 전원 연결과 physical-only 셀 (filler · tap · endcap)까지 | LVS 소스 |
| DEF | 배치 · 배선 | 기생 추출 · IR |
| 코너별 SDC | PnR 툴이 다시 쓴 제약 | STA · IR |
| GDS | 배선과 셀 자리만, 표준셀 안 도형 없음 | 쓰지 않음 → 병합 GDS를 따로 ([4절](#입력-1--병합-gds)) |

**사인오프 입력은 모두 같은 블록 (같은 시점에 저장한 PnR 결과)에서 나와야 합니다.** PnR 블록이 바뀌면 (ECO · 배선 정리 뒤) write_data부터 추출 · STA · SDF · 병합 GDS까지 다시 합니다. SDF와 netlist는 시각을 비교하고 (아래), 병합 GDS와 LVS netlist는 각각 어느 블록 (단계별로 저장한 블록 이름)에서 썼는지 기록해 같은지 비교합니다. md5는 어떤 파일로 돌렸는지 남기는 기록용입니다.

```bash
# SDF가 netlist보다 오래되었으면 멈춤 (write_data를 다시 했으면 STA부터 다시)
[ <block>_<corner>.sdf -nt <block>.pt.v.gz ] || { echo "SDF older than netlist: rerun STA"; exit 1; }
md5sum <block>.pt.v.gz <block>_<corner>.sdf > inputs.md5
```

---

## 1. 기생 추출 — StarRC

PnR 툴 안의 RC는 빠른 추정입니다. 사인오프에서는 공정사가 준 RC 모델 (nxtgrd: 금속 두께 · 간격 · 유전율 · 온도 계수)로 모든 net의 R · C를 다시 뽑아 코너마다 SPEF를 씁니다.

| 넣는 것 | 내용 | 확인할 것 |
|---|---|---|
| tech LEF · 셀 LEF | 층 · via · 셀 모양 | DEF가 부르는 via가 모두 정의돼 있는지 (아래) |
| DEF | 배치 · 배선 | 측정할 블록에서 나온 것인지 |
| mapping 파일 | LEF / DEF 층 이름 ↔ RC 모델 층 이름 | 같은 metal stack용인지 |
| RC 모델 | 코너별 nxtgrd | 코너 짝 (아래) |
| 온도 | 코너 온도 | RC 모델의 온도 계수로 배선 저항을 이 온도로 보정 |

### DEF에 via 정의를 같이 쓰기

**DEF 배선이 부르는 via가 추출용 LEF에 없으면 StarRC가 DEF를 읽지 못합니다.** LEF/DEF 방식의 StarRC는 via 모양을 DEF의 `VIAS` 절이나 tech LEF에서 찾습니다. 그런데 PnR 툴이 쓰는 via 이름은 PnR 툴의 tech 파일에서 온 것이라, 추출에 쓰는 tech LEF에 없을 수 있습니다. DEF를 쓸 때 via 정의를 같이 넣으면 됩니다.

```tcl
write_def -include_tech_via_definitions <run_dir>/<block>.def
```

```bash
grep -m1 '^VIAS' <run_dir>/<block>.def    # VIAS 개수가 늘었는지
```

빠진 via를 보충 LEF로 메울 수도 있지만, 배선이 바뀌어 새 via가 생기면 보충 LEF도 다시 만들어야 합니다. DEF가 자기가 쓰는 via를 스스로 정의하면 따로 손볼 것이 없습니다. 같은 DEF를 IR 분석에도 쓰므로 거기서도 같은 방식으로 씁니다.

### 코너 짝

| STA에서 판정하는 것 | 짝지을 추출 RC | 이유 |
|---|---|---|
| setup | RC가 큰 쪽 (worst) | 배선 지연이 가장 길 때를 봄 |
| hold | RC가 작은 쪽 (best) | 배선 지연이 가장 짧을 때를 봄 |

실제 사인오프에서는 C가 가장 큰 코너와 가장 작은 코너도 봅니다. 배선이 짧아 C가 지연을 좌우하는 경로는 RC가 가장 큰 코너보다 C가 가장 큰 코너에서 더 느릴 수 있습니다.

PnR의 MCMM (multi-corner multi-mode: 코너 · 모드별 시나리오를 동시에 분석) 시나리오와 같은 짝을 쓰면 PnR 숫자와 사인오프 숫자를 나란히 비교할 수 있습니다. 코너 파일끼리는 RC 모델 · 온도 · 출력 이름 · 작업 폴더 (`STAR_DIRECTORY`)만 다르게 둡니다.

<details>
<summary>코너별 StarRC 명령 파일 틀</summary>

```text
BLOCK:                 <block>
LEF_FILE:              <abs>/tech.lef <abs>/cells.lef
TOP_DEF_FILE:          <abs>/<block>.def
MAPPING_FILE:          <abs>/<layer_map>
TCAD_GRD_FILE:         <abs>/<rc_model_of_corner>.nxtgrd
OPERATING_TEMPERATURE: <corner_temperature>
STAR_DIRECTORY:        run_<corner>
NETS:                  *
EXTRACTION:            RC
COUPLE_TO_GROUND:      NO
POWER_NETS:            VDD VSS
NETLIST_FORMAT:        SPEF
NETLIST_FILE:          ./outputs/<block>_<corner>.spef
```

</details>

- `COUPLE_TO_GROUND: NO`는 coupling C를 ground로 합치지 않고 남깁니다. STA에서 crosstalk (SI)를 보려면 필요합니다.
- 입력 파일 경로는 절대 경로로 씁니다. IR 분석 스크립트처럼 다른 폴더에서 이 명령 파일을 고쳐 다시 쓰는 단계가 있으면 상대 경로가 거기서 깨집니다.
- 코너마다 `STAR_DIRECTORY`를 따로 두어야 여러 코너를 동시에 돌려도 작업 파일을 서로 덮어쓰지 않습니다.

### 끝난 뒤 확인

| 확인 | 어디서 | 기준 |
|---|---|---|
| 툴 에러 | 코너마다 summary 파일 (`<block>.star_sum`)의 Error 줄 | 0 |
| 출력 | SPEF 파일 시각 | 이번 run에서 새로 써짐 |
| 연결 | SPEF의 net (`*D_NET`) 수 | 코너끼리 같고, STA annotation에서 빠진 net 없음 |

추출 스크립트가 무엇에서 멈추는지도 읽어 둡니다. SPEF가 새로 써지지 않았을 때만 멈추고 summary의 Error 수는 화면에 찍기만 하는 스크립트도 있습니다. 그 숫자를 눈으로 보지 않으면 Error가 있는 SPEF로 STA까지 갑니다.

---

## 2. STA — PrimeTime

PnR 툴의 타이밍은 툴 안의 RC 추정으로 계산한 값입니다. 사인오프에서는 PrimeTime이 코너마다 StarRC의 SPEF와 공정사 원본 셀 라이브러리로 setup · hold를 다시 계산합니다. 결과는 위반 표와, 게이트 레벨 시뮬레이션에 쓸 SDF입니다. 리포트를 읽는 법은 [튜토리얼 4 · 타이밍 결과 읽기](04-reading-timing-results.md)에 있습니다.

### 코너마다 같은 틀

<details>
<summary>코너별 PrimeTime 스크립트 틀</summary>

```tcl
# sta_<corner>.tcl
set link_library "* <foundry_lib_of_corner>.db"
read_verilog <run_dir>/<block>.pt.v.gz
current_design <block>
link_design
read_sdc <run_dir>/<block>_<corner>.sdc
read_parasitics -format SPEF <run_dir>/<block>_<corner>.spef
set_propagated_clock [all_clocks]

redirect -file reports/annotated_<corner>.rpt     {report_annotated_parasitics -check}
redirect -file reports/check_timing_<corner>.rpt  {check_timing}
redirect -file reports/coverage_<corner>.rpt      {report_analysis_coverage}
redirect -file reports/global_timing_<corner>.rpt {report_global_timing}
redirect -file reports/constraint_<corner>.rpt    {report_constraint -all_violators}
write_sdf -version 2.1 -context verilog outputs/<block>_<corner>.sdf
```

</details>

- 라이브러리는 PnR용으로 만든 사본이 아니라 공정사가 준 원본 `.db`를 코너별로 씁니다.
- 클럭 주기는 PnR과 같은 파일에서 읽습니다. 주기를 바꿀 때 한 곳만 고치면 됩니다.

### 사인오프 설정

| 항목 | PnR에서 | 사인오프에서 |
|---|---|---|
| clock uncertainty | CTS 전에는 skew 추정까지 포함 | propagated clock으로 실제 skew를 보므로 jitter + margin만 |
| max transition | 여유를 두려고 더 빡빡한 목표 | 사인오프 한계로 다시 설정 (쓴 값을 기록) |
| SI (crosstalk) · CRPR | 단계마다 다름 | 켰는지 껐는지를 결과와 함께 기록 |

- CRPR (clock reconvergence pessimism removal)은 launch · capture 클럭이 공유하는 트리 구간에서 생기는 비관을 빼는 설정입니다 ([튜토리얼 4의 8.2절 CRPR과 derate](04-reading-timing-results.md#82-crpr과-derate)).
- SI를 끈 숫자에는 crosstalk 몫이 빠져 있습니다. 긴 net을 작은 셀이 구동하는 곳에서 crosstalk 지연이 커지므로, 최종 사인오프는 SI를 켜고 봅니다.
- PnR 툴이 다시 쓴 SDC는 원본과 같지 않을 수 있습니다. 예를 들어 multicycle 예외가 다시 쓰이면서 줄 수가 달라질 수 있습니다. 원본의 예외 (multicycle · false path)와 비교하고, 필요하면 원본 예외를 PT에서 다시 읽습니다.
- false path로 뺀 경로는 PT도 보지 않습니다. 입력 → 레지스터를 false path로 두면 그 경로의 hold도 아무도 보지 않습니다. 정말 타이밍과 무관한 입력만 false path로 두고, 나머지 입력은 입력 지연으로 제약해 PT가 setup · hold를 보게 합니다.
- PnR 툴이 무시하는 제약도 있습니다. 예를 들어 PnR 툴이 `set_max_fanout`을 무시한다는 메시지 (CSTR-011)가 나오면, 그런 항목은 PT에서 봅니다.

### 끝난 뒤 확인

| 확인 | 어디서 | 기준 |
|---|---|---|
| 툴 에러 | 로그의 `Diagnostics summary`와 `stopped at line ... due to error` | 에러 0 · 멈춘 줄 없음 |
| 기생 annotation | `report_annotated_parasitics -check` (코너마다 파일로 보존) | 빠진 net 없음 |
| 검사 범위 | `check_timing` · `report_analysis_coverage` | 제약이 안 걸린 endpoint 확인 |
| setup · hold | `report_global_timing` | 코너별 WNS · TNS · 위반 수 |
| DRV (design rule violation: max transition · capacitance · fanout) | `report_constraint -all_violators` | max_transition · max_capacitance를 따로 |

**판정은 스크립트 종료값이나 요약 grep이 아니라 원본 로그 · 리포트로 합니다.**

- 스크립트가 PT의 에러 수를 보고 멈추지 않으면 PT가 실패해도 종료값은 0입니다. 마지막 줄이 `... | tee`이면 요약 단계의 실패까지 가려집니다. 코너마다 로그의 에러 수를 세어 0이 아니면 `exit 1` 하고, 파이프에는 `set -o pipefail`을 함께 씁니다.
- 요약 스크립트의 annotation 줄이 실제 결과가 아니라 안내 메시지만 잡고 있을 수 있습니다. 기생값이 다 붙었는지는 보존한 annotation 리포트를 직접 열어 봅니다.
- setup · hold 위반 수에는 DRV가 들어가지 않습니다. 부하가 없는 출력 핀의 min_capacitance처럼 실제로는 문제가 아닌 위반도 있으니, 원인을 확인한 뒤 기록합니다.
- PnR 툴의 타이밍과 PT 숫자는 어느 쪽으로든 다를 수 있습니다. 판정은 PT로 합니다.

### run마다 태그 붙이기

같은 블록을 여러 번 측정합니다 (첫 측정, ECO 라운드마다, 마지막 정리 뒤). 툴은 `reports/`와 출력 파일을 매번 덮어쓰므로 run마다 태그를 붙여 따로 남깁니다.

```bash
TAG=$1                                 # r0 = 첫 측정, r1 · r2 = ECO 라운드, final
for c in <corner_list>; do
  log=log/pt_${c}_${TAG}.log
  pt_shell -f sta_$c.tcl > $log 2>&1
  grep -E "Diagnostics summary|stopped at line" $log
  n=$(grep -c '^Error' $log)
  [ "$n" -eq 0 ] || { echo "$c: $n errors"; exit 1; }    # 에러가 있으면 멈춤
done
rm -rf reports_$TAG && cp -rp reports reports_$TAG    # 다음 run이 reports/를 덮어써도 남음
```

- 추출도 같습니다. 코너별 summary와 로그를 태그를 붙여 복사해 둡니다.
- 모든 코너의 setup · hold 위반 수를 더한 한 줄을 태그별 요약 파일 끝에 쓰면, ECO를 반복할 때 수렴 판단에 바로 쓸 수 있습니다.
- SDF도 이 run의 산출물이므로, 블록이 바뀌면 STA를 다시 돌려 새로 씁니다 ([0절](#0-시작-전--넘길-조건과-내보낼-파일)).

---

## 3. ECO 기초 — 위반 경로만 고치기

PnR을 처음부터 다시 돌리면 이미 닫힌 경로의 타이밍까지 다시 바뀝니다. ECO는 다 만든 레이아웃을 크게 흔들지 않고 위반 경로만 국소적으로 고치는 것입니다. PT가 어느 셀을 키우고 (`size_cell`) 어디에 버퍼 · 지연 셀을 넣을지 (`insert_buffer`)를 Tcl 처방으로 쓰고, PnR 툴이 그것을 적용한 뒤 (`place_eco_cells` → `route_eco`) 바뀐 둘레만 다시 배선합니다. 그 블록을 다시 측정해 위반이 0이 될 때까지 되풀이합니다.

```mermaid
flowchart LR
  A["측정<br/>추출 + STA"] -->|"위반 있음"| B["처방<br/>PT, 여러 코너 동시"]
  B --> C["적용<br/>place_eco_cells · route_eco"]
  C --> D["Short 관문"]
  D --> A
  A -->|"위반 0 · 더 줄지 않음"| F["다음 단계"]
```

### 여러 코너를 같이 본다

**한 코너만 보고 hold를 고치면 다른 코너의 setup이 깨질 수 있습니다.** 빠른 코너에서 hold를 맞추려고 넣은 지연 셀은 느린 코너에서 훨씬 더 느려져 같은 경로의 setup 여유를 먹고, flop 출력의 분기점에 넣으면 그 분기를 지나는 다른 긴 경로까지 늦춥니다. 그래서 여러 시나리오를 동시에 띄우는 DMSA (distributed multi-scenario analysis)로 처방을 만들고, 고치는 순서도 정해 둡니다.

| 순서 | 명령 (예) | 지키는 것 |
|---|---|---|
| 1 | `fix_eco_drc -type max_transition` | – |
| 2 | `fix_eco_drc -type max_capacitance` | – |
| 3 | `fix_eco_timing -type setup` | `-hold_margin`으로 hold 여유 |
| 4 | `fix_eco_timing -type hold` | `-setup_margin`으로 setup 여유 |

물리 정보를 줄 때는 네 명령 모두에 `-physical_mode open_site`를 붙입니다 (아래).

### PT가 빈 자리를 알게 한다

- PT는 물리 정보 없이도 셀 크기 조정 · 버퍼 삽입 처방을 쓸 수 있지만, 그러면 놓을 자리는 PnR 툴이 찾아야 합니다. 빈 자리와 배선 영향을 고려한 처방을 만들려면 `set_eco_options`로 tech LEF · site 정의 · 셀 LEF와 배치 DEF를 주고, `fix_eco_drc` · `fix_eco_timing`에 `-physical_mode open_site`를 붙여 빈 자리에만 넣게 합니다.
- filler로 꽉 찬 DEF를 주면 PT가 놓을 자리를 찾지 못합니다. filler를 뺀 배치 DEF를 따로 만들어 주고, 이 DEF는 netlist와 같은 블록에서 만듭니다.
- 클럭 트리 셀과 net은 `set_dont_touch`로 막습니다. 클럭 트리를 모은 결과가 비어 있으면 보호 없이 처방하게 되므로 그때는 멈추게 합니다.
- 공정을 옮기면 site 정의 · 셀 LEF · 버퍼 / 지연 셀 목록 · filler 이름 패턴을 모두 새 라이브러리에 맞춥니다. filler를 지우고 다시 채우는 이름 패턴이 무엇을 잡는지 셀 목록으로 확인합니다. 다시 채우는 패턴이 아무것도 못 잡으면 (`Nothing matched`) 적용 단계가 멈춥니다.

### 반복과 멈춤

적용 뒤에는 Short 관문 → 추출 → STA를 다시 하고, 위반 수가 줄었는지 봅니다. 멈추는 조건을 미리 정해 둡니다.

- 위반 0
- 처방 0건
- 위반이 줄지 않음
- 정한 라운드 수에 도달
- 에러 (PnR 툴 비정상 종료, `Nothing matched`, Short)

위반이 0이 된 뒤 남은 배선 DRC는 `route_detail -incremental true`로 정리합니다. 몇 번 돌려도 줄지 않으면 멈추고 직전 상태를 쓰며, 정리한 블록은 다시 측정합니다.

### 손으로 고칠 때

자동 ECO가 못 고친 hold는 손으로 지연 셀을 넣기도 합니다. 이때는 위반 끝점의 D 핀 바로 앞에 넣습니다. 앞 flop의 Q 출력 분기점에 넣으면 위에서 본 것처럼 그 분기를 지나는 다른 경로까지 늦어져 setup이 깨질 수 있습니다. 넣기 전에 그 경로의 setup 여유를 먼저 봅니다.

### ECO로 안 되는 것

ECO는 작은 잔여 위반을 닫는 도구입니다. 잔여 setup 위반이 크면 셀 크기 조정과 버퍼 삽입만으로는 수렴하지 않습니다. 그때는 ECO 고리를 돌리지 않고 합성 제약과 RTL 구조에서 닫습니다.

---

## 4. DRC / LVS — Calibre

PnR 툴도 배선 DRC와 연결 검사를 하지만, PnR 툴의 tech 파일은 공정 규칙을 다 담지 않습니다. 그래서 사인오프 판정은 공정사 룰 덱으로 Calibre에서 합니다.

- DRC — GDS 도형만 보고 폭 · 간격 · 겹침 · 밀도 · 안테나 규칙을 지키는지 봅니다.
- LVS — 레이아웃에서 뽑은 트랜지스터 회로와 소스 netlist의 회로가 같은지 봅니다. 결과는 CORRECT / INCORRECT / NOT COMPARED입니다.

```mermaid
flowchart LR
  B["PnR 마지막 블록"] --> L["LVS netlist"]
  B --> G["병합 GDS"]
  L --> S["소스 정리 + v2lvs<br/>셀 회로 CDL"]
  G --> D["Calibre DRC"]
  G --> V["Calibre LVS"]
  S --> V
  D --> DS["DRC summary"]
  V --> VR["LVS report"]
```

### 입력 1 — 병합 GDS

write_data가 쓰는 GDS에는 표준셀 안 도형이 없습니다. PnR 라이브러리가 셀을 LEF 수준의 abstract로만 가지고 있기 때문입니다. Calibre는 셀 안까지 봐야 하므로 표준셀 GDS를 합친 GDS를 따로 만듭니다.

```tcl
write_gds -hierarchy all -long_names -output_pin all \
          -layer_map_format icc2 -layer_map <stream_layer_map> \
          -units <db_units_per_um> \
          -merge_files <std_cell.gds> <run_dir>/<block>_merged.gds
```

| 옵션 | 뜻 |
|---|---|
| `-merge_files` | 표준셀 GDS를 합침 |
| `-output_pin all` | 핀 텍스트를 씀 → LVS가 net 이름으로 읽음 |
| `-layer_map` | PnR 층 → GDS 층 번호 (공정사 stream map) |
| `-units` | GDS 좌표의 해상도 (µm당 정수 단위 수). 합치는 표준셀 GDS와 단위가 맞는지 확인 |

- batch에서는 병합 쓰기가 끝나기 전에 툴이 닫혀 파일이 잘릴 수 있습니다. 끝 표시와 파일 크기를 확인한 뒤 씁니다.
- LVS 소스는 이 GDS와 같은 블록에서 나온 LVS netlist여야 합니다 ([0절](#0-시작-전--넘길-조건과-내보낼-파일)).

### 입력 2 — LVS 소스 정리

PnR이 쓴 LVS netlist (Verilog)를 `v2lvs`로 SPICE로 바꾸고, 공정사가 셀 라이브러리와 같이 준 셀 회로 파일 (CDL, 셀마다 `.SUBCKT` 하나에 안의 트랜지스터를 적은 파일)을 붙입니다. 그 전에 정리할 것이 있습니다.

| 할 일 | 왜 | 안 하면 |
|---|---|---|
| physical-only 셀 (filler · tap · endcap)을 소스에서 빼거나 덱에서 거름 | 소스에만 있고 레이아웃에서 뽑은 회로에는 트랜지스터가 없음 | CDL에 정의가 없는 셀이 소스에 남아 NOT COMPARED |
| 실제 소자가 있는 셀 (decap filler 등)은 남김 | 레이아웃에 소자가 있음 | 소자 수 불일치 |
| bulk / well 핀을 전원 · 접지에 연결 | CDL 셀에 well 핀이 따로 있으면, PnR netlist에는 그 핀이 없음 | 셀마다 떠 있는 net → net 수가 크게 다름 → INCORRECT |

```bash
v2lvs -v <block>_lvs_clean.v -o source.spi -s <cells.cdl> -s0 VSS -s1 VDD
```

`-s`는 셀 회로 파일을 include하고, `-s0` · `-s1`은 Verilog 상수 0 · 1을 연결할 net 이름입니다.

### 덱 설정과 DRC 첫 결과

- 덱에 여러 metal stack과 검사 종류 (칩 / 블록)의 규칙이 같이 들어 있으면, 어느 stack인지와 블록 단독 검사인지를 덱 변수로 알려 줍니다.
- 덱 설정: top cell (`LAYOUT PRIMARY` · `SOURCE PRIMARY`)을 블록 이름으로 바꿉니다 (DRC · LVS 공통, `SOURCE PRIMARY`는 LVS만). `"*"`로 두면 병합 GDS 안의 표준셀 하나를 top으로 잡아, 엉뚱한 셀만 검사하고 금방 끝나 버립니다. DRC가 너무 빨리 깨끗하게 끝나면 top부터 의심합니다.
- 결과는 `TOTAL DRC Results Generated`와 규칙별 `RULECHECK ... TOTAL Result Count`로 봅니다. 밀도 · 안테나 결과는 따로 파일로 남깁니다.

덱이 블록 단독 검사에서도 밀도 (density) 규칙을 켜 두면, metal fill 없는 블록 DRC에는 밀도 위반이 많이 나올 수 있습니다. 밀도 규칙이 켜져 있는지 덱 스위치부터 확인합니다. 켜져 있다면 블록 단독에는 fill이 없으니 예상된 결과이고, 보통 여러 층의 밀도 규칙이 함께 걸립니다. 다만 공정을 옮긴 첫 DRC에는 PnR tech 파일에 없는 규칙의 위반도 많이 나올 수 있으므로 (아래), 규칙별 개수를 기록하고 밀도 외의 규칙을 하나씩 확인합니다. metal fill을 블록에서 넣을지 칩 top에서 넣을지는 칩 흐름에 따라 정합니다.

PnR 툴에서 깨끗해도 Calibre에서만 나오는 위반이 있습니다. PnR tech 파일에 없는 규칙은 PnR 툴의 배선 DRC 정리가 보지 못합니다. 이런 위반은 원인에 맞는 방법으로 따로 고칩니다. 배선 간격 위반은 해당 net을 다시 배선하면 풀리지만, 배치에서 생긴 위반은 다시 배선해도 풀리지 않고 배치 쪽을 고쳐야 합니다.

### LVS가 틀렸을 때

LVS가 틀리면 report에 나온 증상으로 원인을 좁힙니다. 흔히 보이는 경우는 다음과 같습니다.

| 증상 | 원인 |
|---|---|
| NOT COMPARED | CDL에 `.SUBCKT`가 없는 셀이 소스에 남음 · 상수 포트가 tie 셀 없이 전원 rail에 직접 붙어 text short |
| INCORRECT, net 수가 크게 다름 | bulk / well 핀 미연결 |
| 많은 포트가 한꺼번에 connectivity error | 버스 비트 이름 형식 불일치 (`[n]` ↔ `<n>`). GDS를 GUI로 다시 내보낼 때 바뀌기도 함 |
| 포트 라벨이 net 이름으로 안 읽힘 | 라벨이 덱이 읽는 층 · 종류에 있지 않음 → 라벨을 옮기는 단계가 필요 |

상수 핀은 tie 셀을 거쳐 묶여야 합니다. 배치가 끝난 뒤 '전원 net에 직접 붙은 신호 핀 수 = 0'을 점검해 두면 LVS 전에 잡을 수 있습니다.

### 결과 보는 법

```bash
grep "TOTAL DRC Results Generated" <drc_summary>
grep -E "^RULECHECK .*TOTAL Result Count = [1-9]" <drc_summary>    # 0이 아닌 규칙만
grep -A8 "OVERALL COMPARISON RESULTS" <lvs_report>
grep -E "^ *(Ports|Nets|Instances):" <lvs_report> | head -6
```

---

## 5. 게이트 레벨 시뮬레이션

**시뮬레이션은 기능 확인이고, 타이밍 판정은 STA입니다.** 지연을 붙인 시뮬레이션이 통과해도 그 입력 벡터가 지나간 경로만 본 것입니다. 모든 경로 · 코너의 setup · hold는 STA만 봅니다. clock uncertainty 같은 STA의 여유도 SDF에는 들어가지 않습니다.

| 종류 | netlist | 지연 (SDF) | 확인하는 것 |
|---|---|---|---|
| RTL sim | RTL | 없음 | 정답 (뒤 단계가 비교할 출력) |
| netlist sim | 합성 netlist | 합성 SDF, 클럭망 지연 0 (ideal clock) | 합성 뒤 논리 = RTL |
| post-layout sim | PnR 신호 netlist | STA가 쓴 코너별 SDF (실제 클럭 트리 포함) | 레이아웃 뒤 논리 · 초기화 · 타이밍 증상 |

### SDF 붙이기

setup을 보는 코너의 SDF는 max 값으로, hold를 보는 코너의 SDF는 min 값으로 붙입니다.

```text
vsim ... -sdfmax /tb/dut=<block>_<setup_corner>.sdf -sdfreport=sdf_report.txt
vsim ... -sdfmin /tb/dut=<block>_<hold_corner>.sdf  -sdfreport=sdf_report.txt
```

- SDF 값은 `(min:typ:max)` 세 칸입니다. 빈 칸은 '값 없음'이라 그 칸을 골라 붙이면 해당 지연이 바뀌지 않습니다. 그래서 max / min을 옵션으로 명시하고, SDF를 손으로 고칠 때는 typ를 포함해 세 칸을 모두 채웁니다 (`(0:0:0)`).
- 첫 run에서는 annotation 보고서 (`-sdfreport`)를 먼저 읽습니다. SDF 오류로 로드가 멈출 때 `-sdfnoerror`로 넘길 수 있지만, 보고서로 원인 (예: 음수 interconnect 지연)을 본 뒤에 씁니다.
- SDF 머리의 `TIMESCALE` · `DESIGN`을 확인하고, `VOLTAGE` · `TEMPERATURE` 줄과 netlist · SDF의 md5를 run 폴더에 기록합니다. 어느 코너의 SDF를 어느 run에 붙였는지 남아야 결과를 다시 읽을 수 있습니다.
- SDF에 음수 hold limit이 있으면 셀 모델이 negative timing check (delayed net)를 쓰는 모드로 컴파일되어야 합니다. 라이브러리에 따라 매크로로 켜거나 모델에 이미 들어 있습니다.
- 셀 모델에는 SDF 없는 시뮬레이션용 매크로나 X 출력을 막는 매크로가 있을 수 있습니다. 앞의 것은 SDF와 같이 쓰지 않고, 뒤의 것은 위반을 숨길 뿐 해결이 아닙니다.
- 셀 Verilog 모델에 모듈이 없는 physical-only 셀은 시뮬레이션 netlist에 있으면 안 됩니다. 신호 netlist에서 빠졌는지 확인합니다.

### netlist sim — ideal clock으로 만들기

합성 직후에는 클럭 트리가 없습니다. 그런데 합성 SDF에는 clock-gating 셀 (ICG)의 클럭 → gated clock 지연과, flop 클럭 핀으로 들어가는 배선 지연이 들어 있습니다. 그대로 붙이면 gated flop만 ICG 지연만큼 늦게 클럭을 받아, 실제로는 없는 hold 위반과 X가 생깁니다. 그래서 netlist sim용 SDF에서는 그 지연을 0으로 고칩니다.

```text
(CELL (CELLTYPE "<icg_cell>") ...
   (IOPATH <clk_pin> <gclk_pin> (a:b:c) ...)        →  (0:0:0)
(INTERCONNECT <driver> <flop>/<clk_pin> (a:b:c))      →  (0:0:0)
```

```bash
# 두 편집을 따로 셈. 하나라도 0이면 그 패턴이 라이브러리의 셀 · 핀 이름과 안 맞은 것
grep -c 'IOPATH <clk_pin> <gclk_pin> (0:0:0)' <block>_idealclk.sdf    # ICG arc      → ICG 인스턴스 수와 비교
grep -c 'INTERCONNECT .*/<clk_pin> (0:0:0)'   <block>_idealclk.sdf    # 클럭 핀 배선 → flop 클럭 핀 수와 비교
```

- 두 편집 (ICG 클럭 → gated clock arc, flop 클럭 핀 배선)을 따로 세어, 각각 ICG 인스턴스 수와 클럭 핀 수에 맞는지 봅니다. 하나라도 0이면 그 패턴이 라이브러리 이름과 안 맞은 것입니다. 패턴이 맞지 않으면 아무 줄도 안 바뀐 SDF가 에러 없이 만들어지기 때문입니다. 공정을 옮기면서 ICG 셀 이름이 바뀌었는데 편집 패턴은 예전 이름 그대로여서, 돌리기 전에 새 SDF에서 바뀐 줄이 0인 것을 보고 패턴부터 고쳤습니다.
- 고친 뒤 클럭 주기보다 긴 셀 지연이 남았는지도 봅니다.

### X와 타이밍 에러 다루기

- reset이 없는 블록은 레지스터가 X로 시작해 끝까지 X가 남을 수 있습니다. Questa에서는 `-voptargs="+initreg+0"`으로 레지스터를 0에서 시작합니다. 실제 칩의 레지스터가 0에서 시작한다는 보장은 없으므로, 이 옵션은 시뮬레이션을 끝까지 돌리기 위한 것입니다. 설정을 모두 쓴 뒤의 출력만 비교하는 식으로, 결과가 초기값에 기대지 않는지 따로 확인합니다.
- 시작 직후 (첫 클럭 근처)의 타이밍 에러는 초기화 과정에서 나올 수 있습니다. 에러가 그 구간에만 있는지 마지막 에러 시각을 찍어 확인합니다.
- 비동기 입력을 받는 동기화기의 첫 flop은 min SDF에서 X가 될 수 있습니다. 입력이 클럭과 무관하게 바뀌므로 그 flop의 timing check가 걸리는 것이 당연합니다. 그 flop들만 목록으로 timing check를 끄고, hold를 '고치려' 하지 않습니다.

### 클럭을 늦추면

STA에서 setup이 닫히지 않은 netlist를 목표 주기로 시뮬레이션하면, 입력 벡터가 위반 경로를 지날 때 setup 타이밍 에러가 납니다. 벡터가 지나지 않는 경로의 위반은 시뮬레이션에 나오지 않습니다. 주기를 늘린 run을 따로 돌리면 논리는 확인할 수 있지만 hold는 그대로입니다.

```text
setup : t_CQ + t_logic + t_setup ≤ T_clk + (capture clock 도착 − launch clock 도착)
hold  : t_CQ + t_logic           ≥ t_hold + (capture clock 도착 − launch clock 도착)
```

- setup 식에만 T_clk가 있습니다. 주기를 늘리면 setup 에러가 줄어듭니다.
- hold 식에는 T_clk가 없습니다. 같은 에지에서 앞 flop이 내보낸 새 값이 뒤 flop이 잡아야 할 이전 값을 너무 빨리 덮어쓰는 문제라서, 주기를 바꿔도 그대로입니다. hold는 ECO (지연 셀)로 고칩니다.
- 목표 주기 run과 느린 주기 run은 결과 이름을 다르게 둡니다. 앞의 것은 에러를 기록하는 용도, 뒤의 것은 기능 확인 용도입니다.

### 판정

RTL sim 출력을 정답으로 두고 게이트 레벨 시뮬레이션 (netlist sim · post-layout sim) 출력을 줄 단위로 비교합니다. 다른 줄이 있으면 예상된 차이 (예: 초기화되지 않은 레지스터를 읽은 줄)인지 원인을 적어 둡니다. 비교를 스크립트로 만들어 두면 run이 길어도 끝난 뒤 바로 판정할 수 있습니다.

---

## 6. IR / EM — RedHawk

전원망은 저항 그물입니다. 셀이 전류를 끌면 전원 입구에서 셀까지의 금속 · via 저항 때문에 VDD는 내려가고 VSS는 올라갑니다. 둘을 합친 값이 셀이 잃는 전압이고, 크면 셀이 느려져 타이밍이 깨질 수 있습니다. EM (electromigration)은 금속 · via의 전류 밀도가 수명 한도를 넘는지를 봅니다.

| 분석 | 흘리는 전류 | 보는 것 |
|---|---|---|
| Static IR | 셀별 평균 전류 (이 흐름은 VCD에서 계산) | 평균 강하, 저항이 큰 경로 |
| Static EM | 같은 평균 전류 | 금속 · via 전류 밀도 ÷ 한도 (100 %를 넘으면 위반) |
| Dynamic IR | 토글 시각마다의 셀 전류 파형 (이 흐름은 VCD의 토글) | 여러 셀이 한꺼번에 스위칭할 때의 순간 강하 |
| Peak EM | dynamic의 순간 전류 | 순간 전류 밀도 |

### 넣는 것

| 입력 | 뜻 | 확인할 것 |
|---|---|---|
| DEF | 셀 위치, 전원망 금속 · via | tech via 정의를 넣어 씀 ([1절과 같음](#def에-via-정의를-같이-쓰기)) |
| LEF · IR / EM tech | 층 모양, 층 저항 · EM 한도 | RC 코너가 SPEF와 같은지, EM 한도가 tech 안에 있는지 · 별도 규칙 파일인지 |
| Liberty · 셀 전류 모델 (APL) | 셀 전력, 스위칭 전류 파형 · 셀 C | 코너가 run과 맞는지 (아래) |
| SPEF | 신호선 RC → 스위칭 전력 · slew | IR용 RC 짝으로 뽑았는지, net 수가 사인오프 SPEF와 같은지 |
| STA timing window | 셀마다 스위칭 시간 창 · slew | PT에서 뽑음 |
| VCD | 어느 net이 언제 토글했는지 | post-layout sim에서 |
| pad 위치 | 전원 입구 | 블록이면 strap 끝을 이상 전원으로 |

### 순서

```mermaid
flowchart LR
  A["import<br/>GSR"] --> B["Power<br/>calculation"]
  B --> C["PG network<br/>extraction"]
  C --> D["Static<br/>IR + EM"]
  D --> E["Dynamic<br/>IR"]
```

RedHawk는 코너마다 입력 목록 파일 (GSR) 하나를 읽고, `import gsr` · `setup design` → `perform pwrcalc` → `perform extraction -power -ground` → `perform analysis -static` → `perform analysis -dynamic` 순서로 실행합니다. 같은 순서를 batch 스크립트로 만들어 두고, IR · EM 지도도 그 안에서 그림 파일로 남깁니다.

재실행이 이전 결과를 지우는지도 확인합니다. 분석 스크립트가 단계를 시작할 때 코너 폴더를 지우고 시작하면, GUI로 열어 본 결과도 같이 지워집니다. 남길 결과는 태그를 붙여 따로 복사합니다.

### VCD — post-layout sim에서 뽑기

- 이 흐름은 실제 동작을 대표하는 전류를 쓰려고, 지연을 붙인 post-layout sim에서 VCD를 뽑아 씁니다 (vector 기반). 벡터 없이 toggle rate로 계산하는 vectorless 분석도 있지만, 어떤 셀이 함께 스위칭하는지가 실제 동작과 다를 수 있습니다.
- 블록이 실제로 일하는 구간을 고릅니다. 설정을 쓰는 구간이 끝나고 데이터가 흐르는 구간만 덤프하면 파일이 작고, 분석이 실제 동작을 대표합니다.
- RedHawk 쪽의 VCD 시작 시각 · 분석 길이 (주기 × 사이클 수)를 덤프 구간에 맞추고, VCD coverage (활동을 찾은 셀 · net 비율)가 거의 100 %인지 확인합니다.

### 셀 전류 모델의 코너

코너마다 그 코너용 셀 전류 모델 (APL)을 쓰고, 읽은 모델 파일을 GSR과 run 기록에 적습니다. RedHawk는 모델의 코너가 run과 달라도 그대로 읽으므로, 이 기록이 있어야 결과를 다시 읽을 수 있습니다.

### RC 짝과 pad 모델

- IR 강하를 정하는 것은 전원망 금속 · via 저항이고, RedHawk는 이것을 RC 코너별 tech 파일에서 읽습니다. 저항이 작은 코너의 tech로 보면 IR을 낙관적으로 봅니다. SPEF의 RC는 신호선 쪽이라 스위칭 전력과 slew에 들어갑니다. 두 입력을 같은 RC 코너로 맞추고, 코너마다 어떤 RC를 썼는지 적고, 저항이 큰 코너로도 한 번 봅니다.
- IR용 RC 짝이 STA 사인오프 짝과 다르면 SPEF를 다시 뽑습니다. 이 SPEF로 다시 돌린 STA 숫자는 사인오프 값이 아닙니다.
- 블록 단독 분석에는 패키지가 없으므로 strap 끝을 이상 전원 (pad)으로 둡니다. 이 pad 모델은 실제 칩 top에서 전원이 들어오는 자리를 따라야 의미가 있습니다.

### 판정 지표

| 지표 | 뜻 |
|---|---|
| static 셀 강하 | 셀 기준 (VDD drop + VSS bounce), VDD 대비 % |
| dynamic minTW | 셀의 스위칭 시간 창 안에서 Vdd − Vss가 가장 낮을 때의 강하 |
| EM % | 실제 전류 밀도 ÷ 한도 |

기준은 미리 숫자로 정해 판정 줄 (결과 파일에 PASS / FAIL을 적는 줄)에 넣습니다. static 셀 강하와 dynamic minTW에 각각 VDD 대비 % 한도를 두고, 그 숫자는 칩의 타이밍 여유와 공정 권고에 맞춰 정한 뒤 근거를 같이 적습니다.

### 강하가 한 구역에 몰릴 때 원인을 좁히는 순서

dynamic IR 강하가 일부 구역에 몰리면, 다음 순서로 원인을 좁힙니다.

1. 층별 강하를 봅니다. 아래층 (셀 rail과 낮은 via)에서 크게 떨어지고 위층 mesh는 거의 떨어지지 않으면, 그 구역 rail이 위층에 닿는 길 (via stack)이 멀거나 없는 것이 문제입니다.
2. 그 구역의 strap 간격과 rail까지 내려오는 via stack 수를 다른 구역과 비교합니다.
3. DEF에서 그 구역 rail마다 위층까지 via stack이 있는지 셉니다.

점검 항목:

- strap과 via stack이 core 전체에 빈 구역 없이 rail까지 닿도록 전원망을 설계합니다.
- 전원망은 floorplan의 PG 스크립트에서만 만들고 고칩니다 (다시 돌려도 같은 전원망이 나오도록).
- IR 분석 전에 DEF로 'rail마다 위층에서 via stack이 내려오는가'를 검사합니다.

### EM도 PASS / FAIL 줄로

**판정 줄이 IR만 보면 EM 위반은 판정에 나오지 않습니다.** EM 위반은 IR이 나쁜 자리가 아닌 곳에도 생길 수 있으므로 따로 판정합니다.

- EM은 static (평균) · peak, metal · via를 나눠 PASS / FAIL 줄로 만듭니다.
- EM 한도는 온도가 오르면 크게 낮아지므로, 코너마다 한도의 온도 기준을 결과와 같이 적습니다.

---

## 정리

사인오프 준비에서 가장 많이 배운 것은 **툴이 끝났다는 것과 결과가 맞다는 것은 다르다**는 점입니다.

- 사인오프 입력 (netlist · DEF · SPEF · SDF · 병합 GDS · LVS netlist)은 모두 같은 블록에서 나와야 합니다 ([0절](#0-시작-전--넘길-조건과-내보낼-파일)).
- 성공은 툴이 쓴 원본 리포트의 숫자로 판단합니다 (StarRC summary의 Error 수, PT 로그의 진단 요약 (`Diagnostics summary`)과 리포트의 위반 수, DRC summary, LVS report). 스크립트 종료값과 요약 스크립트의 grep 결과는 보조로만 씁니다.
- 코너 짝 (셀 라이브러리 ↔ 추출 RC ↔ SDF min / max ↔ IR용 RC)을 한 표로 적어 둡니다.
- PnR 툴에서 깨끗해도 Calibre에서만 나오는 위반이 있습니다. 최종판에서는 Short를 그 전에 0으로 만듭니다.
- 시뮬레이션은 기능, 타이밍은 STA입니다. IR 판정 줄 옆에 EM도 PASS / FAIL 줄로 둡니다.

---

## 관련 페이지

- [디지털 백엔드 튜토리얼](README.md) — 튜토리얼 목록과 읽는 순서
- 튜토리얼 1 · [디지털 백엔드 흐름 한눈에 보기 (RTL → GDS)](01-backend-flow-overview.md)
- 튜토리얼 2 · [다른 공정으로 백엔드 흐름 옮기기 — 체크리스트](02-porting-a-backend-flow.md)
- 튜토리얼 3 · [ICC2 Reference Methodology — 단계 실행과 성공 판정](03-icc2-rm-run-and-check.md)
- 튜토리얼 4 · [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md)
- [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md) — 이 흐름을 실제로 옮긴 기록
- [TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md) — 처음 백엔드 전 과정을 돌려 본 실습

---

← 튜토리얼 4 · [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md) · [디지털 백엔드 튜토리얼](README.md)
