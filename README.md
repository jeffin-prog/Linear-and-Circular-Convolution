# EXP 1 : Linear and Circular Convolution

## AIM: 

 To perform Linear and Circular Convolution for two given sequence using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (Linear Convolution): 
    clc;
    clear;
    close;
    
    
    x = [1 2 3 4];
    h = [1 1 1];
    
    
    y = conv(x, h);
    
    
    disp("Input sequence x:");
    disp(x);
    
    disp("Input sequence h:");
    disp(h);
    
    disp("Linear Convolution Result:");
    disp(y);
    
    
    n = 0:length(y)-1;
    plot2d3(n, y);
    
    xlabel("n");
    ylabel("Amplitude");
    title("Linear Convolution");


## PROGRAM (Circular Convolution): 
     clc;
     clear;
     close;
     
     
     x = [1 2 3 4];
     h = [1 1 1 0];
     
     
     X = fft(x, -1);
     H = fft(h, -1);
     
     
     Y = X .* H;
     
     
     y = real(fft(Y, 1));
     
     
     disp("Input sequence x:");
     disp(x);
     
     disp("Input sequence h:");
     disp(h);
     
     disp("Circular Convolution Result:");
     disp(y);
     
     
     n = 0:length(y)-1;
     plot2d3(n, y);
     
     xlabel("n");
     ylabel("Amplitude");
     title("Circular Convolution");


## OUTPUT (Linear Convolution): 
<img width="1919" height="1138" alt="image" src="https://github.com/user-attachments/assets/12ee328c-14a6-4e31-9ab5-0d064404a228" />

## OUTPUT (Circular Convolution): 
<img width="1919" height="1134" alt="image" src="https://github.com/user-attachments/assets/cc87ebc9-90d0-49f3-8603-04092f9f146e" />

## RESULT: 
Thus, the linear convolution and circular convolution of the two given sequences were performed and its result was verified.
