
##FINAL INDIVIDUAL PROJECT 
For my final project, I decided to redesign how an RC car works. To start, I will list the goals for what I wanted to achieve and what actually got done. 

Initial Goals for the project:

1. Connect a user controller to the car via blue-tooth.

1. Use flex sensors to control acceleration in the forward motion.

1. Use flex sensors to control acceleration in the reverse motion.

1. Have flex sensors control the steering in the left and right motion.

What I actually accomplished is everything from bullets 1-3 above. Now, don't mistake this for not knowing how to improve this to do all 4 bullets. The only reason I was unable to incorporate the steering was because the motor was either defective or their was not enough on-board power to run two DC motors from the Motor driver chip. It uses the same code as the other DC motor except I would send the message _LEFT_ or _RIGHT_ to the receiving code instead of forward or reverse. It would then process this and set the digital pins to high or low depending on which way it was turning. In the following sections I will describe my approach to the code and the added value. 


###Setup For Transmitting
To start, I had to set the HC-06 blue-tooth module to a master mode so that I could connect it to the HC-05 slave receiver on the RC car itself. In order to do this, you have to set pin 34 high on the module which you can do by pressing and holding the button on the module down while powering it. Then you will see a slow blinking red light which will indicate its in command mode. In the serial window, you can then enter commands such as _AT+UART_ and _AT+ROLE_ to check the baud rate and set the role of the blue-tooth module as master which is 1. After the module is set to the master chip, you can then select a command that only a master blue-tooth will receive which is _AT+ACCN(M)_ which will connect with the first chip it sees which was the HC-05 slave chip. I had to turn off all blue-tooth devices in the room to get this to work but it connected and is now latched with just that chip until I give it a command to pair or auto-connect with another device. 

After the two arduinos were able to communicate wirelessly it was time to test the flex sensors. For this I used the analog inputs _A0_ and _A1_. I then read these values onto the serial monitor which to my disappointment only ranged from 0-8. So to fix this, I used a _map_ function to project this small range from 0-100. This is nice for when I improve upon my design this summer and I can add different stages of acceleration such as 0-33(full speed), 33-65(medium speed) and 65-100(stand still). The way I have my code written now is that when the first flex sensor is flexed passed the 65 reading, it will begin moving in the forward direction. In the code below you can see that this will only go forward if flex sensor 2 is also not trying to be activated. This is just a security measure to make sure that voltage isn't being applied across both terminals on the motor. 

`if (flexNumber1<65&&flexNumber2>65){`

    `BTserial.println("<FORWARD>");`

    `if (DEBUG){Serial.println("FORWARD command sent");`

    `Serial.println(flexNumber1);}    `

    `delay (50);`

Similar to the forward direction, the motor will go in the reverse direction if flex sensor 2 is passed the 65 marking and if flex sensor 1 is not being activated as well. The code is identical to that above. As described briefly, if both or neither of the flex sensors are being used at the same time, the master arduino sends a _STILL_ command which will not move the car at all. 


###Setup For Receiving
The code I referenced for the receiving portion of my code for the slave arduino is in the references section at the end of this wiki. The code is pretty simple to explain to someone. There are three commands that are currently sent from the master to the arduino:

1. _STILL_ - which will not move the car at all

1. _FORWARD_ - will move the car in the forward direction

1. _REVERSE_ - will move the car in the reverse direction

Here is the code that basically does everything on the slave arduino (mounted on the car). 

`analogWrite(E2, 255); `

      `if      (strcmp ("FORWARD",receivedChars) == 0)  { `
        `digitalWrite(7,HIGH); `
        `digitalWrite(I3, HIGH);`
        `digitalWrite(I4, LOW);`
        `}`
      `else if (strcmp ("STILL",receivedChars) == 0) { `
        `digitalWrite(6,LOW);                          `
        `digitalWrite(7,LOW);    `
        `digitalWrite(I3, LOW);`
        `digitalWrite(I4, LOW);`
    `}`
      `else if (strcmp ("REVERSE",receivedChars) == 0) { `
        `digitalWrite(6,HIGH);    `
        `digitalWrite(I3, LOW);`
        `digitalWrite(I4, HIGH);`
    `}`

In the first line, E2 is the enabling pin for the chip which is set to full speed. You can similarly set it to half speed by putting in 127 instead of 255. You can see that when the receiver gets a _FORWARD_ command that it writes the control pins for the L293D IC as high and low which will move it forward. All you have to do when the _REVERSE_ command is received is to reverse the order of high and low of those same control pins. When they're both low (and _STILL_ is received), then it will simply not activate the motor at all. The portion of the code that I used in my project just limits the data length of the blue-tooth transmission (which is 20 characters) and tells the receiver when I have incoming data (which is always unless you switch the transmitting portion off). 

###Added Value
The added value is all of the transmitting code which was not too complicated to write after a bit of research. Whats nice is that you can use the built in Serial library to transmit and receive most of the data. I set up all the analog input readings for the other two flex sensors which are not being used due to lack of power. But the code is simple to follow: if you flex the sensor to a certain mapped value, you use the Serial.println() command and this will be received by the slave arduino. In the near future I'm going to write two other commands which will turn the second motor to steer. It will look the same as the above code but here is a sample:

`if (flexNumber3<65&&flexNumber4>65){`

    `BTserial.println("<LEFT>");`

    `if (DEBUG){Serial.println("LEFT command sent");`

    `Serial.println(flexNumber3);}      `

    `delay (50);    `

 `}`

The same code would be used to make it steer to the right as well. Another thing to mention is that my device works with only a 50msec delay between readings which is clearly unnoticeable to a human being.  

The added value to the receiving code was all the code that involved the use of the L293D motor driver chip below:

`#define E2  10 //Enable Pin for motor`

`#define I3 8  //Control pins for the motor `

`#define I4 9  //`

`void setup() {`

   `pinMode(E2, OUTPUT);`

    `pinMode(I3, OUTPUT);`

    `pinMode(I4, OUTPUT);`

Also the code above in the setup for receiving section was what I added as well which tells the motor which direction to run. The only reference code I used is pasted in the code section and is labelled as reference code. 

Again, I want to expand this to steer as well as driving in both directions and I would also like to add some brighter LED's that blink depending on the direction the car is going.

The range of the vehicle when testing was about 65 feet which I was very impressed with. This makes it a feasible toy to play with and has a comfortable but not large range of operation. 

###Parts Used and Total Cost 
* 2-Arduino UNO Models

* 1-L293D Motor Driver I.C.

* 4-2.2"Flex Sensors

* 2-LEDs

* 1-RC car from Wal-Mart

* 3-9V batteries

* 1-HC-05 slave blue-tooth module

* 1-HC-06 master/slave blue-tooth module

Even though I had or borrowed most of these parts, to start from scratch including the price of buying a frame to mount all your hardware on is about $125.00. 

###Total Time Dedicated
* Getting blue-tooth devices to connect - 3 hrs

* Figuring out the L293D I.C. - 2 hours

* Figuring our flex sensor values and mapping - 1.5 hrs

* Coding and integration - 5 hrs

* Applying serial commands to transmit and receive data - 3 hrs

In total, I roughly spent about 15 hours on my final individual project which includes tweaking the mapped analog input values and range testing and figuring out how to connect my two arduino boards. 

###References
1. [http://www.martyncurrey.com/arduino-to-arduino-by-bluetooth/](http://www.martyncurrey.com/arduino-to-arduino-by-bluetooth/)

1. [http://www.instructables.com/id/Remotely-Control-LED-using-HC-05-Bluetooth-Arduino/?ALLSTEPS](http://www.instructables.com/id/Remotely-Control-LED-using-HC-05-Bluetooth-Arduino/?ALLSTEPS)




