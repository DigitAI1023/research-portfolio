# RFSoC 단계별 하드웨어 검증

Single tone으로 변환기와 신호 경로를 확인한 뒤, Multi tone·SNR 측정으로 채널을 파악하고, 동기화·FFT/FDE 내부 관측을 거쳐 constellation scanner와 BER로 수신 품질을 확인합니다.

**사용 도구** — Xilinx Vivado (Block Design · 합성 · 구현 · ILA) · MATLAB (파형 생성 · SPI 제어 · 결과 분석) · Tcl · RFSoC ZCU111 / ZCU208

## 검증 경로

```mermaid
flowchart LR
 PC[PC MATLAB / SPI 제어] --> RF[RFSoC 설정 및 관측]
 B[BRAM 시험 신호 또는 TX DSP] --> DAC[RF DAC]
 DAC --> CH[Point-to-point 직결 / 채널 보드]
 CH --> ADC[RF ADC / Calibration]
 ADC --> RX[동기화 → CP 제거 → FFT → FDE]
 RX --> SC[Constellation scanner]
 RX --> BER[BER counter]
 RF -. 설정 및 캡처 .-> RX
```

아래 그림은 여러 검증 기록에서 선택했으며 RX-only, TRX와 On-chip BPL 사례를 구분합니다.

## 측정 환경

ZCU111 평가 보드에 아날로그 front-end card를 올려 4 lane을 구성했습니다. 기본 제공되는 XM500은 single-ended로 4 lane을 뚫을 수 없어 **VFE-100으로 교체**했습니다.

<table>
<tr>
<td width="46%"><img src="figures/setup-zcu111-vfe.jpg" alt="ZCU111 with VFE-100 front-end card"></td>
<td width="54%"><img src="figures/setup-zcu111-p2p.jpg" alt="SMA point-to-point wiring on VFE-100"></td>
</tr>
<tr>
<td>XM500을 제거하고 VFE-100을 ZCU111에 연결한 상태.</td>
<td>front-end card의 IN1~IN4를 OUT1~OUT4에 SMA로 연결한 point-to-point 직결 배선.</td>
</tr>
</table>

DAC 4채널은 tile 228 하나에 들어가 채널 간 정렬이 이미 보장되므로 MTS가 필요 없습니다. ADC는 tile 224/225를 쓰고 LMX2594 U102 하나에서 클럭을 받으므로, 같은 PLL을 공유하는 두 tile을 MTS로 묶었습니다.

채널을 거치는 측정에서는 point-to-point 직결 대신 별도 channel board를 SMA로 연결합니다.

## 1 Single tone과 ADC calibration

![Single tone time](figures/keti-s3-1.png)

![Single tone spectrum](figures/keti-s3-0.png)

시간 파형과 스펙트럼으로 DAC→채널→ADC 경로를 점검합니다.

<details><summary>Point-to-point 직결과 channel board 조건 비교</summary>

![Point-to-point direct calibration](figures/rx-s17-0.png)

![Channel board calibration](figures/rx-s19-0.png)

각각 DAC 16-bit 설정의 point-to-point 직결과 channel board 조건입니다.

</details>

## 2 Multi tone과 채널 응답

![Multi tone](figures/keti-s4-6.png)

![Impulse response](figures/keti-s4-1.png)

![Frequency response](figures/keti-s4-5.png)

다중 톤 수신 파형, pulse response와 주파수별 감쇠를 확인합니다.

## 3 SNR profile과 Bit/Power loading

![SNR](figures/keti-s5-1.png)

![Bit and power loading](figures/keti-s5-0.png)

![Pilot constellation](figures/keti-s5-4.png)

파일럿으로 부채널별 신호 품질을 추정하고 비트·전력을 할당합니다. 파일럿 성상과 로딩 결과를 함께 보며 설정 근거를 확인합니다.

## 4 동기화와 내부 데이터패스 관측

![Sign correlator output read by the internal scope: peak 64, at most 46 elsewhere](figures/sync-correlator-output.png)

RFSoC 내부 scope로 읽은 sign correlator 출력입니다. 가로축은 sample index, 세로축은 동기화 시퀀스 64 sample 중 부호가 일치한 개수입니다. 시퀀스가 정확히 맞는 위치에서 최댓값 64가 나오고 나머지 위치에서는 46 이하이므로, 이 peak로 심볼 시작 위치를 찾습니다.

| FFT 이후 MATLAB | FFT 이후 RFSoC |
|---|---|
| ![](figures/keti-s20-0.png) | ![](figures/keti-s20-1.png) |

| FDE 이후 MATLAB | FDE 이후 RFSoC |
|---|---|
| ![](figures/keti-s21-1.png) | ![](figures/keti-s21-0.png) |

FFT·FDE 내부 관측점에서 기준 모델과 하드웨어 출력을 비교합니다. 디버깅 기록이라 그림만으로 bit-exact 일치를 주장하지 않습니다. FDE 이전과 이후의 성상 변화를 함께 보여줍니다.

## 5 낮은 BER의 constellation scanner 결과

성상점이 명확히 분리되고 원본 BER 표기를 확인할 수 있는 32-QAM과 64-QAM 결과를 선정했습니다. 두 그림은 서로 다른 검증 기록이므로 QAM 차수만 변경한 동일 조건 비교를 의미하지 않습니다.

### 32-QAM

![32-QAM scanner: EVM -26.01 dB, reported BER 4.67e-9](figures/scanner-32qam-low-ber.png)

32개 성상점이 뚜렷하게 분리됩니다. Scanner 표기는 **EVM −26.01 dB, BER 4.67 × 10⁻⁹**입니다.

### 64-QAM

![64-QAM scanner: EVM -28.77 dB, reported BER 1.03e-5](figures/keti-s24-1.png)

8×8 성상점이 분리된 64-QAM 결과입니다. Scanner 표기는 **EVM −28.77 dB, BER 1.03 × 10⁻⁵**입니다.

![64-QAM scanner histogram](figures/keti-s24-0.png)

같은 측정의 scanner histogram으로 판정 구간의 분포를 함께 확인합니다.

### 대응 BER counter 기록

![BER counter profile](figures/keti-s23-1.png)

BER counter 기록을 위 scanner 결과와 함께 제시합니다. Scanner에 표시된 BER는 counter의 직접 오류 집계값과 같은 측정 방식으로 간주하지 않습니다.

---

[KETI 프로젝트](../KETI/README.md) · [← 석사 연구](../README.md)

