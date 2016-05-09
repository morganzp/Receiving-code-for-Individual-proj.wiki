
##FINAL INDIVIDUAL PROJECT 
For my final project, I decided to redesign how an RC car works. To start, I will list the goals for what I wanted to achieve and what actually got done. 

Initial Goals for the project:

1. Connect a user controller to the car via blue-tooth.

1. Use flex sensors to control acceleration in the forward motion.

1. Use flex sensors to control acceleration in the reverse motion.

1. Have flex sensors control the steering in the left and right motion.

What I actually accomplished is everything from bullets 1-3 above. Now, don't mistake this for not knowing how to improve this to do all 4 bullets. The only reason I was unable to incorporate the steering was because the motor was either defective or their was not enough on-board power to run two DC motors from the Motor driver chip. It uses the same code and as the other DC motor accept I would send the message left or right to the receiving code instead of forward or reverse. It would then process this and set the digital pins to high or low depending on which way it was turning. In the following sections I will describe my approach to the code and the added value. 


###Setup For Transmitting
To start, I had to set the HC-06 blue-tooth module to a master mode so that I could connect it to the HC-05 slave receiver on the RC car itself. In order to do this, you have to set pin 34 high on the module which you can do by pressing and holding the button on the module down while powering it. Then you will see a slow blinking red light which will indicate its in command mode. In the serial window, you can then enter commands such as _AT+UART_ and _AT+ROLE_ to check the baud rate and set the role of the blue-tooth module as master which is 1. After the module is set to the master chip, you can then select a command that only a master blue-tooth will receive which is _AT+ACCN(M)_ which will connect with the first chip it sees which was the HC-05 slave chip. I had to turn off all blue-tooth devices in the room to get this to work but it connected and is now latched with just that chip until I give it a command to pair or auto-connect with another device. 

After the two arduinos were able to communicate wirelessly it was time to test the flex sensors. For this I used the analog inputs _A0_ and _A1_. I then read these values onto the serial monitor which to my disappointment only ranged from 0-8. So to fix this, I used a _map_ function to project this small range from 0-100. This is nice for when I improve upon my design this summer and I can add different stages of acceleration such as 0-33(full speed), 33-65(medium speed) and 65-100(stand still). The way I have my code written now is that when the first flex sensor is flexed passed the 65 reading, it will begin moving in the forward direction.
`if (flexNumber1<65&&flexNumber2>65){
    BTserial.println("<FORWARD>");
    if (DEBUG){Serial.println("FORWARD command sent");
    Serial.println(flexNumber1);}    
    delay (50);`

###Setup For Receiving


###Added Value

###Parts Used and Total Cost 
* 2-Arduino Uno Models

* 1-L293D Motor Driver IC

* 4-2.2"Flex Sensors

* 2-LEDs

* 1-RC car from Wal-Mart

* 3-9V batteries

* 1-HC-05 slave blue-tooth module

* 1-HC-06 master/slave blue-tooth module

###Total Time Dedicated
* Getting blue-tooth devices to connect - 3 hrs

* Figuring out the L293D IC - 2 hours

* Figuring our flex sensor values and mapping - 1.5 hrs

* Coding and integration - 5 hrs

* Applying serial commands to transmit and receive data - 3 hrs

In total, I roughly spent about 15 hours on my final individual project which includes tweaking the mapped analog input values and range testing and figuring out how to connect my two arduino boards. 

###References
[http://www.martyncurrey.com/arduino-to-arduino-by-bluetooth/](http://www.martyncurrey.com/arduino-to-arduino-by-bluetooth/)




