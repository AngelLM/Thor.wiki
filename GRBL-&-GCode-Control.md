# GRBL & GCode Control

## Compiling and Uploading GRBL to the Arduino Mega board.
It's suggested to follow this links of the official GRBL wiki to learn how to generate the .hex file and then how to flash it into the Arduino Mega.
* [How to compile GRBL](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fgrbl%2Fgrbl%2Fwiki%2FCompiling-Grbl&sa=D&sntz=1&usg=AFQjCNGeibdYowUq-jCIAAN3s4QzNdUZUQ)   
* [How to flash GRBL](https://github.com/grbl/grbl/wiki/Flashing-Grbl-to-an-Arduino)

If you want to modify the firmware's code, first modify it using your favorite text editor then compile it and then flash it to the board.                     

## Controlling Thor via Gcode                        
 [Universal GCode Sender](https://github.com/winder/Universal-G-Code-Sender) can be used to send the GCodes to the board.
 Gcodes can be sent typing them in the dialog box and pressing SEND button (or enter). They can also be sent making a .gcode file and opening it with the GCode Sender (this is pretty useful to program a movement sequence)                                             
#### Move : ```G0 & G1```              
**Usage**
```
G0 Annn Bnnn Cnnn Dnnn Xnnn Ynnn Znnn Fnnn
G1 Annn Bnnn Cnnn Dnnn Xnnn Ynnn Znnn Fnnn
```

**Variables**

Not all variables need to be used, but at least one has to be used 
* **Annn** : The angle to rotate to on the First Articulation (Motor #1)
* **Bnnn** : The angle to rotate to on the Second Articulation (Motor #2)
* **Cnnn** : The angle to rotate to on the Second Articulation (Motor #3)
* **Dnnn** : The angle to rotate to on the Third Articulation (Motor #4)
* **Xnnn** : The angle to rotate to on the Forth Articulation (Motor #5)
* **Ynnn** : The angle to rotate to on the Fifth & Sixth Articulation (Motor #6)
* **Znnn** : The angle to rotate to on the Fifth & Sixth Articulation (Motor #7)
* **Fnnn** : The feedrate per minute of the move between the starting angle and ending angle (if supplied) 

***Note: B&C must be the same number***

**Examples**

```G0 A10 B45 C45 D-45 X15 Y5 Z-5```   
This code will move to 10º the 1st Art., to 45º the 2nd Art.,  to -45º the 3rd Art.,  to 15º the 4th Art. and will rotate the wrist (5th&6th Art)

```G1 A20 X-20 F1000```  
This code will move to 20º the 1st Art. and to -20º the 4th Art at 1000 degrees/min speed

#### Tool  : ```M3```
**Usage**

```
M3 Snnn
```
**Variables**

* **Snnn** : Output tool signal value


## GRBL Commands
GRBL also has its own commands, [here is a list](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#grbl-v11-realtime-commands).
The most useful ones are:
* [**View and write Grbl settings**  : ```$$``` and ```$x=val```](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#and-xval---view-and-write-grbl-settings)
* [**Kill Alarm Lock**  : ```$X```](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#x---kill-alarm-lock)
* [**Run Homming Cycle**  : ```$H```](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#h---run-homing-cycle)


