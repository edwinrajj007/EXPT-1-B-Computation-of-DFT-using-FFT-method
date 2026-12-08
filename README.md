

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
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/7e35628b-a934-4f94-8397-2a5483424879" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/6e5c2c13-d31d-44c2-b08f-87800d3b1bf1" />

<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/7e53742f-5d05-450f-8715-1f6573d0ecd7" />





  
### SAMPLE OUTPUT:

<img width="1449" height="1080" alt="image" src="https://github.com/user-attachments/assets/da922077-977d-4306-bb15-721a18dc5e8a" />




## RESULT:
Thus,  DFT using FFT-ALGORITHM for two given sequences were performed and its result was verified.

