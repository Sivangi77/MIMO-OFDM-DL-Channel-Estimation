# Deep Learning-Based Channel Estimation for Massive MIMO-OFDM Systems

A lightweight Residual Convolutional Neural Network (ResNet) denoiser for pilot-aided channel estimation in Massive MIMO-OFDM wireless links, benchmarked against classical Least Squares (LS) interpolation and MMSE estimation across SNRs from -10 dB to 20 dB.

## System & Simulation Setup
- **Array & Subcarriers:** 32 antennas ($N_{\text{ant}} = 32$) and 32 OFDM subcarriers ($N_{\text{sub}} = 32$)
- **Channel Model:** 6-tap multipath fading channel transformed to the frequency domain via FFT, with complex AWGN across SNRs from -10 dB to 20 dB
- **Pilot Scheme:** Pilots spaced every 4 subcarriers (`pilot_spacing = 4`), linearly interpolated for the LS baseline
- **Input/Output Representation:** Complex channel matrices split into 2 real channels (Real and Imaginary) of shape `(2, 32, 32)` using residual learning ($\hat{\mathbf{H}} = \hat{\mathbf{H}}_{\text{LS}} + f_{\theta}(\hat{\mathbf{H}}_{\text{LS}})$)

## Results
- **NMSE Gain over LS at 0 dB SNR:** **3.39 dB** improvement
- **NMSE Gain over MMSE at 0 dB SNR:** **2.01 dB** improvement
- **Average ResNet Inference Time:** **7.2749 ms** per channel matrix

![Massive MIMO-OFDM Channel Estimation Performance](nmse_vs_snr.png)
