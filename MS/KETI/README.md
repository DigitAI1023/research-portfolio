# DMT(Discrete Multi-Tone) 변조 기반 고속 인터페이스 기술개발 (KETI 주관과제)

DAC/ADC 기반 DMT 송수신기의 TX/RX DSP를 삼성 14 nm FinFET 공정으로 구현하는 과제입니다. 부채널별 SNR에 맞춰 bit/power loading을 하고 부채널마다 FDE (frequency-domain equalization)로 등화해, notch가 있는 채널에 대응합니다. 1차 칩과 2차 칩은 tape-out을 마쳤고, 3차 칩은 RTL이 확정되어 tape-out 예정입니다.

**사용 도구** — MATLAB (고정소수점 모델링 · SPI 제어 시퀀싱) · VHDL · ModelSim · RFSoC ZCU111, Xilinx Vivado (FPGA 검증) · Synopsys Design Compiler · Cadence Xcelium (P&R 이후 SDF 시뮬레이션)

**측정 장비** — Keysight M8196A AWG · R&S SMA100B signal generator · sampling scope · real-time scope · Total Phase Cheetah SPI Host Adapter

---

## 칩별 수행 내용

| 칩 | 구성 | 수행 내용 | 결과 |
|---|---|---|---|
| **[1차 칩](#1차-칩)** | 1 lane, 32-way<br>Wire bonding | TX/RX DSP 합성, P&R 전후 timing 검증 (SDF)<br>DSP와 DAC/ADC 사이의 핀 순서 확인<br>실리콘 칩 측정 (bit/power loading, FDE 계수 설정) | Point-to-point 채널 **51 Gb/s** (20 GS/s)<br>Multidrop 채널 27 Gb/s (16 GS/s) |
| **[2차 칩](#2차-칩)** | 2 lane, 64-way<br>Flip-chip BGA | MATLAB 모델링, RTL 설계<br>FPGA 검증, 합성<br>P&R 이후 timing 검증 (SDF), signoff | P&R 이후 SDF 시뮬레이션에서 2 lane **128 Gb/s** 동작 확인<br>Tape-out 완료, 칩 측정 중 |
| **[3차 칩](#3차-칩)** | 2 lane, RTL 확정<br>Tape-out 예정 | RTL 설계, FPGA 검증<br>합성 | FEXT +10 dB 시뮬레이션에서 BER **1.1 × 10⁻² → 7.3 × 10⁻⁵**<br>TX DSP 전력 **34 %** 감소 (합성 기준) |

DAC/ADC, PLL, SPI, PCB 보드는 한양대학교와 KETI가 설계했습니다. P&R은 업체가 진행했고, 업체에서 받은 SDF로 timing을 검증했습니다. 제약과 핀 배치를 업체와 협의하기 위해 back-end 흐름을 익혔고, 그 과정은 [TSMC 28 nm Back-end Flow 실습](../PnR-28nm/README.md)에 정리했습니다.

---

## 1차 칩

아래 실측 성능은 DSP와 DAC/ADC를 합친 칩 전체의 결과입니다.

### 구조

![TRX architecture](figures/architecture.png)

TX는 bit/power loading, IFFT, CP 및 동기화 시퀀스 삽입을 수행하고, RX는 동기화, CP 제거, FFT, FDE와 QAM 복조를 수행합니다.

![FFT and scaling](figures/fft-and-scaling.png)

128-tap FFT/IFFT 구조, 고정소수점 스케일링, 가변 CP입니다.

| 항목 | 내용 |
|---|---|
| IFFT / FFT | 128-tap. **32-tap 코어를 재사용**하는 pipelined MDF 구조로 면적 효율 확보 |
| 고정소수점 스케일링 | 15-bit IFFT 출력을 정수·분수부로 나누고 **3-bit 제어로 7-bit 창을 선택** |
| Cyclic prefix | **8 / 16 / 32 tap 가변**. 채널 조건별로 CP 오버헤드 조정 |
| TX 출력 | 7-bit 32-way 병렬 → 7-bit tailless CML DAC → ESD 보호가 있는 T-coil |
| RX 입력 | 8-way time-based SAR ADC → **sign-sign synchronizer** → CP 제거 → FFT → FDE → QAM 복조 |

Sign-sign synchronizer는 [ICCE-Asia 2025 논문](../../publications/README.md)에서 다룬 근사 상관 기법을 적용한 블록입니다.

### Layout과 DSP 면적

![1차 칩 layout](figures/layout-chip1.png)

TX/RX DSP, DAC, ADC, PLL의 위치입니다.

| 블록 | 면적 |
|---|---|
| TX DSP | 550 × 250 µm² |
| RX DSP | 350 × 450 µm² |
| DAC | 215 × 140 µm² |
| ADC | 400 × 150 µm² |
| PLL VCO | 118 × 177 µm² |
| Digital loop filter | 70 × 70 µm² |

Active area는 0.411 mm²이고 그중 71.8 %가 TX/RX DSP입니다. FFT는 RX DSP 로직 면적의 39 %, IFFT는 TX DSP 로직 면적의 53 %입니다.

### PCB layout

![PCB top](figures/pcb-page-1.png)

![PCB bottom](figures/pcb-page-4.png)

![PCB component legend](figures/pcb-page-6.png)

TX/RX PCB 보드의 top copper, bottom copper, 상면 부품 표기 도면입니다.

### 실측 환경

![Setup](figures/measurement-setup.png)

![Lab](figures/lab-setup.jpg)

![Boards](figures/boards.jpg)

실험실 전경과 보드 사진입니다.

| 장비 | 역할 |
|---|---|
| Keysight M8196A AWG | TX / RX 외부 클럭 공급 (TX는 on-chip PLL과 선택 가능) |
| R&S SMA100B signal generator | AWG와 on-chip PLL의 기준 클럭 공급 |
| Sampling scope | 반복 파형 관측 — 아이 다이어그램·지터 |
| Real-time scope | 단발 파형 캡처 — 프레임 단위 동작 확인 |
| **Total Phase Cheetah** SPI Host Adapter | PC ↔ 칩 SPI 제어. 설정 시퀀스는 MATLAB으로 작성 |

칩은 PCB에 wire-bonding해 특성을 측정했습니다. TX/RX DSP는 0.9 V, DAC/ADC는 0.8 V로 동작하며, RX 입력은 AC 결합에 common mode 250 mV입니다.

칩 두 개를 각각 TX 보드와 RX 보드에 올리고, 두 보드 사이에 시험 채널을 연결해 end-to-end data rate와 BER을 측정했습니다. 변환기 클럭은 외부 AWG에서 공급했습니다.

![Pilot-based configuration flow](figures/config-flow.png)

DAC/ADC를 초기화·캘리브레이션한 뒤, 시험 채널마다 다음 순서를 반복합니다. TX가 4-QAM 파일럿을 보내면 RX의 on-chip scope가 수신 샘플을 캡처하고, 호스트 PC가 MATLAB으로 부채널 응답과 SNR을 추정해 TX bit/power loading과 RX FDE 계수를 SPI로 설정합니다. RX가 동기화 시퀀스를 찾지 못하면 호스트가 동기 검출 임계값을 바꿔 다시 탐색하게 하고, 동기가 잡히면 on-chip constellation scanner와 BER counter로 수신 constellation과 BER을 측정합니다.

### 실측 결과

| 조건 | 채널 특성 | Sampling rate | Data rate | Aggregate BER (FEC 전) |
|---|---|---:|---:|---:|
| **Point-to-point 채널** (기준 링크) | 대역 내 notch 없음 · 손실 5 dB | 20 GS/s | **51 Gb/s** | 5.2 × 10⁻³ |
| **Multidrop 채널 — MDB_2G** | 1.8·5.5 GHz notch | 16 GS/s | **27 Gb/s** | 3.9 × 10⁻³ |
| Multidrop 채널 — MDB_2G (추가 측정) | 1.8·5.5 GHz notch | 12 GS/s | 19.1 Gb/s | 1.8 × 10⁻³ |
| Multidrop 채널 — MDB_4G (추가 측정) | 3.5 GHz notch | 12 GS/s | 19.5 Gb/s | 3.1 × 10⁻⁴ |

MDB_2G 두 행은 같은 보드의 결과입니다. 먼저 16 GS/s로 측정했고, 추가 측정에서는 RX 입력에 3 dB attenuator를 넣고 12 GS/s로 측정했습니다.

![Point-to-point constellation and notch channel](figures/p2p-and-notch-channel.png)

위쪽은 point-to-point 채널(20 GS/s)의 64-QAM, 32-QAM constellation이고, 적힌 BER은 측정한 EVM으로 추정한 값입니다. 아래쪽은 multidrop 보드(MDB_2G)의 사진과 채널 응답으로, 1.8 GHz와 5.5 GHz에 notch가 있습니다. 8 GHz 표시는 16 GS/s 측정의 Nyquist 주파수입니다.

![Notch SNR loading constellation](figures/notch-results.png)

Multidrop 채널 MDB_2G(16 GS/s)의 부채널 SNR, bit/power loading, constellation입니다. SNR이 10 dB보다 낮은 부채널에는 비트를 배정하지 않습니다.

#### Multidrop bus 추가 측정

![Module link topologies](figures/p2p-vs-multidrop.png)

Point-to-point 구조(a)에서는 base controller가 모듈마다 전용 PHY를 두고, multidrop 구조(b)에서는 여러 모듈이 base controller의 PHY 하나를 공통 버스로 공유합니다. 각 분기점과 그 분기점에 연결된 부하가 임피던스 불연속을 만들고, 직접 신호와 반사 신호가 상쇄되는 주파수에서 채널 응답에 깊은 notch가 생깁니다. 추가 측정에서는 notch 위치가 다른 multidrop 보드 두 개(MDB_2G·MDB_4G, 둘 다 선로마다 open stub 1개)를 각각 시험 채널로 연결해 링크를 측정했습니다.

![MDB channel responses](figures/mdb-channels.png)

MDB_2G와 MDB_4G의 채널 응답입니다. 두 보드 모두 12 GS/s에서 RX 입력에 3 dB attenuator를 넣고 측정했으며, MDB_2G의 1.8·5.5 GHz notch와 MDB_4G의 3.5 GHz notch는 모두 Nyquist 주파수(6 GHz)보다 낮습니다. Notch 손실은 MDB_2G가 1.8 GHz에서 31.5 dB, 5.5 GHz에서 26.0 dB이고, MDB_4G가 3.5 GHz에서 28.5 dB입니다. MDB_2G에서는 더 깊은 1.8 GHz notch 근처의 18–20번, MDB_4G에서는 3.5 GHz notch 근처의 35–38번 부채널에 비트를 할당하지 않았습니다. 16·32·48번 부채널(1.5·3.0·4.5 GHz)은 두 보드 모두 8-way time-interleaved ADC의 interleaving spur(Fs/8의 배수)를 피하려고 비워 두었습니다.

![Subchannel SNR and constellations](figures/snr-constellations.png)

파일럿으로 구한 부채널 SNR(a–c)과 수신 constellation(d–i)입니다. 그림에 적힌 BER은 multidrop 두 보드에서는 해당 캡처 한 장의 값이고, point-to-point 기준 링크의 (d)·(g)에서는 측정한 EVM으로 추정한 값입니다. 실측 결과 표의 aggregate BER은 비트를 실은 모든 부채널의 bitstream에서 집계한 결과입니다.

두 보드 모두 CP 8 samples로 측정했고, bit/sample(data rate ÷ sampling rate, CP 포함)은 1.6입니다. Point-to-point 채널(20 GS/s, 51 Gb/s)은 2.55입니다.

### 전력

![Power](figures/power.png)

Point-to-point 기준 링크에서 51 Gb/s로 동작할 때 TRX 전력은 551 mW(10.8 pJ/b)입니다. RX DSP(181 mW)와 TX DSP(173 mW)가 전체의 64 %를 차지하고, DAC는 99 mW, ADC는 77 mW, TX 클럭 분배는 22 mW를 소비합니다.

---

## 2차 칩

1차 칩의 문제 세 가지를 회로로 개선했습니다.

| 1차 칩의 문제 | 설계한 회로 | 효과 |
|---|---|---|
| 32 GS/s에 필요한 clock에 못 미침 | **64-way 병렬 구조**<br>(필요한 clock 1 GHz → 500 MHz) | 500 MHz clock으로 32 GS/s<br>(P&R 이후 시뮬레이션) |
| 동기 위치를 놓치거나 두 번 검출 | **256-sample 동기 회로**<br>(기준 신호 길이 4배, 곱셈기 없음) | Peak와 잡음의 차이 약 6 dB 개선<br>(계산값) |
| 일부 constellation이 밀림<br>(ADC의 interleaving spur) | **Centering adder**<br>(부채널별 덧셈 보정) | 등화로 없앨 수 없는 오차를 제거 |

세 회로의 MATLAB 모델과 RTL을 만들어 FPGA에서 검증하고, TX/RX DSP를 합성했습니다. P&R 이후 SDF 시뮬레이션에서 2 lane **128 Gb/s** 동작을 확인하고 signoff했습니다. 128 Gb/s는 시뮬레이션 결과이며, 칩은 tape-out을 마치고 측정 중입니다.

### Centering adder

- **문제** — DAC의 clock 누설과 ADC의 interleaving 때문에 spur가 생깁니다. 같은 주파수의 부채널에 늘 같은 값이 더해져 constellation이 한쪽으로 밀리고, 더해진 오차라서 곱셈인 등화로는 없앨 수 없습니다.
- **수행 내용** — 부채널마다 I, Q 값을 더하는 회로를 TX(IFFT 앞)와 RX(FDE 뒤)에 설계했습니다. 보정값은 칩에서 SPI로 조정합니다.
- **결과** — RTL 시뮬레이션과 FPGA(RFSoC)에서 동작을 확인했고, 2차 칩에서도 해당 부채널의 SNR과 constellation 중심이 회복됐습니다.

---

## 3차 칩

2 lane RX에 FEXT 제거를, TX에 clock gating을 추가했습니다. RTL이 확정되어 tape-out 예정입니다.

### FEXT 제거

- **문제** — 2 lane으로 확장함에 따라 옆 lane 신호가 섞여 constellation이 퍼집니다 (FEXT, far-end crosstalk).
- **수행 내용** — FFT 뒤에서 상대 lane의 값에 부채널별 복소 계수를 곱해 더하는 FEXT 제거 회로를 64-way DSP에 맞춰 확장했고, 부채널마다 켜고 끌 수 있게 했습니다. RTL 설계와 합성을 했고, 실제 FEXT 보드를 RFSoC의 DAC과 ADC 사이에 연결해 검증했습니다.
- **결과** — 모델 시뮬레이션에서 BER이 아래와 같이 낮아졌습니다.

| 조건 | FEXT 제거 전 BER | FEXT 제거 후 BER |
|---|---:|---:|
| FEXT +10 dB | 1.1 × 10⁻² | **7.3 × 10⁻⁵** |
| 기본 채널 | 2.3 × 10⁻⁴ | 6.0 × 10⁻⁵ |

RTL은 fixed-point 모델과 일치합니다. FEXT 보드 실험(FEXT 제거 회로 on)에서 lane별 BER은 1.3 × 10⁻⁶, 6.3 × 10⁻⁸이었습니다.

### Clock gating

- **문제** — 1차 칩은 전력 소모가 크고, 그중 64 %를 DSP가 씁니다 (551 mW 중 354 mW, 51 Gb/s 실측). 값이 바뀌지 않는 register에도 clock이 계속 들어갑니다.
- **수행 내용** — 3차 칩 TX DSP에 clock gating을 추가하고 합성을 최적화했습니다 (compile_ultra).
- **결과** — 같은 회로의 기존 합성과 비교해 TX DSP 전력이 **34 %**, 셀 면적이 **32 %** 줄었습니다 (합성 netlist 기준). Netlist 시뮬레이션은 RTL과 일치합니다.

---

[RFSoC 단계별 검증](../RFSoC/README.md) · [← 석사 연구](../README.md)

