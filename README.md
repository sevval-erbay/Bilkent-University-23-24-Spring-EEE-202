# EEE 202 · Circuit Theory

**Şevval Erbay · Bilkent University · Spring 2024**

I designed and tested five sets of circuits using LTspice, breadboard prototypes and oscilloscope measurements. The reports compare calculated and simulated responses with hardware measurements, from the cutoff frequency of an RL filter to the width of a nanosecond voltage spike.

## Laboratory work

| Lab | What I built and tested | Documents | LTspice schematics |
| --- | --- | --- | --- |
| 1 · Time and frequency response | Studied how source resistance shifts the cutoff of an RL high-pass filter and measured gain and saturation in an LM324 amplifier. | [Brief](Lab%201/lab1_s24.pdf) · [Report](Lab%201/LAB%201.pdf) | [RL sweep](Lab%201/sw%20lab1%20part3.asc) · [Amplifier](Lab%201/lm324%20sw%20lab1.asc) |
| 2 · Voltage spike generator | Wound a toroidal transformer to turn the edges of a 2 MHz square wave into narrow voltage spikes. | [Brief](Lab%202/lab2%20%281%29.pdf) · [Report](Lab%202/lab2.pdf) | [Pulse response](Lab%202/Lab%202.asc) |
| 3 · Waveform generator | Combined RC delays, LM324 comparators, integrators and a subtractor to turn a square pulse into a trapezoidal waveform. | [Brief](Lab%203/lab3_spring2021.pdf) · [Report](Lab%203/lab3.pdf) | [Waveform generator](Lab%203/lab3.asc) |
| 4 · Maximum power transfer | Designed two LC matching networks for a 50 Ω source and a 180 Ω load at 8 MHz. | [Brief](Lab%204/lab4%20%281%29.pdf) · [Report](Lab%204/lab4.pdf) | [T-section](Lab%204/Draft7.asc) · [L-section](Lab%204/Draft8.asc) |
| 5 · Band-pass filter | Used Butterworth coefficients to design a 3 MHz LC filter for a 50 Ω load and plotted the measured frequency response in MATLAB. | [Brief](Lab%205/lab5_s24%20%281%29.pdf) · [Report](Lab%205/lab%205.pdf) | [AC sweep](Lab%205/lab5.asc) |

## Simulation and bench results

| Quantity | Design target | LTspice | Hardware |
| --- | ---: | ---: | ---: |
| Lab 2 · Spike peak voltage | 20–25 V | 24.08 V | 20.8 V |
| Lab 2 · Full width at half maximum | < 100 ns | 14.55 ns | 33 ns |
| Lab 3 · Trapezoid peak voltage | 8 V | 7.956 V | 7.60 V |
| Lab 5 · Center frequency | 3 MHz | 3 MHz | 2.78 MHz |
| Lab 5 · Bandwidth | 150 kHz | 148.2 kHz | 140 kHz |

The [voltage spikes](Lab%202/lab2.pdf) measured more than twice as wide as the simulated pulses. They still met both the peak voltage and pulse width requirements.

The [band-pass filter](Lab%205/lab%205.pdf) shifted 220 kHz below its design center frequency. The measured passband extended from 2.71 to 2.85 MHz, with 2.91 dB of gain variation against a 3 dB limit.

## Exploring the simulations

Download the repository and open a linked `.asc` file in LTspice. Keep `LM324.ti.lib` alongside the op-amp schematics in Labs 1 and 3. Each folder includes its own copy of the model.

- **Trace the waveform generator.** Run the 100 ms transient analysis in [Lab 3](Lab%203/lab3.asc). Plot `V(Vin)` and `V(Vout)`, then add `V(Out_2ms)` and `V(Out_9ms)` to see how the two delayed signals set the timing.
- **Find the filter bandwidth.** Run the 1–10 MHz AC sweep in [Lab 5](Lab%205/lab5.asc). Plot `V(Vout)` in dB and locate the two frequencies 3 dB below the peak. Their difference gives the bandwidth.

## License

[CC0 1.0 Universal](LICENSE)
