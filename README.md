---
# <center> ID25B1008 - Aniruth Aadityaa Balaji - MARS - Task 1 - Submission </center>
## <center> This repository contains Aniruth Aadityaa Balaji's MARS Task 1 Submission files </center>
---

### <center> Project 1 - RGB lights blinking using millis() </center>
### Code Logic
* 1  Non-Blocking Timing: Replaces delay() with millis(), allowing the CPU to run multiple tasks at once.
* 2 Independent Arrays: Manages Pins, Intervals, and Timestamps in parallel arrays for organized, scalable control.
* 3 Stopwatch Comparison: Subtracts the "last recorded time" from the "current time" to check if an interval has passed.
* 4 State Flipping: Uses the ! (NOT) operator to toggle LED states instantly between HIGH and LOW.
* 5 Single-Loop Refresh: Captures now once per cycle to ensure all LEDs are evaluated against the same clock pulse.
<center> Link - https://www.tinkercad.com/things/bFgeDl5s0sd-rgb-lights-blinking-using-millis </center>

---
### Project 2 -RGBs Controlling using potientiometer
### Code Logic
* 1 Analog Input Mapping: Uses the map() function to convert 10-bit sensor data (0–1023) into 8-bit PWM signals (0–255) compatible with the LED.
* 2 PWM Output: Employs analogWrite() on designated pins to simulate varying voltage levels, controlling the brightness of individual Red, Green, and Blue channels.
* 3 Color Mixing: Independently reads three potentiometers to create any custom color by blending different intensities of the RGB spectrum.
* 4 Serial Debugging: Streams real-time mapped values to the Serial Monitor, allowing for precise calibration and troubleshooting of the sensor range.
* 5 System Stability: Includes a $100ms$ delay to prevent "jitter" in the analog readings and ensure a smooth visual transition between colors.

Link - https://www.tinkercad.com/things/hr8qMFbS6lS-rgbs-controlling-using-potientiometer

---

### Project 3-Reaction Time Tester
### Code Logic
* 1 State Machine Management: Uses a boolean flag (ledIsOn) to toggle between the "Waiting" phase and the "Active" timing phase.
* 2 Unpredictable Triggering: Implements the random() function to create a variable delay (2–5 seconds), ensuring the user cannot predict when the LED will light up.
* 3 Precision Timestamping: Records the exact CPU time using millis() at the moment the LED turns ON (startTime) and the moment the button is pressed (endTime).
* 4 Delta Calculation: Subtracts the start time from the end time to determine the reaction speed in milliseconds (ms).
* 5 Input Pullup Logic: Configures the button pin with INPUT_PULLUP to simplify the circuit, allowing the button to trigger when it connects the pin to Ground (LOW).
* 6 Cycle Reset: Automatically resets the LED and boolean flag after each attempt, creating an infinite loop of reaction tests.
Link - https://www.tinkercad.com/things/flIgxxMt8HS-reaction-time-tester

---

### Own Project 1-Hexadecimal Mapping using Potientometer Rotation

### What it does: Converts a potentiometer's rotation into a Hexadecimal value (00–FF) and displays the first digit in 4-bit Binary via LEDs.

### Why I chose it: To demonstrate the link between Analog inputs and Digital numbering systems used in low-level computing.

### Components & Roles:
* 1 Potentiometer: Provides the variable analog input ($0$–$5V$).
* 2 Arduino Uno: Maps the voltage to Hex logic and controls the output.
* 3 4 LEDs ($1, 2, 4, 8$): Act as a physical Binary visualizer for the Hex digit.
* 4 Serial Monitor: Displays real-time data for precise debugging.

### Challenges & Solutions:
###  1 The "Jumping" Numbers:
  
     The Problem:
  
         The knob was so sensitive that the Hex numbers on the screen would flicker
         rapidly between two values (like jumping from 0A to 0B and back).
         
     The Solution:
  
          I added a small "waiting time" (200ms) in the code.
          This tells the Arduino to slow down and take a steady breath before reading the knob again, making the numbers stay still
          
###   2 Messy Screen Layout:

     The Problem:
  
           When the value was small (like 9), the screen just showed 9.
           But for Hex, it should look professional like 09 so it stays lined up.
           
     The Solution:

           I wrote a simple "if" rule: If the number is less than $16$, force the computer to print a 0 first.
           Now it always shows two digits (like 0F or 05).
           
 ###   3 The "Light Bulb" Logic:
      The Problem: 
      
            Turning on 4 different LEDs to show a binary number usually requires a huge, 
            messy list of "if-this-then-that" rules for every single combination.
  
      The Solution: 
      
            I used "Bit-Shifting." Instead of checking every combination, 
            I told the Arduino to just "slide" the number over and check the last digit. 
            This shrank 20 lines of messy code into just 2 clean lines.
            
### Code Logic:
* 1 Linear Mapping: Normalizes the 10-bit potentiometer range into a standard 8-bit byte (0–255).
* 2 Bit Extraction: Uses the >> operator to "slide" bits into position, checking each against a bitmask to trigger the correct LED.
* 3 Hex Synthesis: Employs the HEX base-formatter to convert raw integers into human-readable hexadecimal notation.

### Logic Flowchart Diagram:
  <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/f1dc412d-858c-49e0-b162-a5e175e70964" />


Link - https://www.tinkercad.com/things/bl3o11nc845-hexadecimal-mapping-using-potienometer-rotation

---

### Own Project 2-Kinetic Hourglass Slideswitch

### What it does :Simulates a physical hourglass where "digital sand" (LEDs) falls based on a user-defined speed entered via the Serial Monitor.

### Why I chose it: I chose this to explore User-Hardware Interaction, combining software inputs (typing a number) with physical triggers (sliding a switch) to control a timed sequence.

### Components & Roles:
* 1 4 LED Array: Represents the "sand" grains that disappear as they fall.
* 2 Slide Switch: Acts as the physical "gate" or "valve" that releases the sand.
* 3 Serial Monitor: Serves as the user interface for entering the initial fall duration (ms).
* 4 Arduino Uno: The controller that calculates acceleration logic and monitors the switch state.

### Challenges & Solutions:
### The "Frozen" Code:
          Problem: 
          
                The Arduino needs to wait for a number and then wait for a switch move without skipping ahead.

          Solution: 
          
                I used "Input Blocking" (while-loops). 
                This tells the Arduino: "Do not move an inch until you see a number on the screen or feel the switch slide."
                
### Simulating  Gravity:
          Problem: 
          
                 A real hourglass speeds up as it empties, but a simple timer stays at one speed.
                 
          Solution: 
          
                I added "Math Acceleration.
                "After every LED turns off, the code multiplies the delay by 0.7, making each following light disappear 30\% faster than the one before it.

### The "Double-Loop" Error:
          Problem: 
          
                 If the switch stays in the "Open" position, the hourglass would instantly restart and empty itself again.

          Solution: 
          
                 I added a Mandatory Reset rule. The code stays paused at the end until the user physically slides the switch back to the "Closed" position, 
                 mimicking the act of flipping a real hourglass.

### Code Logic:
* 1 Serial Parsing: Uses Serial.parseInt() to capture numeric timing data directly from the user's keyboard.
* 2 Physical Gating: Employs while(digitalRead() == STATE) to pause the program execution until a specific hardware change occurs.
* 3 Sequential Acceleration: Uses a multiplier ($0.7$) to dynamically reduce the delay() value, simulating the effect of gravitational acceleration.
* 4 Loop Synchronization: Links the software reset to a physical switch position, ensuring the sequence only triggers when the user is ready.

### Logic Flowchart Diagram:
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/82c19484-cbb6-4f4f-a5bc-7b4fb90757f0" />


Link - https://www.tinkercad.com/things/6TjCYtL1rp7-kinetic-hourglass-slideswitch

---
