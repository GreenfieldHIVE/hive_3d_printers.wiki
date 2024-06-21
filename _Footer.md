# Vyper setup notes

[Frame adjustment video](https://www.youtube.com/watch?v=TFY2XI55z2E)

## tools to adjust gantry and rollers
- 7mm socket. (for v-roller nuts)
- 3mm hex key (for v-roller nuts)
- 4mm hex key (for bracket which holds the screen on)

May 20, 2024
Ryan updated firmware from 2.3.3 to 2.3.5 via an SD card, then got octoprint to connect. Then we tried to home the machine and it went a little crazy maxing out the y axis and refusing to be interrupted so we had to hard boot / pull the plug. On restarting the machine would 

## PID autotune 6/20/24   
EXTRUDER   
Recv: PID Autotune finished! Put the last Kp, Ki and Kd constants from below into Configuration.h  
Recv: #define DEFAULT_Kp 34.43  
Recv: #define DEFAULT_Ki 3.53   
Recv: #define DEFAULT_Kd 84.00  

BED
Recv: PID Autotune finished! Put the last Kp, Ki and Kd constants from below into Configuration.h    
Recv: #define DEFAULT_bedKp 148.44   
Recv: #define DEFAULT_bedKi 27.90    
Recv: #define DEFAULT_bedKd 526.48   
Recv: ok   

<img width="986" alt="image" src="https://github.com/GreenfieldHIVE/hive_3d_printers/assets/321077/7bff475c-5389-4443-8fe3-37e29a6d0e46"> 
