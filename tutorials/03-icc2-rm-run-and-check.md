# ICC2 Reference Methodology — 단계 실행과 성공 판정

**튜토리얼 3 · RM 구조 → 한 단계씩 실행 → 성공 판정 → 기준 run과 비교**

[TSMC 28 nm Back-end Flow 실습](../MS/PnR-28nm/README.md)에서는 IC Compiler로 단계별 스크립트를 하나씩 돌렸습니다. [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](../MS/SS28-Backend-Porting/README.md) 프로젝트에서는 PnR을 Synopsys IC Compiler II (ICC2)의 Reference Methodology (RM)로 돌렸습니다. RM은 Synopsys가 제공하는 단계별 참조 스크립트 묶음입니다.

1차 run에서 가장 자주 다시 확인한 것은 배치·배선 결과 자체보다 **'단계가 끝났다'와 '단계가 성공했다'를 구분하는 일**이었습니다. 이 페이지는 그 프로젝트를 하면서 정리한 실행·판정 방법입니다. RM의 구성, 단계를 안전하게 띄우는 법, 로그로 성공을 판정하는 기준, 오해하기 쉬운 검사, 저장된 블록을 보는 법, 기준 run과 단계별로 비교하는 법을 차례로 적었습니다.

| | |
|---|---|
| 도구 | Synopsys IC Compiler II · Reference Methodology (RM) |
| 실행 환경 | Linux 서버의 터미널에서 batch 실행 |
| 비교 기준 | TSMC 28 nm에서 쓰던 원래 흐름의 같은 단계 run (같은 RM 판, 이하 기준 run). 위 실습과는 다른 흐름 |
| 1차 run의 목표 | 흐름을 끝까지 한 번 통과. 위반은 고치지 않고 기록 |

명령 속 서버 경로와 이름은 `<run_dir>`, `<lib>`, `<block>`, `<step>` 같은 자리표시로 바꿨습니다.

---

## 전체 흐름

RM은 PnR을 여러 단계로 나눕니다. **단계 하나 = Tcl 스크립트 하나 = `make` 대상 하나 = 로그 하나**입니다. 각 단계는 setup 값이 가리키는 블록(기본은 앞 단계가 저장한 label)을 복사해서 시작하고, 끝나면 자기 이름의 label로 저장합니다.

```mermaid
flowchart LR
  I["init_design<br/>floorplan · 전원망(PG)"] --> P["place_opt<br/>배치 · 최적화"]
  P --> C1["clock_opt_cts<br/>CTS"]
  C1 --> C2["clock_opt_opto<br/>CTS 뒤 최적화 · hold"]
  C2 --> R1["route_auto<br/>신호 배선"]
  R1 --> R2["route_opt<br/>배선 뒤 최적화"]
  R2 --> F["chip_finish<br/>filler"]
  F --> W["write_data<br/>netlist · DEF · SDC"]
```

단계마다 아래 순서를 지켰습니다.

```mermaid
flowchart LR
  A["띄우기 전 확인<br/>마커 · 프로세스"] --> B["nohup 실행<br/>로그 실시간 보기"]
  B --> C{"판정<br/>끝 줄 · Error · 메시지 요약표"}
  C -->|기준과 같음| D["기준 run 같은 단계와<br/>숫자 비교"]
  C -->|다름| E["원인 찾기<br/>그 앞 줄부터 읽기"]
  E -->|무해하다고 설명됨| D
  E -->|실패| A
  D --> N["다음 단계"]
```

---

## 1. RM의 구성

| 구성 | 하는 일 |
|---|---|
| 공통 setup 파일 | 디자인 이름, netlist, 셀 라이브러리, tech 파일, 라우팅 층 같은 공통 값 |
| PnR setup 파일 | 단계별 변수. 셀 목록, CCD(클럭 도착 시간을 일부러 당기거나 늦추는 useful skew로 setup을 돕는 최적화) · 안테나 · via 설정, 단계가 시작할 블록 이름, 코어 수 |
| 단계 스크립트 | 단계마다 하나 (`init_design.tcl` … `write_data.tcl`) |
| settings 스크립트 | 단계별 app option과 보고서 |
| 사용자 hook | 단계 앞뒤에 직접 만든 스크립트를 끼우는 PRE / POST 변수 |
| Makefile | 단계 대상과 순서. place_opt부터 chip_finish까지는 앞 단계의 마커 파일이 선행 조건. write_data는 PnR 단계의 마커를 선행 조건으로 두지 않아 PnR이 끝났는지 보지 않는다(6절) |
| 디자인 라이브러리 | 단계마다 블록을 label로 쌓음 (`<lib>:<block>/<step>`) |
| 로그 | `logs/<step>.log`. Makefile의 `tee`가 쓰고, 다시 돌리면 덮어씀 |
| 보고서 | `reports/<step>/` 아래 `report_qor`, `check_routes` 등 |
| 마커 파일 | 단계 이름의 작은 파일. 단계 스크립트 끝에서 날짜를 씀 |

이 구조에서 바로 따라 나오는 규칙이 있습니다.

- **init_design은 라이브러리를 새로 만듭니다.** 다시 돌리면 뒤 단계의 label이 모두 사라집니다.
- 단계를 다시 돌리면 그 단계의 label과 로그를 덮어씁니다. 중단된 run의 로그가 필요하면 다시 돌리기 전에 복사해 둡니다.
- 직접 만든 스크립트는 가능하면 hook 변수에 붙였습니다. 단계 스크립트를 직접 고칠 때는 원본 사본을 남기고, 바꾼 줄을 원본과 diff로 다시 봤습니다.
- 다른 흐름에서 가져온 setup 값(시작 블록 이름, pre-script 등)이 이번 run에도 맞는지는 하나씩 확인해야 합니다. 6절과 8절이 그런 예입니다.

---

## 2. 한 번에 make 하나

place_opt부터 chip_finish까지의 대상은 앞 단계의 마커 파일을 선행 조건으로 둡니다. 마커가 없으면 make는 앞 단계부터 돌립니다. 그래서 처음부터 `make chip_finish`를 치면 마커 없는 단계를 init_design부터 차례로 모두 돌립니다. 이 규칙 하나에서 함정이 여러 개 나옵니다.

| 하지 않을 것 | 이유 |
|---|---|
| 앞 단계가 도는 중에 다음 단계 `make` | 앞 단계 마커가 아직 없어 make가 앞 단계를 또 돌린다. 두 run이 같은 라이브러리를 쓰게 되고, 그 단계가 init_design이면 라이브러리를 지운다 |
| `make all` | 아래 설명 |
| `make init_design` 다시 | 라이브러리를 새로 만들어 뒤 단계 블록이 모두 사라진다 |
| `make clean` 류 | 마커(와 로그·결과)를 지워 다음 make가 처음부터 돈다 |
| 같은 run 폴더를 두 창·두 세션에서 | 같은 라이브러리를 서로 지우고 쓴다 |
| VNC 데스크톱 안의 터미널에서 batch 실행 | 데스크톱을 끄면 run도 같이 끝난다 |

**`make all`은 이름과 달리 원하는 것이 아닐 수 있습니다.** Makefile에서 `all`이 무엇을 담고 있는지 먼저 읽어야 합니다. `all`에는 바로 돌릴 수 없는 단계가 들어 있거나 결과 파일을 쓰는 단계가 빠져 있을 수 있습니다. 게다가 `all`은 단계를 쉬지 않고 이어 돌리므로 단계 사이에서 결과를 판정할 틈이 없습니다. 그래서 단계마다 `make <step>`을 따로 쳤습니다.

명령은 툴 환경이 잡힌 셸에서 칩니다. 아래 띄우는 한 줄은 sh/bash 문법입니다. csh 계열 셸이라면 `2>&1` 대신 `>& /dev/null`을 쓰고, 명령 줄 끝에 `#` 주석을 붙이지 않습니다.

띄우기 전에는 두 가지를 봅니다.

```sh
ls <step>
ps -u $USER -o pid,etime,args | grep icc2_exec
```

- 첫 줄은 'No such file or directory'여야 합니다. 마커가 이미 있으면 make는 아무것도 하지 않는데, 출력을 버리고 띄우면 그 사실조차 보이지 않습니다.
- 둘째 줄에는 이 run 폴더에서 도는 단계가 없어야 합니다(grep 자신의 줄과 읽기 전용 GUI의 `open_lib -read` 줄은 빼고 봅니다. 단계 run은 명령줄에 그 단계 스크립트 이름이 보입니다). 단계 끝 무렵에는 `report_qor`의 `parallel_execute`가 같은 명령줄의 자식 프로세스를 잠깐씩 띄워 run이 두 개인 것처럼 보일 수 있습니다. 30초 뒤 다시 보고, 같은 단계 줄 두 개가 서로 다른 `etime`(경과 시간)으로 계속 남아 있을 때만 진짜 중복 실행입니다.

실제로 한 번은 `nohup make init_design ... &`을 친 뒤 job 번호만 찍히고 조용해서, 안 도는 줄 알고 같은 명령을 다시 쳤습니다. 두 run이 같은 라이브러리를 지우고 만들며 같은 로그에 썼습니다. 둘 다 강제로 끝내고(kill) 한 번만 다시 띄웠습니다. 이 일 뒤로 띄우는 줄에 로그 보기를 붙였습니다.

---

## 3. nohup으로 띄우고 로그를 바로 보기

단계는 도중에 터미널(ssh)이 끊겨도 계속 돌아야 하고, 띄운 직후부터 로그가 보여야 합니다. 이 둘을 한 줄로 묶었습니다.

```sh
nohup env -u DISPLAY make <step> < /dev/null > /dev/null 2>&1 & sleep 2 ; tail -f --pid=$! logs/<step>.log
```

| 부분 | 뜻 |
|---|---|
| `nohup … &` | 터미널(ssh)이 끊겨도 뒤에서 계속 돈다 |
| `env -u DISPLAY` | DISPLAY를 지우고 돌린다(4절) |
| `< /dev/null > /dev/null 2>&1` | 입출력을 뗀다. 로그는 Makefile의 `tee`가 `logs/<step>.log`에 따로 쓴다 |
| `sleep 2 ; tail -f --pid=$!` | 로그를 바로 흘려 보여 주고, make가 끝나면 tail도 끝나 프롬프트가 돌아온다 |

- Ctrl-C는 로그 보기만 끕니다. run은 계속 돌고, `tail -f logs/<step>.log`로 다시 볼 수 있습니다.
- **출력이 안 보인다고 같은 명령을 다시 치지 않습니다.** 도는지는 2절의 `ps` 줄로 확인합니다.

---

## 4. batch 실행과 DISPLAY

DISPLAY가 남아 있는 채로 batch를 띄우면 생각지 못한 일이 생깁니다. RM의 일부 단계 스크립트(place_opt, clock_opt_cts, clock_opt_opto)는 DISPLAY가 있으면 단계 끝에서 GUI를 열어 혼잡도 그림을 저장하고 다시 닫습니다. 블록을 저장한 뒤의 일이라 결과에는 영향이 없지만 부작용이 있습니다.

| DISPLAY가 가리키는 곳 | 생기는 일 |
|---|---|
| ssh의 X11 forwarding | PC에 GUI 창이 뜬다. 그때 ssh가 끊기면 단계가 끝나는 부분(GUI 스냅샷)에서 run이 비정상 종료될 수 있다 |
| 서버의 가상(VNC) 디스플레이 | 그림은 저장되지만 작은 썸네일이고, 로그 끝 메시지 요약표 (print_message_info)에 숨은 CMD-005 Error가 붙는다(7절) |

DISPLAY를 준 단계는 메시지 요약표에 CMD-005가 더해져 기준 run과 달라졌고, 그 차이가 무해하다는 것을 따로 밝혀야 했습니다. **그 뒤로는 모든 단계를 DISPLAY 없이(`env -u DISPLAY`) 띄웠고**, 혼잡도는 그림 대신 `report_congestion` 보고서로 봤습니다. 그림이 꼭 필요하면 ssh 터미널에서 `env DISPLAY=<server_display>`로 서버 가상 디스플레이 번호만 넘겨 띄우고(VNC 데스크톱 안의 터미널에서는 띄우지 않음), X11 forwarding은 쓰지 않습니다.

---

## 5. 성공 판정

단계가 끝나면 아래 명령으로 판정합니다.

```sh
tail -n 3 logs/<step>.log | grep -c 'Thank you for using IC Compiler II'
grep -c '^Error' logs/<step>.log
grep -c '^RM-error' logs/<step>.log
grep '^RM-warning' logs/<step>.log
tail -n 260 logs/<step>.log | grep -E '^[A-Z][A-Z0-9_]*-[0-9]+ +Error'
ls -l <step>
```

| 확인 | 통과 기준 | 메모 |
|---|---|---|
| 로그 끝 줄 | `Thank you for using IC Compiler II.`가 있음 | 없으면 툴이 죽었거나 프롬프트에서 멈춘 것 |
| `^Error` 줄 수 | 0 | RM에서 늘 나오는 줄만 예외(7절 표). 우리 RM 판에서는 write_data의 DES-011 1줄 |
| `^RM-error` 줄 수 | 0 | 줄 앞 `^` 고정이 중요(아래) |
| `^RM-warning` | 기준 run과 같거나, 다른 줄은 원인을 설명할 수 있음 | 예: redundant via mapping 파일을 주지 않았다는 경고, 새 공정 설정 때문에 RM이 값을 바꿨다는 경고는 원인을 확인하고 넘어감 |
| 메시지 요약표의 Error 줄 | 기준 run의 같은 단계와 같음 | 0을 기대하지 않는다(7절) |
| 마커 파일 | 있고, 시각이 단계 시작보다 뒤 | 이것만으로는 성공이 아니다(6절) |

- RM 로그에는 스크립트 원문도 찍힙니다. 그래서 `^` 없이 'RM-error'를 세면 `puts "RM-error …"` 같은 원문 줄까지 걸려, 깨끗하게 끝난 init_design 로그에서도 수십 줄이 나옵니다.
- 로그 끝 메시지 요약표 (print_message_info)는 각 단계 끝에 RM이 찍는 ID별 메시지 집계입니다. 로그 끝 수백 줄 안에 있어 `tail`로 잘라 봅니다.
- Warning은 0을 기대하지 않습니다. ID별 개수를 기준 run의 같은 단계와 비교합니다.
- 여러 단계를 이어 돌리는 스크립트를 쓴다면 단계 사이마다 같은 판정을 넣어야 합니다. 마커만 보고 넘어가면 실패한 단계 위에 다음 단계를 쌓게 됩니다(6절).

**끝 줄, `^Error`, `^RM-error`, 메시지 요약표가 모두 맞아야 성공입니다.**

---

## 6. 마커 파일은 성공의 증거가 아니다

처음에는 마커 파일이 생기면 단계가 성공한 줄 알았습니다. 흐름의 구성을 따라가 보면 마커는 실패해도 생길 수 있습니다.

| 흐름의 구성 | 결과 |
|---|---|
| Tcl 오류가 나도 멈추지 않도록 설정되어 있다 (ICC2 변수 `sh_continue_on_error`) | 실패한 명령이 있어도 스크립트가 끝까지 간다 |
| 마커를 스크립트 끝에서 성공 여부와 상관없이 쓴다 | 중간에 실패해도 마커가 생긴다 |
| make가 로그를 쓰는 파이프 끝 명령의 종료값으로 성공을 판단한다 | 툴이 죽어도 make는 성공으로 안다 |
| 디자인 라이브러리의 label이 단계 시작 때 생긴다 | label은 시작했다는 뜻뿐이다 |

이 조합 때문에 위험할 뻔한 예가 있습니다. 단계가 복사해서 시작할 블록은 마커가 아니라 setup 값이 정하고, 그 기본값은 앞 단계의 label입니다. 마커는 make가 단계 순서를 정하는 데만 씁니다. 출력 단계(write_data)는 두 가지가 달랐습니다. make 선행 조건에 PnR 단계의 마커가 없어 PnR 마지막 단계가 끝났는지 보지 않고 바로 돌고, 시작할 블록을 정하는 setup 값은 이번 run에는 없는 블록 이름을 가리킨 채 원래 흐름에서 넘어왔습니다. 그대로 돌렸다면 블록 복사가 실패하고 뒤의 출력 명령도 모두 실패했을 텐데, 마커는 생기고 결과 폴더는 비어 있었을 것입니다. 돌리기 전에 찾아 이번 run에 있는 블록으로 바꾸고, 바뀐 값이 그 하나뿐인지와 출력 단계가 그 블록에서 시작하게 되어 있는지를 확인했습니다. 돌린 뒤에는 write_data 로그에서 실제로 그 블록을 복사해 시작했는지도 확인합니다.

`sh_continue_on_error` 아래에서는 작은 Tcl 실수도 조용히 지나갑니다. 예를 들어 큰따옴표 안의 `[...]`는 명령 치환이라, 바꾼 줄을 표시하려고 넣은 `[NOTE]`를 Tcl은 `NOTE`라는 명령으로 실행하려 합니다. `info complete`는 괄호와 따옴표의 짝만 보므로 이것을 잡지 못합니다.

```tcl
puts "RM-info: [NOTE] value changed"     ;# 틀림 : NOTE라는 명령을 실행하려 함
puts "RM-info: (NOTE) value changed"     ;# 맞음 : 문자열 안에서는 둥근 괄호
puts "RM-info: \[NOTE\] value changed"   ;# 맞음 : 이스케이프
```

**마커와 label은 '돌았다'는 표시이고, 성공의 증거는 로그에 있습니다.**

---

## 7. 메시지 요약표에 숨은 Error

`^Error`와 `^RM-error`가 0인데도 로그 끝 메시지 요약표 (print_message_info)에는 Error가 집계될 수 있습니다. 메시지 요약표는 ID마다 난 횟수를 모두 세기 때문에, 숨겨진(suppressed) 메시지나 결과를 변수로 받아 간 메시지처럼 로그 본문에 문구가 찍히지 않은 것까지 들어갑니다. 1차 run의 place_opt에서 이런 줄 세 종류를 만났습니다. 두 가지는 출처를 찾았고, CMD-013은 실패한 명령을 짚지 못해 기준 run의 같은 단계와 횟수가 같은지로 판단했습니다.

| ID | 언제 나오나 | 판단 |
|---|---|---|
| CMD-005 (unknown command) | DISPLAY가 있어 batch 안에서 GUI 스냅샷이 돌 때. 스냅샷을 돈 단계에만 나오고 모두 숨김 | 무해. 블록 저장 뒤의 일이고, DISPLAY 없이 돌리면 사라진다 |
| SEL-003 · SEL-005 | RM이 클럭 배선용 routing rule(NDR)이 이미 있는지 먼저 조회할 때. 조회 결과를 변수로 받아 로그에는 문구가 없다. 아직 없어서 'nothing matched'가 나고, 그 뒤 RM이 rule을 만들어 클럭 net에 붙인다 | 무해. SEL-003은 Warning이라 Error 줄에는 SEL-005만 보인다 |
| CMD-013 | 'script or complex command failed … Use error_info'를 알리는 포장 메시지. 원인 명령은 짚지 않는다 | 숨김이고 횟수가 기준 run의 같은 단계와 같으면 이번 포팅이 만든 문제는 아니라고 봄(실패한 명령은 찾지 못함) |

우리가 쓴 RM 버전에서 정리한 기준은 다음과 같습니다.

| 단계 | 정상인 Error 줄 |
|---|---|
| init_design | 없음 |
| place_opt | CMD-013 1개(숨김), SEL-005 1개(같이 나오는 SEL-003은 Warning 줄이라 Error 줄에는 없음) |
| clock_opt_cts | 없음 |
| clock_opt_opto | CMD-013 1개(숨김) |
| route_auto · route_opt · chip_finish | 없음 |
| write_data | DES-011 1개(상위 설계에서 쓰는 블록 요약 모델인 abstract를 만든 뒤의 save_block, `^Error`로도 보임) |
| DISPLAY를 준 단계 | 위에 더해 CMD-005(모두 숨김) |

이 표는 우리 툴 · RM 판과 setup에 묶인 값입니다. 다른 판에서는 그 판으로 돌린 기준 run의 메시지 요약표로 같은 표를 다시 만들고, 기준 run에 setup 값 때문에 생긴 줄이 있으면 따로 표시합니다.

이 기준에 없는 Error 줄, 또는 숨김이 0인 CMD-013(로그에 'Use error_info' 줄이 그대로 보이는 경우)은 진짜 스크립트 실패입니다. 그 앞 줄부터 읽습니다. 메시지 뜻은 열린 `icc2_shell`에서 `man CMD-005`처럼 ID로 찾을 수 있습니다.

**메시지 요약표는 0인지가 아니라 기준 run과 같은지로 판정합니다.**

---

## 8. 오해하기 쉬운 검사

판정 명령이 모두 통과해도 단계 안의 검사 결과를 잘못 읽으면 결론이 틀어집니다. **검사 결과는 무엇을, 언제, 어떤 한도로 셌는지 알고 읽어야 합니다.** 1차 run에서 만난 세 가지입니다.

### check_lvs는 상한에서 멈춘다

ICC2의 `check_lvs`(ICC2 안의 연결 검사로, 사인오프 LVS가 아님)는 short · open · floating을 세다가 정해진 상한(`-max_error`)에 닿으면 멈춥니다. 원래 흐름에서 넘어온 route 전처리 스크립트(pre-script) 하나가 전원 rail 위에 net 없는 blockage 띠(routing blockage, 배선 금지 영역)를 잔뜩 만들었습니다. 실제 금속이 아니어서 GDS에는 나가지 않지만, `check_lvs`는 기본으로 top-level blockage도 검사하므로(`-check_top_level_blockages`) 이 띠 하나하나를 VDD · VSS와의 short로 셌고, 상한이 이 가짜 short로 꽉 찼습니다. 그 뒤에 진짜 short가 있었다면 보이지 않았을 상태입니다.

반면 `check_routes`는 사용자 blockage를 보지 않아 영향을 받지 않습니다. 그래서 short는 `check_routes`의 DRC summary로 판정하고, `check_lvs`에서는 net 없는 blockage 띠와 전원 사이가 아닌 short만 셉니다.

```sh
grep 'Detected short violation' logs/<step>.log | grep -v -E 'Net1: <Null>\. Net2: (VDD|VSS)\.' | wc -l
```

결과는 0이어야 합니다. 다만 상한 안에서 보고된 줄만 센 값이라 보조 확인일 뿐이고, short가 없다는 판정은 `check_routes`로 합니다. 메시지 ID(RT-586)로 세면 끝의 요약 줄 하나가 더 섞입니다. 근본 해결은 이 pre-script를 끄는 것(또는 `check_lvs`에서 top-level blockage 검사를 끄는 것)입니다. 상한을 늘리면 가짜 short만 더 모일 뿐입니다.

### 로그의 첫 check_routes는 최종 결과가 아니다

route_auto 로그에 찍힌 첫 `check_routes`는 그 단계의 마지막 incremental detail route보다 앞에서 돕니다. 그래서 로그에 보이는 DRC 수는 최종 상태와 다를 수 있고, 보통 더 큽니다. DRC는 단계 끝에 쓰는 보고서 파일로 기록합니다.

```sh
grep -n -E 'Start DR iteration|TOTAL VIOLATIONS|terminated early|DR finished with' logs/route_auto.log
grep -n -E 'TOTAL VIOLATIONS|open nets|Total number of (DRCs|antenna)' reports/route_auto/route_auto.check_routes
```

첫 줄은 detail route의 반복별 위반 수와 끝 상태를 로그에서 따라가고, 둘째 줄은 보고서에서 기록할 최종 값을 읽습니다.

마지막 보고서의 0도 ICC2가 검사하는 범위 안의 0입니다. ICC2의 배선 검사가 사인오프 룰 덱의 규칙을 모두 보지는 않고, 라우터가 검사를 건너뛰고 로그에 경고만 남기는 경우도 있습니다(예: top 입력 포트에 붙어 안테나 검사를 건너뛴 net). 이런 종류는 사인오프 DRC(Calibre)에서 처음 드러날 수 있으므로, 툴이 검사를 건너뛰었다는 경고는 사인오프 DRC에서 확인할 목록에 올립니다.

### check_pg_drc가 표준 셀까지 검사할 때

route_opt 로그를 보면 `check_pg_drc`가 standard cell의 PG 도형까지 포함해 검사하면서 오류를 많이 보고할 수 있습니다. 보고된 오류는 대부분 위의 net 없는 blockage 띠와의 겹침(개수가 띠 수와 1:1)과 툴 쪽 판정 차이로 보이는 항목이었습니다.

그래서 배선 단계의 check_pg_drc는 표준 셀을 빼고(`-ignore_std_cells`) 돌립니다. 셀을 넣은 전체 검사는 한 번만 하고, 나온 종류를 Calibre 사인오프 DRC 결과와 대조해 툴 쪽 판정 차이인지 확인합니다. check_pg_drc 결과는 정보로만 두고, PG 쪽 DRC 판정은 Calibre 사인오프 DRC로 합니다.

### 숫자를 읽을 때

- clock_opt_opto 로그 끝의 단계 안 QoR(타이밍 · 면적 요약) 표는 timing 칸을 계산하지 않은 0 줄입니다. 단계 숫자는 `report_qor -summary` 보고서로 기록합니다.
- route_auto는 배선 직후 처음으로 SI(이웃 선과의 crosstalk가 만드는 지연을 타이밍에 넣는 것)를 켜서 보고하지만, 타이밍을 고치는 단계는 아니라서 setup이 크게 나빠질 수 있습니다. SI 없는 보고서와 같이 기록해 두고, setup 판단은 배선 뒤 타이밍을 고치는 route_opt 뒤에 합니다.
- 자세한 읽는 법은 [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md)에 있습니다.

---

## 9. 저장된 블록을 GUI로 보기

단계가 끝나면 블록을 GUI로 보고 싶어집니다. 다음 단계가 도는 동안에도 run을 건드리지 않도록, 끝난 단계만 읽기 전용으로 열었습니다(bash).

```bash
cd <view_dir>
DISPLAY=<server_display> setsid nohup icc2_shell -gui -x "open_lib -read <run_dir>/<lib> ; open_block -read <lib>:<block>/<step>" < /dev/null > /dev/null 2>&1 &
```

| 부분 | 이유 |
|---|---|
| run 폴더 밖 `<view_dir>`에서 띄움 | `icc2_shell`은 현재 폴더에 `icc2_command.log` · `icc2_output.txt`를 쓴다. run 폴더에 섞이지 않게 |
| `open_lib -read` · `open_block -read` | 읽기 전용이라 lock을 잡지 않는다. 창 제목에 `[read only]`가 보이면 맞다 |
| `<lib>:<block>/<step>` | 마지막 자리 = 그 단계가 저장한 label |
| `setsid nohup … &` | 터미널을 닫아도 GUI가 남는다 |
| `<server_display>` | 서버 쪽 가상(VNC) 데스크톱. PC에 X11 창을 띄우지 않는다 |

- 읽기 전용 GUI를 열어 둔 채로 다음 단계들이 정상적으로 돌았습니다. 다만 라이브러리를 지우는 일(init_design 다시, clean) 전에는 닫습니다.
- 새로 저장된 단계를 보려면 GUI를 다시 띄웁니다.
- GUI 안에서 `report_qor`를 치면 모든 시나리오의 타이밍을 새로 계산해 느립니다. 숫자는 `reports/<step>/`의 보고서를 읽는 편이 빠릅니다.

ICC2는 단계마다 새로 넣은 셀 instance에 이름 접두어를 붙입니다. 이것으로 단계별로 무엇이 늘었는지 색으로 볼 수 있습니다.

| 접두어 | 단계 |
|---|---|
| `popt_d_inst_*` · `HFSBUF_*` | place_opt |
| `cts_inv_*` · `cts_buf_*` | clock_opt_cts (클럭 트리) |
| `copt_d_inst_*` | clock_opt의 데이터 경로 최적화 |
| `copt_h_inst_*` | clock_opt_opto의 hold 수리 |
| `ropt_*` | route_opt |

```tcl
gui_change_highlight -color yellow -collection [get_cells -hierarchical copt_h_inst_*]
gui_show_map -map Highlight -show true
```

첫 줄은 hold 수리 셀을 노랗게 칠하고, 둘째 줄은 나머지를 흐리게 합니다. RM setup에는 단계별 instance 이름 접두어를 정하는 변수도 있어서, 단계 이름을 넣어 두면 단계별로 정확히 가를 수 있습니다.

**결과는 끝난 단계만, 읽기 전용으로, run 폴더 밖에서 엽니다.**

---

## 10. 단계마다 기준 run과 비교하기

1차 run은 위반을 고치지 않고 기록만 했습니다. 그래서 숫자의 좋고 나쁨보다 **기준 run의 같은 단계와 무엇이 다르고, 그 차이를 설명할 수 있는지**가 판정의 중심이었습니다.

먼저 흐름이 같은지 확인합니다. 단계 스크립트와 settings가 기준 run과 같은 파일이면, 차이의 원인은 입력(라이브러리 · netlist · floorplan)과 setup 값 · hook 스크립트 쪽에서 찾습니다.

```bash
cd <ref_dir> && md5sum <script_dir>/*.tcl > $HOME/ref.md5
cd <run_dir> && md5sum -c $HOME/ref.md5 | grep -v ': OK$'
```

둘째 줄은 기준과 내용이 다르거나 없어진 파일만 보여 줍니다. 새 run에만 있는 파일은 나오지 않으니 파일 목록은 따로 비교합니다.

| 비교할 것 | 어디서 | 주의 |
|---|---|---|
| Error · Warning | 메시지 요약표의 ID별 개수 | Error 줄은 같아야 하고, Warning은 ID별 차이를 설명할 수 있어야 한다 |
| setup · hold · util(코어 면적 대비 셀 면적) | `reports/<step>/<step>.report_qor`의 summary 블록 (`Design (Setup)` · `Design (Hold)` 줄) | 로그 안의 요약 줄은 쓰지 않는다. Design TNS는 시나리오별 TNS의 합이 아니라, endpoint마다 가장 나쁜 시나리오의 slack만 한 번씩 더한 값 |
| 배선 | 단계 끝 `check_routes` 보고서의 DRC · open · antenna | 로그의 첫 check_routes가 아니라 마지막 보고서 |
| 스크립트 표시 줄 | 스크립트가 중간 결과를 찍도록 넣어 둔 표시 줄(RM의 `RM-info:`와 직접 넣은 스크립트의 고유 접두어 줄) | 접두어가 여러 가지면 모두 grep |
| 비교 조건 | clock uncertainty · RC 상태 · SI 켬/끔 | 앞뒤 단계를 비교할 때 같은 조건인지 먼저 본다. 우리 흐름은 clock_opt_cts 끝에서 uncertainty를 CTS 뒤 값으로 바꿨다 |

단계별로 본 것은 다음과 같습니다.

| 단계 | 볼 것 |
|---|---|
| init_design | floorplan · 핀 · 전원망 표시 줄, PG 연결 확인(floating 0), tap · boundary cell 수 |
| place_opt | setup, util, 혼잡(`report_congestion`), max transition · capacitance, 막힌 핀 경고 |
| clock_opt_cts | useful skew를 채택했는지(`Useful Skew Optimization committed` 줄과 그 위의 CCD QoR 블록), hold 위반 수, `report_clock_qor` |
| clock_opt_opto | hold 수리 뒤 남은 위반, 클럭 transition, util |
| route_auto | open net, DRC, antenna, redundant via 비율, SI / no-SI setup |
| route_opt | 배선 RC로 본 setup · hold, DRC |
| chip_finish | route_opt 대비 short · DRC, 지운 filler 수 |
| write_data | 결과 파일이 모두 생겼는지, DES-011 1줄 |

clock_opt_cts 뒤 hold 위반이 CTS 전보다 크게 늘면, 로그의 useful skew 줄 하나로 원인을 좁힐 수 있습니다. 이 줄이 committed(CCD가 클럭 이동을 채택함)이고, 그 위의 CCD QoR 블록(시작 · 채택 시점의 setup · hold)에서 채택 시점의 hold가 시작 때보다 크게 나빠졌다면, CCD가 hold를 내주고 setup을 산 것입니다. setup 위반을 안고 CTS에 들어가면 CCD는 이렇게 hold를 내주고 setup을 사려 합니다. 고치려면 CTS에 들어가기 전에 setup부터 닫아야 합니다. CCD가 무엇을 사고 무엇을 내주는지는 [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md)의 CCD · useful skew 절에 정리했습니다.

---

## 정리

RM 단계를 하나씩 띄우고 판정하며 얻은 것은 **결과를 믿기 전에 그 결과가 어떻게 만들어졌는지 확인하는 습관**입니다.

- 단계가 끝났다는 표시(마커 · label)와 성공했다는 증거(로그)는 다릅니다. 끝 줄, `^Error`, `^RM-error`, 메시지 요약표를 모두 봅니다.
- 메시지 요약표에는 늘 나오는 숨은 Error가 있습니다. 0이 아니라 기준 run과 같은지로 판정하고, 기준에 없는 줄만 파고듭니다.
- make는 한 번에 하나, DISPLAY 없이, 로그를 보면서 띄웁니다. 출력이 안 보인다고 다시 치지 않습니다.
- 검사 결과는 상한 · 순서 · 범위를 알고 읽습니다. check_lvs의 상한, 첫 check_routes의 위치, check_routes와 check_pg_drc가 보는 범위가 그 예입니다.
- 다른 흐름에서 가져온 설정 값은 이번 run에 맞는지 하나씩 확인합니다.

---

← [다른 공정으로 백엔드 흐름 옮기기 — 체크리스트](02-porting-a-backend-flow.md) · [디지털 백엔드 튜토리얼](README.md) · [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](04-reading-timing-results.md) →
