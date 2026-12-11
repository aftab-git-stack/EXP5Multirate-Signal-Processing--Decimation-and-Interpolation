# EXPERIMENT: MULTIRATE SIGNAL PROCESSING – DECIMATION AND INTERPOLATION

## AIM:

To perform decimation and interpolation operations on a discrete-time signal and study the spectrum using SCILAB.

## APPARATUS REQUIRED:

PC installed with SCILAB 6.1.1.

## PROGRAM FOR DECIMATION

```scilab
clc;
clear;
close;

// DECIMATION

Fs = 1000;
N = 100;
M = 2;

n = 0:N-1;
t = n/Fs;

// Input signal
x = sin(2*%pi*50*t) + 0.5*sin(2*%pi*100*t);

// Anti-aliasing low-pass filter
h = [0.25 0.5 0.25];
xf = conv(x,h);
xf = xf(2:N+1);

// Decimation
y = xf(1:M:$);
Fs_new = Fs/M;

n1 = 0:length(y)-1;
t1 = n1/Fs_new;

// Frequency spectrum
X = abs(fft(x));
Y = abs(fft(y));

f1 = (0:N-1)*Fs/N;
f2 = (0:length(y)-1)*Fs_new/length(y);

// Time-domain plots
subplot(2,2,1);
plot(t,x);
title("Original Signal");
xlabel("Time (seconds)");
ylabel("Amplitude");
xgrid();

subplot(2,2,2);
plot(t1,y);
title("Decimated Signal");
xlabel("Time (seconds)");
ylabel("Amplitude");
xgrid();

// Frequency spectrum plots
subplot(2,2,3);
plot(f1(1:N/2),X(1:N/2));
title("Original Signal Spectrum");
xlabel("Frequency (Hz)");
ylabel("Magnitude");
xgrid();

subplot(2,2,4);
plot(f2(1:length(y)/2),Y(1:length(y)/2));
title("Decimated Signal Spectrum");
xlabel("Frequency (Hz)");
ylabel("Magnitude");
xgrid();

disp("Original Sampling Frequency:");
disp(Fs);

disp("Decimated Sampling Frequency:");
disp(Fs_new);

disp("Decimated Signal:");
disp(y);
```

## PROGRAM FOR INTERPOLATION

```scilab
clc;
clear;
close;

// INTERPOLATION

Fs = 1000;
N = 50;
L = 2;

n = 0:N-1;
t = n/Fs;

// Input signal
x = sin(2*%pi*50*t) + 0.5*sin(2*%pi*100*t);

// Upsampling by inserting zeros
y = zeros(1,L*N);
y(1:L:$) = x;

// Interpolation low-pass filter
h = [0.25 0.5 0.25]*L;
z = conv(y,h);

// Remove filter delay
z = z(2:length(z)-1);

Fs_new = Fs*L;

n1 = 0:length(z)-1;
t1 = n1/Fs_new;

// Frequency spectrum
X = abs(fft(x));
Z = abs(fft(z));

f1 = (0:N-1)*Fs/N;
f2 = (0:length(z)-1)*Fs_new/length(z);

// Time-domain plots
subplot(2,2,1);
plot(t,x);
title("Original Signal");
xlabel("Time (seconds)");
ylabel("Amplitude");
xgrid();

subplot(2,2,2);
plot(t1,z);
title("Interpolated Signal");
xlabel("Time (seconds)");
ylabel("Amplitude");
xgrid();

// Frequency spectrum plots
subplot(2,2,3);
plot(f1(1:N/2),X(1:N/2));
title("Original Signal Spectrum");
xlabel("Frequency (Hz)");
ylabel("Magnitude");
xgrid();

subplot(2,2,4);
plot(f2(1:length(z)/2),Z(1:length(z)/2));
title("Interpolated Signal Spectrum");
xlabel("Frequency (Hz)");
ylabel("Magnitude");
xgrid();

disp("Original Sampling Frequency:");
disp(Fs);

disp("Interpolated Sampling Frequency:");
disp(Fs_new);

disp("Interpolated Signal:");
disp(z);
```

## OUTPUT AND SPECTRUM FOR DECIMATION

**Expected observations:**

- Original sampling frequency = 1000 Hz.
- Decimation factor = 2.
- New sampling frequency = 500 Hz.
- Number of samples decreases from 100 to 50.
- The time-domain signal contains fewer samples.
- The frequency spectrum shows the frequency components of the decimated signal.

**Attach the following Scilab screenshots:**
1. Original signal.
2. Decimated signal.
3. Original signal spectrum.
4. Decimated signal spectrum.

## OUTPUT AND SPECTRUM FOR INTERPOLATION

**Expected observations:**

- Original sampling frequency = 1000 Hz.
- Interpolation factor = 2.
- New sampling frequency = 2000 Hz.
- Number of samples increases from 50 to 100.
- The time-domain signal contains more samples.
- The interpolation filter reduces unwanted spectral images.

<img width="1535" height="806" alt="image" src="https://github.com/user-attachments/assets/11e1bf25-493e-488f-bd59-cee58340ac6a" />
<img width="1535" height="813" alt="image" src="https://github.com/user-attachments/assets/b8b44858-4cb0-4b5e-b66c-c58ec0d10ac5" />
<img width="1535" height="808" alt="image" src="https://github.com/user-attachments/assets/9f345b81-9f80-41ab-8960-822ea002d642" />



## RESULT:

Thus, decimation and interpolation operations were performed successfully on discrete-time signals using SCILAB. The corresponding time-domain waveforms and frequency spectra were plotted and studied.
