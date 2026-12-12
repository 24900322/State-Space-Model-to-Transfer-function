# State-Space-Model-to-Transfer-function
## Aim:
To convert the given state space model into a transfer function using MATLAB.

<img width="254" height="100" alt="image" src="https://github.com/user-attachments/assets/5e351c46-cf2c-4f45-afd5-7e0b6c7be3ed" />

## Theory:
<img width="1280" height="823" alt="image" src="https://github.com/user-attachments/assets/bf16eeee-3992-4a4a-af4d-5b9bee38d67b" />
<img width="1600" height="1493" alt="image" src="https://github.com/user-attachments/assets/ec920dcc-3fc3-4ac4-afc0-125cc2bf2e94" />

## Procedure:
Open MATLAB software.<br>
Open a new script file.<br>
Type the MATLAB program.<br>
Save and execute the program.<br>
Observe the obtained transfer function.<br>

## Program:
```
A= [01;-2-3]

B = [0, 1]

C = [[1, 0]]

D = 0

[num den]=ss2tf (A,B,C,D)

Sys=tf(num, den)
```
## Output:
<img width="443" height="675" alt="image" src="https://github.com/user-attachments/assets/cf238595-d152-4baf-92c2-1b9886920842" />

<img width="430" height="360" alt="image" src="https://github.com/user-attachments/assets/af0f9f02-7956-4ab7-8d4b-ed5cdefe9b6f" />

## Result:
Thus, the given state space model is converted into a transfer function using MATLAB.
