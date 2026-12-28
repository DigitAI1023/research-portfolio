# Gayoung Kang — Circuit and System Design

고속 유선 인터페이스용 DAC/ADC-based Discrete Multitone (DMT) DSP를 설계합니다. MATLAB 모델링, RTL 설계, FPGA 검증, 합성, P&R, 실리콘 칩 측정을 다뤘고, 아날로그 회로 설계와 full-custom layout도 경험했습니다.

> 프로젝트별 수행 내용과 결과는 각 페이지에 정리했습니다.

<br>

## 📂 [석사 과정](MS/README.md) — DGIST CASSP Lab

| 프로젝트 | 분야 | 대표 결과 |
|---|---|---|
| [DMT 변조 기반 고속 인터페이스 기술개발 (KETI 주관과제)](MS/KETI/README.md) | 삼성 14 nm FinFET TX/RX DSP<br>1차 칩 : 합성, timing 검증, 칩 측정<br>2차 칩부터 : MATLAB 모델링, RTL 설계, FPGA 검증, 합성 | 1차 칩 실측 **51 Gb/s**<br>2차 칩 2 lane **128 Gb/s** (P&R 이후 SDF 시뮬레이션), tape-out 완료<br>3차 칩 TX DSP 전력 **34 %** 감소 (합성 기준), tape-out 예정 |
| [On-chip Adaptive Bit/Power Loading and Equalization](MS/Adaptive-BPL/README.md) | 석사학위논문<br>RTL 설계, FPGA 검증, 합성, TSMC 28 nm P&R | 채널이 바뀐 뒤 EVM **29.3 → 11.7 %** 회복<br>BER **1.4 × 10⁻¹ → 1.8 × 10⁻⁷** (FPGA 측정)<br>TSMC 28 nm에서 750 MHz (48 GS/s) P&R |
| [광대역 칩간 인터페이스](MS/Samsung-NRF/README.md) | 삼성미래기술 · NRF · TSMC 28 nm<br>3L4W (3-lane 4-wire) 인터페이스의 RX DSP와 디코더 | 상관 잡음 제거 디코더 OFF → ON에서 BER **0.161 → 5.34 × 10⁻⁴** (FPGA 측정) |
| [RFSoC 하드웨어 검증](MS/RFSoC/README.md) | ZCU111 · 단계별 검증 방법론 | 최대 **128-QAM** constellation 확인 |
| [TSMC 28 nm Back-end Flow 실습](MS/PnR-28nm/README.md) | 예제 설계(32-tap FFT) · DC → P&R → signoff 전 과정 | LVS clean · **WNS/TNS 0** |
| [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](MS/SS28-Backend-Porting/README.md) | 실제 칩의 디지털 DSP 블록 · ICC2 RM | 첫 P&R 완료 · LVS **CORRECT** |
| [Mixed-Signal 회로 설계](MS/Mixed-Signal/README.md) | 수업 프로젝트 · 28 nm | LC VCO FoM **186.68 dBc/Hz** |

<table>
<tr>
<td width="50%" align="center"><img src="MS/KETI/figures/layout-chip1.png" alt="1차 칩 layout과 TX DSP, RX DSP, DAC, ADC 위치"></td>
<td width="50%"><img src="MS/Adaptive-BPL/figures/thesis-architecture.png" alt="On-chip adaptation loop"></td>
</tr>
<tr>
<td>KETI 과제 1차 칩 (14 nm FinFET) layout</td>
<td>석사학위논문 — bit/power loading (BPL)과 등화 (FDE)를 칩 안에서 갱신하는 DMT 송수신기</td>
</tr>
</table>

<br>

---

## 📂 [학부 과정](BS/README.md) — 홍익대학교 전자전기공학부

| 프로젝트 | 분야 | 대표 결과 |
|---|---|---|
| [Regulated-Supply 8-Phase Ring VCO](BS/Ring-VCO/README.md) | 아날로그 · CMOS 90 nm | supply ripple **100 mV → 6.27 mV** |
| [2D FSM 기반 Stochastic Computing](BS/Stochastic-Computing/README.md) | 디지털 · 학부연구생 | FoM **1.37× 개선** · IEEE TENCON |
| [LEGv8 ARM CPU EX단 최적화](BS/LEGv8-CPU/README.md) | 디지털 · 45 nm | EX stage **6.71 → 4.88 ns** |
| [1-bit Full Adder Layout](BS/Full-Adder-Layout/README.md) | Layout · CMOS 90 nm | 6.8 × 4 µm² |
| [2-Stage Cascode Amplifier](BS/Amplifier-Design/README.md) | 아날로그 · 이산소자 | 목표 gain 51 → 시뮬레이션 **51.0** |
| [DGIST 연구 인턴](BS/DGIST-Internship/README.md) | PCB · full-custom | Ring OSC **PEX 9.35 → 4.75 GHz** |

<table>
<tr>
<td width="50%"><img src="BS/Ring-VCO/figures/vco-system.png" alt="Ring VCO"></td>
<td width="50%"><img src="BS/DGIST-Internship/figures/ro-layout.png" alt="Ring OSC layout"></td>
</tr>
<tr>
<td>Regulated-Supply 8-Phase Ring VCO — CMOS 90 nm</td>
<td>Ring Oscillator full-custom layout — TSMC 28 nm</td>
</tr>
</table>

<br>

---

## 📄 [논문 · 발표](publications/README.md)

| 제목 | 게재 / 발표 |
|---|---|
| *A 76-Gb/s DSP-DAC-Based Discrete Multitone Wireline Transmitter in 5-nm FinFET* | IEEE JSSC, 2026. 7 |
| *Approximation of Cross Correlation for Energy-Efficient Synchronization of Discrete Multitone Wireline Transceivers* | IEEE/IEIE ICCE-Asia 2025 (구두 발표) |
| *Practical 2D FSM for Stochastic Computing with Improved Hardware Efficiency and Accuracy* | IEEE TENCON 2025 (포스터 발표) |
| *Mitigating Data Hazards in LEGv8 ARM Processor Using Geometric Approximation Speed Unit* | 반도체공학회 2024 하계 (포스터 발표) |
| *A Discrete Multitone Wireline Transceiver With On-Chip Adaptive Bit and Power Loading and Equalization* | DGIST 석사학위논문 (2027, 심사 통과) |

<br>

---

## 📘 [디지털 백엔드 튜토리얼](tutorials/README.md)

| 튜토리얼 | 내용 |
|---|---|
| [디지털 백엔드 흐름 한눈에 보기 (RTL → GDS)](tutorials/01-backend-flow-overview.md) | 단계마다 하는 일 · 넘기는 파일 · 확인할 것 |
| [다른 공정으로 백엔드 흐름 옮기기 — 체크리스트](tutorials/02-porting-a-backend-flow.md) | 공정을 바꿀 때 확인할 항목과 이유 |
| [ICC2 Reference Methodology — 단계 실행과 성공 판정](tutorials/03-icc2-rm-run-and-check.md) | 한 단계씩 실행하고 로그로 성공을 판정하기 |
| [타이밍 결과 읽기 — setup · hold · 코너 · CCD · SI](tutorials/04-reading-timing-results.md) | 같은 기준으로 비교하고, 숫자가 움직이는 이유 찾기 |
| [사인오프 준비 — 추출 · STA · DRC/LVS · 게이트 시뮬레이션 · IR/EM](tutorials/05-signoff-prep.md) | PnR이 끝난 블록을 사인오프 툴로 다시 재기 |

<br>

---

## 사용 도구 · 언어

### 언어

| 언어 | 사용한 곳 |
|---|---|
| **VHDL** | KETI 과제 (2차 칩부터), On-chip Adaptive BPL·FDE, 3L4W 인터페이스 — DSP RTL 전반 |
| **Verilog HDL** | 2D FSM Stochastic Computing, LEGv8 ARM CPU |
| **MATLAB** | 전 과제 — 고정소수점 시뮬레이터, HDL 자동 생성, SPI 제어, 결과 분석, back-end flow 자동화 |
| **Tcl** | 합성 제약(`cons.tcl`), ICC P&R 스크립트, PrimeTime STA, Vivado |

### EDA 도구

| 분류 | 도구 | 사용한 프로젝트 |
|---|---|---|
| **RTL 검증** | ModelSim | KETI 과제, On-chip Adaptive BPL·FDE, 3L4W 인터페이스 — FXP 모델과 bit-exact 대조 |
| | Cadence Xcelium | KETI 과제 — P&R 이후 SDF 시뮬레이션 |
| | Xilinx Vivado | RFSoC 구현·ILA 캡처, LEGv8 CPU RTL 시뮬레이션 |
| **합성 · Back-end** | Synopsys Design Compiler | KETI 과제, On-chip Adaptive BPL·FDE, 3L4W 인터페이스, TSMC 28 nm P&R 실습, 2D FSM, LEGv8 CPU |
| | Synopsys Formality | RTL ↔ netlist 등가 검증 |
| | Synopsys PrimeTime | Pre-STA · Post-STA · PT-ECO |
| | Synopsys IC Compiler | P&R — floorplan · powerplan · CTS · route · chip finish (3L4W 인터페이스, TSMC 28 nm P&R 실습) |
| | Synopsys IC Compiler II | P&R — On-chip Adaptive BPL·FDE (TSMC 28 nm), Reference Methodology 흐름 포팅 (Back-end Flow 포팅) |
| | Ansys RedHawk | VCD 기반 전력·IR-drop 해석 (On-chip Adaptive BPL·FDE, TSMC 28 nm HPC+) |
| | Synopsys StarRC | 기생 성분 추출 (SPEF) |
| **커스텀 회로** | Cadence Virtuoso | LC VCO · BGR · CP-PLL (28 nm), Ring VCO (90 nm), Ring OSC (TSMC 28 nm) |
| | Spectre ADE | transient · AC · S-parameter · PSS · pnoise · parametric sweep |
| | HSPICE | Ring VCO |
| | PSpice | 2-stage cascode amplifier |
| **Layout · 검증** | Cadence Virtuoso Layout | TSMC 28 nm Ring Oscillator, GDS merge |
| | Siemens Calibre | DRC · LVS · PEX, signoff |
| | Microwind | CMOS 90 nm full adder — λ 기반 layout |
| **PCB** | Altium Designer | RF up/down converter 보드 (schematic · layout · DFM/DRC) |

### 하드웨어 · 측정 장비

| 장비 | 사용한 곳 |
|---|---|
| **RFSoC ZCU111 / ZCU208** | DMT TRX 실시간 검증, 2보드 칩간 통신 |
| RFMC500 / VFE-100 front-end card | 4-lane differential 구성 |
| XM500 interface board | 학위논문 RFSoC 측정 — DAC/ADC와 외부 MDB 채널 연결 |
| ISI · notch · MDB(multidrop) channel board | 채널 조건별 측정 |
| **AWG** — Keysight M8196A, M8199A | 14 nm DMT 칩 측정 |
| **Sampling scope** — Keysight DCA-X 86100D | 14 nm DMT 칩 측정 |
| **Real-time scope** — Keysight EXR258A, DSAX96204Q | 14 nm DMT 칩 측정 |
| **Signal generator** — R&S SMA100B, Signal Hound VSG25A | 14 nm DMT 칩 측정의 기준 클럭 (SMA100B), 2보드 클럭 동기화 (VSG25A) |
| **SPI adapter** — Total Phase Cheetah | PC ↔ 칩 SPI 제어 (MATLAB 시퀀싱) |
| Phase shifter · Power splitter | 보드 간 기준 클럭 분배·위상 정렬 |

### 공정

| 공정 | 프로젝트 |
|---|---|
| **삼성 14 nm FinFET** | KETI 과제 — 1차, 2차 칩 tape-out 완료, 3차 칩 RTL 확정 (tape-out 예정) |
| **TSMC 28 nm** | On-chip Adaptive BPL·FDE (P&R 완료), 3L4W 인터페이스 (tape-out 예정), Ring Oscillator full-custom, P&R 실습, Mixed-Signal |
| **Samsung 28 nm** | Back-end Flow 포팅 — 디지털 DSP 블록 (진행 중) |
| CMOS 90 nm | Ring VCO, 1-bit Full Adder |
| Nangate 45 nm Open Cell | 2D FSM, LEGv8 ARM CPU 합성 |

<br>

## 다루는 범위

| | |
|---|---|
| **알고리즘 · 모델링** | 고정소수점 시뮬레이터, bit/power loading, FEXT 제거, 상관 잡음 상쇄 |
| **RTL 설계** | MATLAB→HDL 자동 생성, bit-exact 검증, 합성, clock gating |
| **FPGA 검증** | 실시간 constellation·BER 측정, SPI 제어, 2보드 클럭 동기화 |
| **실리콘 칩 측정** | 14 nm FinFET DMT 칩, 고속 측정 장비, MATLAB SPI 제어 |
| **PCB 설계** | RF up/down converter 보드 (Altium Designer) |
| **디지털 Back-end** | 합성 · P&R (ICC / ICC2 RM) · 기생 추출 · STA · DRC/LVS, 공정 포팅 |
| **아날로그 회로** | Ring VCO, LC VCO, BGR, CP-PLL, 증폭기 |
| **Layout** | CMOS 90 nm · TSMC 28 nm full-custom, DRC/LVS, PEX |
