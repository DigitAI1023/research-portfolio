# 석사 과정

DGIST CASSP Lab. 고속 유선 인터페이스용 DMT DSP의 MATLAB 모델링, RTL 설계, FPGA 검증, 합성, P&R, 실리콘 칩 측정을 다뤘습니다.

| 프로젝트 | 분야 | 대표 결과 |
|---|---|---|
| [DMT 변조 기반 고속 인터페이스 기술개발 (KETI 주관과제)](KETI/README.md) | 14 nm CMOS TX/RX DSP<br>1차 칩 : 합성, timing 검증, 실리콘 칩 측정 (송수신기 전체)<br>2차 칩부터 : MATLAB 모델링, RTL 설계, FPGA 검증, 합성 | 1차 칩 실측 **51 Gb/s**<br>2차 칩 2 lane **128 Gb/s** (P&R 이후 SDF 시뮬레이션), tape-out 완료<br>3차 칩 TX DSP 전력 **34 %** 감소 (합성 기준), tape-out 예정 |
| [On-chip Adaptive Bit/Power Loading and Equalization](Adaptive-BPL/README.md) | 석사학위논문<br>MATLAB 모델링, RTL 설계, FPGA 검증, 합성, 28 nm CMOS P&R | 채널이 바뀐 뒤 EVM **29.3 → 11.7 %** 회복<br>BER **1.4 × 10⁻¹ → 1.8 × 10⁻⁷** (FPGA 측정)<br>28 nm CMOS에서 750 MHz (48 GS/s) P&R |
| [광대역 칩간 인터페이스](Samsung-NRF/README.md) | 삼성미래기술 · NRF · 28 nm CMOS<br>3L4W (3-lane 4-wire) 인터페이스의 RX DSP와 디코더 | 상관 잡음 제거 디코더 OFF → ON에서 BER **0.161 → 5.34 × 10⁻⁴** (FPGA 측정) |
| [RFSoC 하드웨어 검증](RFSoC/README.md) | ZCU111 · 단계별 검증 방법론 | 최대 **128-QAM** constellation 확인 |
| [TSMC 28 nm Back-end Flow 실습](PnR-28nm/README.md) | 예제 설계(32-tap FFT) · DC → P&R → signoff 전 과정 | LVS clean · **WNS/TNS 0** |
| [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](SS28-Backend-Porting/README.md) | 실제 칩의 디지털 DSP 블록 · ICC2 RM | 첫 P&R 완료 · LVS **CORRECT** |
| [Mixed-Signal 회로 설계](Mixed-Signal/README.md) | 수업 프로젝트 · 28 nm | LC VCO FoM **186.68 dBc/Hz** |

---

## 흐름

**DMT 송수신기** — KETI 주관과제에서 14 nm CMOS DMT 칩의 **TX/RX DSP를 맡았습니다.** 1차 칩에서는 합성과 timing 검증을 하고 실리콘 칩으로 송수신기 전체를 측정했으며, point-to-point 채널에서 51 Gb/s를 측정했습니다. 2차 칩부터는 MATLAB 모델링, RTL 설계, FPGA 검증, 합성을 직접 했습니다. 2차 칩은 1차 칩의 문제를 64-way 병렬 구조, 256-sample 동기 회로, centering adder로 개선했고, P&R 이후 SDF 시뮬레이션에서 2 lane 128 Gb/s 동작을 확인하고 tape-out을 마쳤습니다. 3차 칩에는 FEXT cancellation과 clock gating을 추가했으며, RTL이 확정되어 tape-out 예정입니다.

**Back-end** — KETI 과제에서 P&R 업체와 제약, 핀 배치를 협의하기 위해 back-end 흐름을 익혔습니다. 32-tap FFT를 예제로 **DC 합성부터 P&R, signoff까지 28 nm CMOS에서 직접 수행했습니다.**

**석사학위논문** — KETI 과제 칩은 채널이 바뀔 때마다 PC에서 다시 측정하고 설정해야 합니다. 석사학위논문에서는 이 과정을 칩 안의 제어 루프로 만들어 MATLAB 모델링부터 RTL 설계까지 직접 했습니다. EVM monitor가 수신 오차를 재면 BPL (bit and power loading) engine이 부채널별 bit와 전력을, SS-LMS engine이 등화 계수를 갱신해 **채널이 바뀌어도 외부 명령 없이 설정을 다시 맞춥니다.** TX와 RX를 ZCU111 RFSoC 한 대에 구현해 실시간으로 검증했고 (EVM 29.3 → 11.7 % 회복, 2.80 Gb/s에서 BER 1.4 × 10⁻¹ → 1.8 × 10⁻⁷), 같은 TX/RX DSP를 28 nm CMOS에서 750 MHz (48 GS/s)로 P&R했습니다.

**레인 확장** — 삼성미래기술·NRF 과제에서는 같은 DMT 데이터패스를 다중 레인으로 확장했습니다. 3개 lane을 4개 wire로 보내면서 레인 간 상관 잡음을 디지털 영역에서 상쇄합니다.

**검증 기반** — 위 세 과제 모두 RFSoC로 실시간 검증했습니다. 단계별 검증 방법론을 별도 페이지로 정리했습니다.

**공정 포팅** — 실습 다음에는 실제 칩 블록의 back-end 흐름을 맡았습니다. TSMC 28 nm에서 쓰던 원래 흐름을 Samsung 28 nm로 옮기고 있습니다. 첫 run에서 합성, P&R, 추출, STA를 에러 없이 마쳤고, Calibre LVS도 일치했습니다. 진행 상황은 [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](SS28-Backend-Porting/README.md)에, 이 과정에서 정리한 내용은 [디지털 백엔드 튜토리얼](../tutorials/README.md)에 묶었습니다.

**회로 설계** — 수업 프로젝트로 BGR, LC VCO, Charge-Pump PLL을 28 nm에서 설계했습니다.

---

## 발표 · 논문

| 제목 | 게재 / 발표 |
|---|---|
| *A 76-Gb/s DSP-DAC-Based Discrete Multitone Wireline Transmitter in 5-nm FinFET* | IEEE JSSC, 2026. 7 |
| *Approximation of Cross Correlation for Energy-Efficient Synchronization of Discrete Multitone Wireline Transceivers* | IEEE/IEIE ICCE-Asia 2025 (구두 발표) |
| *A Discrete Multitone Wireline Transceiver With On-Chip Adaptive Bit and Power Loading and Equalization* | DGIST 석사학위논문 (2027, 심사 통과) |

**→ [논문 · 발표 전체 보기](../publications/README.md)**

---

[← 메인으로](../README.md)
