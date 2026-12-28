# 산업통상자원부 과제 DMT Transceiver

DAC/ADC 기반 DMT 송수신기. 채널별 SNR에 따른 비트·전력 할당과 FDE를 통해 주파수 선택적 채널에 대응합니다. **삼성 14 nm FinFET 공정으로 tape-out**했습니다.

**사용 도구** — MATLAB (고정소수점 모델링 · SPI 제어 시퀀싱) · VHDL · ModelSim · Cadence Xcelium (post-simulation) · Synopsys Design Compiler

**측정 장비** — Keysight M8196A AWG · 샘플링 오실로스코프 · real-time 오실로스코프 · Total Phase Cheetah SPI Host Adapter

---

## 본인 담당 범위

여러 기관이 블록을 나눠 맡은 공동 과제입니다. **본인은 TX / RX DMT DSP에 참여했고, 칩마다 한 일이 다릅니다.**

| 블록 | 담당 |
|---|---|
| **TX / RX DMT DSP** | **DGIST CASSP Lab** — 본인이 한 일은 아래 표 |
| DAC · ADC | 한양대학교 |
| PLL · SPI | KETI |
| PnR | 외주 |
| PCB 보드 | KETI · 한양대학교 |

| 칩 | 본인이 한 일 |
|---|---|
| **1차 칩** (이 페이지의 칩) | TX DSP에 메모리단 추가, TX/RX DSP 합성, PnR 전후 timing 검증 (SDF), DAC/ADC와의 핀 순서 확인, 칩 측정 (공동) |
| **2차 칩부터** | MATLAB 고정소수점 모델링, VHDL RTL, FPGA 검증, DC 합성, PnR 뒤 timing 검증 (SDF)과 signoff |

PnR은 모든 칩에서 외주로 진행됐고, 본인은 업체에서 받은 SDF로 timing을 검증했습니다. 넘겨줄 RTL의 제약과 핀 배치를 제대로 협의하기 위해 back-end 흐름을 따로 익혔고, 그 과정은 [TSMC 28 nm Back-end Flow 실습](../PnR-28nm/README.md)에 정리했습니다.

> 아래 성능은 1차 칩에서 위 블록들이 합쳐진 **시스템 전체 결과**입니다.
>
> 자세한 내용은 [논문 · 발표 페이지](../../publications/README.md)를 참고하세요.

## 설계 IP 구조

![TRX architecture](figures/architecture.png)

TX는 비트·전력 로딩, IFFT, CP 및 동기화 시퀀스 삽입을 수행하고, RX는 동기화, CP 제거, FFT, FDE와 QAM 복조를 수행합니다.

![FFT and scaling](figures/fft-and-scaling.png)

128-tap FFT/IFFT 구조, 고정소수점 스케일링 및 가변 CP를 설명하는 원고 figure입니다.

## Layout과 die photo

![Layout and die](figures/layout-die.png)

원고 Fig. 7. TX/RX DSP와 데이터 변환기 위치 및 DSP 면적 구성을 함께 제시합니다.

## PCB layout

![PCB top](figures/pcb-page-1.png)

![PCB bottom](figures/pcb-page-4.png)

![PCB component legend](figures/pcb-page-6.png)

TX/RX PCB 보드의 top copper, bottom copper, 상면 부품 표기 도면입니다. 본 페이지에서는 도면을 통해 보드 구성을 보여줍니다.
## 모델링과 RTL 검증

고정소수점 모델링, power-loader 정밀도 검토 및 TX/RX RTL 검증을 설명합니다. 초기 설계의 시뮬레이션 결과와 이후 원고의 실칩 측정을 구분해 개발 과정으로 연결합니다.

128 Gb/s는 최종 과제 목표이며 본 포트폴리오의 실측 달성값으로 사용하지 않습니다.

## 실측 환경

![Setup](figures/measurement-setup.png)

![Lab](figures/lab-setup.jpg)

![Boards](figures/boards.jpg)

실험실 전경과 보드 사진입니다. 

| 장비 | 역할 |
|---|---|
| Keysight M8196A AWG | TX / RX 외부 클럭 공급 (TX는 on-chip PLL과 선택 가능) |
| 샘플링 오실로스코프 | 반복 파형 관측 — 아이 다이어그램·지터 |
| Real-time 오실로스코프 | 단발 파형 캡처 — 프레임 단위 동작 확인 |
| **Total Phase Cheetah** SPI Host Adapter | PC ↔ 칩 SPI 제어. 설정 시퀀스는 MATLAB으로 작성 |

칩은 PCB에 wire-bonding해 특성을 측정했습니다. TX/RX DSP는 0.9 V, DAC/ADC는 0.8 V로 동작하며, RX 입력은 AC 결합에 common mode 250 mV입니다.

칩 두 개를 각각 TX 보드와 RX 보드에 올리고, 두 보드 사이에 시험 채널을 연결해 end-to-end data rate와 BER을 측정했습니다. 변환기 클럭은 외부 AWG에서 공급했습니다.

![Pilot-based configuration flow](figures/config-flow.png)

DAC/ADC를 초기화·캘리브레이션한 뒤, 시험 채널마다 다음 순서를 반복합니다. TX가 4-QAM 파일럿을 보내면 RX의 on-chip scope가 수신 샘플을 캡처하고, 호스트 PC가 MATLAB으로 부채널 응답과 SNR을 추정해 TX 비트·전력 로딩과 RX FDE 계수를 SPI로 설정합니다. RX가 동기화 시퀀스를 찾지 못하면 호스트가 동기 검출 임계값을 바꿔 다시 탐색하게 하고, 동기가 잡히면 on-chip constellation scanner와 BER counter로 수신 constellation과 BER을 측정합니다.

## 실측 결과

| 조건 | 채널 특성 | Sampling rate | Data rate | Aggregate BER |
|---|---|---:|---:|---:|
| Point-to-point 기준 링크 | 대역 내 notch 없음 · 손실 5 dB | 20 GS/s | 51 Gb/s | 5.2 × 10⁻³ |
| Notch 채널 (MDB_2G 보드) | 1.8·5.5 GHz notch | 16 GS/s | 27 Gb/s | 3.9 × 10⁻³ |
| **Multidrop bus — MDB_2G** (추가 측정) | 1.8·5.5 GHz notch | 12 GS/s | 19.1 Gb/s | 1.8 × 10⁻³ |
| **Multidrop bus — MDB_4G** (추가 측정) | 3.5 GHz notch | 12 GS/s | 19.5 Gb/s | 3.1 × 10⁻⁴ |

Notch 채널과 MDB_2G는 같은 보드입니다. 이 보드를 16 GS/s로 측정한 결과가 Notch 채널 행이고, 추가 측정에서는 RX 입력에 3 dB attenuator를 넣고 12 GS/s로 다시 측정했습니다.

![Point-to-point constellation and notch channel](figures/p2p-and-notch-channel.png)

그림 위쪽의 두 constellation은 point-to-point 기준 링크(20 GS/s)의 64-QAM·32-QAM 캡처로, 뒤의 'Multidrop bus 추가 측정' 절에 실린 SNR·constellation 그림의 (d)·(g)와 같습니다. 두 constellation에 적힌 BER은 측정한 EVM으로 추정한 값입니다. 그림 아래쪽은 notch 채널 보드(MDB_2G) 사진과 채널 응답으로, 대역 내 1.8 GHz와 5.5 GHz에 notch가 있고 Nyquist 표시(8 GHz)는 16 GS/s 측정 기준입니다.

![Notch SNR loading constellation](figures/notch-results.png)

Notch 채널(16 GS/s)의 부채널 SNR, 비트·전력 로딩과 constellation을 함께 제시합니다.

### Multidrop bus 추가 측정

![Module link topologies](figures/p2p-vs-multidrop.png)

Point-to-point 구조(a)에서는 base controller가 모듈마다 전용 PHY를 두고, multidrop 구조(b)에서는 여러 모듈이 base controller의 PHY 하나를 공통 버스로 공유합니다. 각 분기점과 그 분기점에 연결된 부하가 임피던스 불연속을 만들고, 직접 신호와 반사 신호가 상쇄되는 주파수에서 채널 응답에 깊은 notch가 생깁니다. 추가 측정에서는 notch 위치가 다른 multidrop 보드 두 개(MDB_2G·MDB_4G, 둘 다 선로마다 open stub 1개)를 각각 시험 채널로 연결해 링크를 측정했습니다.

![MDB channel responses](figures/mdb-channels.png)

MDB_2G와 MDB_4G의 채널 응답입니다. 두 보드 모두 12 GS/s에서 RX 입력에 3 dB attenuator를 넣고 측정했으며, MDB_2G의 1.8·5.5 GHz notch와 MDB_4G의 3.5 GHz notch는 모두 Nyquist 주파수(6 GHz)보다 낮습니다. Notch 손실은 MDB_2G가 1.8 GHz에서 31.5 dB, 5.5 GHz에서 26.0 dB이고, MDB_4G가 3.5 GHz에서 28.5 dB입니다. MDB_2G에서는 더 깊은 1.8 GHz notch 근처의 18–20번, MDB_4G에서는 3.5 GHz notch 근처의 35–38번 부채널에 비트를 할당하지 않았습니다. 16·32·48번 부채널(1.5·3.0·4.5 GHz)은 두 보드 모두 8-way time-interleaved ADC의 interleaving spur(Fs/8의 배수)를 피하려고 비워 두었습니다.

![Subchannel SNR and constellations](figures/snr-constellations.png)

파일럿으로 구한 부채널 SNR(a–c)과 수신 constellation(d–i)입니다. 그림에 적힌 BER은 multidrop 두 보드에서는 해당 캡처 한 장의 값이고, point-to-point 기준 링크의 (d)·(g)에서는 측정한 EVM으로 추정한 값입니다. 아래 표의 aggregate BER은 비트를 실은 모든 부채널의 bitstream에서 집계한 결과입니다.

| | MDB_2G | MDB_4G |
|---|---:|---:|
| Sampling rate | 12 GS/s | 12 GS/s |
| CP 길이 | 8 samples | 8 samples |
| 평균 부채널 SNR | 15.2 dB | 16.9 dB |
| Data rate | 19.1 Gb/s | 19.5 Gb/s |
| Aggregate BER | 1.8 × 10⁻³ | 3.1 × 10⁻⁴ |
| Bit/sample | 1.6 | 1.6 |

같은 측정 조건에서 MDB_4G는 MDB_2G보다 평균 부채널 SNR과 data rate가 높고 aggregate BER이 낮습니다. Bit/sample은 data rate를 sampling rate로 나눈 값(CP 샘플 포함)으로, multidrop 두 보드는 1.6이고 대역 내 notch가 없는 point-to-point 기준 링크(20 GS/s, 51 Gb/s)는 2.55입니다.

### 전력과 면적

![Power](figures/power.png)

Point-to-point 기준 링크에서 51 Gb/s로 동작할 때 TRX 전력은 551 mW(10.8 pJ/b)입니다. RX DSP(181 mW)와 TX DSP(173 mW)가 전체의 64%를 차지하고, DAC는 99 mW, ADC는 77 mW, TX 클럭 분배는 22 mW를 소비합니다. Active area는 0.411 mm²이고 그중 71.8%가 TX/RX DSP입니다. FFT는 RX DSP 로직 면적의 39%, IFFT는 TX DSP 로직 면적의 53%입니다.


[RFSoC 단계별 검증](../RFSoC/README.md) · [← 석사 연구](../README.md)

