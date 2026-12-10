

## AIM
To perform and verify DFT using FFT-ALGORITHM by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM 
### DFT FFT-ALGORITHM

clc;
clear;
close;

xn = [1 2 3 4 4 3 2 1];

N = length(xn);
n = 0:N-1;

subplot(3,1,1);
plot2d3(n,xn);
xlabel('Time n');
ylabel('Amplitude');
title('Input Sequence');

// DFT using FFT Algorithm
Xk = fft(xn);

k = 0:N-1;

// Magnitude Spectrum
magnitude = abs(Xk);

subplot(3,1,2);
plot2d3(k,magnitude);
xlabel('Frequency k');
ylabel('Magnitude');
title('Magnitude Spectrum');

// Phase Spectrum
phase = atan(imag(Xk),real(Xk));

subplot(3,1,3);
plot2d3(k,phase);
xlabel('Frequency k');
ylabel('Phase (Radians)');
title('Phase Spectrum');


### CALCULATIONS:

<img width="798" height="1324" alt="image" src="https://github.com/user-attachments/assets/4fd80c75-114a-4b24-8a90-8ad72bfa438a" />
<img width="813" height="1428" alt="image" src="https://github.com/user-attachments/assets/22999765-6ffc-4bf5-ab3f-9d2b4d29d249" />

<img width="826" height="1464" alt="image" src="https://github.com/user-attachments/assets/621da737-c548-4aaa-89e7-a15ffdc589ed" />




  
### SAMPLE OUTPUT:


<img width="1600" height="1206" alt="image" src="https://github.com/user-attachments/assets/55871077-b00b-465f-abfe-39e72d8925a7" />



## RESULT:
Thus,  DFT using FFT-ALGORITHM for two given sequences were performed and its result was verified.

