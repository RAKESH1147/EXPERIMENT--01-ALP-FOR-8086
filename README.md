# EXPERIMENT--01-ALP-FOR-8086
Name : RAKESH K S
Roll no : 212224040264
Date of experiment : 01/11/2026





## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 

6.	Click OK to see/view the output of your program on the Emulator screen. 


7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 


![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)











9.	Click on emulate to start emulation 








![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)








10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 






![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)







## Programs for arithmetic  operations

## Addition  of 16 bit ALP 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
ADD AX, BX
MOV [1004H], AX
HLT
```



## Output  
<img width="1916" height="1046" alt="image" src="https://github.com/user-attachments/assets/4ad265ed-a8d4-47a9-a0db-f7703884c2e3" />



 
## Subtraction   of 16 bit numbers  ALP 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
SUB AX, BX
MOV [1004H], AX
HLT
```
 
## Output  

<img width="1917" height="1042" alt="image" src="https://github.com/user-attachments/assets/e40fd163-0c66-451d-907e-aebe20901f7a" />

## Multiplication alp 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
MUL BX
MOV [1004H], AX
HLT
```
 ## Output  

<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/6b16a8e3-a97a-492e-b831-56a018cb1ad5" />


## Division alp 

```asm
ORG 100H
MOV AX, [1000H]
MOV BX, [1002H]
XOR DX, DX
DIV BX
MOV [1004H], AX
HLT
```

## Output  

<img width="1917" height="1088" alt="image" src="https://github.com/user-attachments/assets/4e475fd4-677d-4608-b22c-89747664429a" />


## AND Operation of 16 bit numbers ALP

```asm
ORG 100H

MOV AX, 000CH
MOV BX, 000AH
AND AX, BX
MOV [1200H], AX
HLT
```
## Output

<img width="1611" height="670" alt="image" src="https://github.com/user-attachments/assets/f18be592-5d0c-449a-b47d-9153b858e025" />

## OR Operation of 16 bit numbers ALP

```asm
ORG 100H

MOV AX, 000CH
MOV BX, 000AH
OR AX, BX
MOV [1200H], AX
HLT
```
## Output

<img width="1671" height="685" alt="image" src="https://github.com/user-attachments/assets/85019352-170c-42fc-8e5a-4ef338f8e701" />

## NOT Operation of 16 bit numbers ALP

```asm
ORG 100H

MOV AX, 000FH
NOT AX
MOV [1200H], AX
HLT
```
## Output

<img width="1581" height="671" alt="image" src="https://github.com/user-attachments/assets/c9f0ea33-f97f-4473-9798-8b7dec507a7c" />

## XOR Operation of 16 bit numbers ALP

```asm
ORG 100H

MOV AX, 000CH
MOV BX, 000AH
XOR AX, BX
MOV [1200H], AX
HLT
```

## Output

<img width="1596" height="698" alt="image" src="https://github.com/user-attachments/assets/e617809c-19c6-4899-aca2-49d552ebbffd" />


## Result :
 
The execution of ALP on fundamental arithmetic and logical operations is completed successfully.







