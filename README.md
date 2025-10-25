# led_blink

# AIM

To write an assembly language program in 8051 to generate a 250 ms delay using Timer 1 in Mode 1 and blink an LED connected to Port 0.5 continuously


# APPARATUS REQUIRED
  
  Personal Computer

  Keil µVision software

  
# ALGORITHM

1. Start program at address 0000H.

2. Clear Port 0 → MOV P0, #00H.

3. Repeat forever:

4. Toggle LED at P0.5 → CPL P0.5.

5. Call 250 ms delay subroutine.

6. Delay subroutine (DELAY_250MS):

7. Load R2 = 05H (repeat 5 times for 50 ms × 5 = 250 ms).

8. Set Timer 1 in Mode 1 → TMOD = 10H.

9. Load Timer1 → TH1 = 3CH, TL1 = B0H.

10. Start Timer → SETB TR1.

11. Wait for overflow → JNB TF1, LOOP.

12. Stop timer, clear flag → CLR TR1, CLR TF1.

13. Decrement R2 and repeat until zero.

14. Return to main loop.

15. End program.

# PROGRAM
```
ORG 0000H
MAIN:
MOV PO,#00H

AGAIN:
CPL P0.5
ACALL DELAY_250MS
SJMP AGAIN

DELAY_250MS:
MOV R2,#05H

DELAY_50MS:
MOV TMOD,#10H
MOV TH1,#03CH
MOV TL1,#0B0H
SETB TR1

LOOP:
JNB TF1,LOOP
CLR TF1
CLR TR1

DJNZ R2,DELAY_50MS
RET
END
```

# OUTPUT

![WhatsApp Image 2025-10-25 at 08 51 30_15efa462](https://github.com/user-attachments/assets/799d6337-c8cc-4048-9144-d6880a8dc3c3)

# RESULT

 Thus, an assembly language program in 8051 to generate a 250 ms delay using Timer 1 in Mode 1 and blink an LED connected to Port 0.5 continuously is executed successfully.
