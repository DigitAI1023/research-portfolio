# 석사 과정

DGIST CASSP Lab. 고속 유선 통신 DSP의 알고리즘 설계부터 RTL 구현, FPGA 실시간 검증, 실칩 측정까지 다뤘습니다.

| 프로젝트 | 분야 | 대표 결과 |
|---|---|---|
| [KETI DMT Transceiver](KETI/README.md) | 14 nm FinFET · DSP 합성·timing 검증 → tape-out → 실측 | point-to-point **51 Gb/s** · 551 mW · multidrop 보드 2종 측정 |
| [On-chip Adaptive Bit/Power Loading and Equalization](Adaptive-BPL/README.md) | 석사학위논문 · RTL → RFSoC → 28 nm P&R | 온칩 재적응 BER **1.4 × 10⁻¹ → 1.8 × 10⁻⁷** · 2.80 Gb/s |
| [광대역 칩간 인터페이스](Samsung-NRF/README.md) | 삼성미래기술 · NRF · TSMC 28 nm | 디코더 ON/OFF **BER 300배** |
| [RFSoC 하드웨어 검증](RFSoC/README.md) | ZCU111 · 단계별 검증 방법론 | 최대 **128-QAM** 성상 확인 |
| [TSMC 28 nm Back-end Flow 실습](PnR-28nm/README.md) | 예제 설계(32-tap FFT) · DC → PnR → sign-off 전 과정 | LVS clean · **WNS/TNS 0** |
| [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](SS28-Backend-Porting/README.md) | 실제 칩의 디지털 DSP 블록 · ICC2 RM | 1차 PnR 완주 · LVS **CORRECT** |
| [Mixed-Signal 회로 설계](Mixed-Signal/README.md) | 수업 프로젝트 · 28 nm | LC VCO FoM **186.68 dBc/Hz** |

---

## 흐름

**DMT 송수신기** — KETI 과제에서 삼성 14 nm FinFET DMT TRX의 **TX/RX DSP를 맡았습니다.** 1차 칩에서는 TX DSP에 메모리단을 추가하고, TX/RX DSP의 합성과 timing 검증을 했습니다. 2차 칩부터는 MATLAB 모델링, RTL, FPGA 검증, 합성을 직접 했습니다. 1차 칩은 tape-out과 실측까지 마쳤고, 여기서 쓴 bit/power loading은 호스트 PC가 계산해 SPI로 써 넣는 방식이었습니다.

**Back-end** — KETI 칩의 PnR은 외주였습니다. 업체와 제대로 협의하려면 흐름을 알아야 해서, 32-tap FFT를 예제로 **DC 합성부터 PnR·sign-off까지 TSMC 28 nm에서 직접 돌려봤습니다.**

**칩 안으로** — 석사학위논문에서는 비트·전력 할당과 등화를 모두 칩 안에서 갱신하는 실시간 DMT 송수신기를 설계했습니다. EVM 모니터가 수신 파일럿의 부채널별 오차 에너지를 재고, 같은 파일럿 창에서 BPL 엔진이 비트 할당·송신 전력 할당 계수·수신 데이터 이득을, 파일럿 SS-LMS 엔진이 FDE 계수를 갱신해 **채널이 바뀐 뒤 할당 프로파일과 등화기를 호스트 연산 없이 복원합니다.** ZCU111 RFSoC에서 실시간으로 검증했고(변경된 채널, 2.80 Gb/s에서 BER 1.4 × 10⁻¹ → 1.8 × 10⁻⁷), 같은 TX/RX DSP를 28 nm CMOS로 P&R했습니다. RFSoC에서는 TX·RX DSP가 한 칩에 있어 수신측 BPL 엔진이 송신 설정을 내부 경로로 직접 쓰며, 송·수신 칩이 분리된 링크에는 이 설정을 전할 back-channel이 필요합니다.

**레인 확장** — 삼성미래기술·NRF 과제에서는 같은 DMT 데이터패스를 다중 레인으로 확장했습니다. 3개 lane을 4개 wire로 보내면서 레인 간 상관 잡음을 디지털 영역에서 상쇄합니다.

**검증 기반** — 위 세 과제 모두 RFSoC로 실시간 검증했습니다. 단계별 검증 방법론을 별도 페이지로 정리했습니다.

**공정 포팅** — 실습 다음에는 실제 칩 블록의 back-end 흐름을 맡았습니다. TSMC 28 nm에서 쓰던 원래 흐름을 Samsung 28 nm로 옮기고 있습니다. 1차로 합성부터 PnR · 추출 · STA까지 에러 없이 끝까지 돌렸고, Calibre LVS도 일치했습니다. 진행 상황은 [Back-end Flow 포팅 — TSMC 28 nm → Samsung 28 nm](SS28-Backend-Porting/README.md)에, 이 과정에서 정리한 내용은 [디지털 백엔드 튜토리얼](../tutorials/README.md)에 묶었습니다.

**회로 설계** — 수업 프로젝트로 BGR, LC VCO, Charge-Pump PLL을 28 nm에서 설계했습니다.

---

## 발표 · 논문

| 제목 | 발표 | 상태 |
|---|---|---|
| *Approximation of Cross Correlation for Energy-Efficient Synchronization of Discrete Multitone Wireline Transceivers* | 2025 IEEE ICCE-Asia | 발표 완료 |
| *A 51 Gb/s DAC/ADC-Based Discrete Multitone Wireline Transceiver Datapath in 14 nm FinFET* | IEEE ISSCC 2027 투고 | 심사 중 |
| *A Discrete Multitone Wireline Transceiver With On-Chip Adaptive Bit and Power Loading and Equalization* | DGIST 석사학위논문 (2027) | 심사 통과 (2026-11) |

**→ [논문 · 발표 전체 보기](../publications/README.md)**

---

[← 메인으로](../README.md)
