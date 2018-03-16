 ## by Yuhan Hu

* Introduction
     * In this project, the goal is to design an automatic pet feeder. Powered by Arduino Uno, using a 3D printed anger, a force sensor, LCD and a stepper motor. This project is inspirited by my friends. Many of my friends have one or more pets. And the cat is the most popular one they choose. Like all pets, their feline friend requires fresh food every morning. But rather than disrupt their sleep or daily routine. Why not build an automatic pet feeder for them?

*  Purpose 
      * The desired automatic pet feeder should be able to provide fresh food when the pet wants to. When a cat or dog come to the feeder and stand on the force sensor, there will be food come out with indicator bulb light up. At the same time, the LCD screen would display the feed quantity.

*  Function
      * The automatic pet feeder includes two main parts, force sensor and stepper motor. It not only applies to domesticate pet, but also can be used in large-scale farm or zoo. In this way, the cost of labor can be saved.

*  Electrical
      * 1 Arduino Uno
      * 1 Stepper Motor
      * 1 Force sensor
      * 1 3D printed Auger parts
      * 1 LCD screen
      * Wires
![](https://github.com/Huber777/ECE387Midterm/blob/master/Circuit.jpeg)
![](https://github.com/Huber777/Automatic-Arduino-feeder/blob/master/Circuits.png)
*  Design
      * To develop the automatic pet feeder, there are one input and two outputs. The input is the force sensor that when it senses the force on it, it will send data into the Arduino board. Once the Arduino get the force value larger than a constant 50, it will call two outputs to work. The stepper motor will start to work with a LED indicator light up, rotate in a certain degree which can be adjust due to pets’ appetite. At the same time, the program in the Arduino board would count the times that pet have, then you can get the feed quantity displaying on the LCD screen, the other output.  
![](https://github.com/Huber777/ECE387Midterm/blob/master/Block%20Diagram.png)

*  How does it work
      * It basically works well as the desired automatic pet feeder. The stepper motor can rotate in desired degree when the data from force sensor higher than 50. And LCD screen displays the feeder quantity once the motor rotates. 

*  Known Issues 
      * Issues: There is a problem that if the pets continuous keep giving force to the force sensor, the food also will come out continuously. In this way, the pets may eat too much because they lack of ability to self-control. 
      * The force sensor is losimg contact with the Arduino board using the female to male wires. 

*  Challenge
      * To solve the issue above, I need to develop more functions in this automatic pet feeder. In the further development of this project, I am going to add a time control of the stepper motor. Thus, the quantity can also be controlled for pet's healthy. If possible, I want to add a wireless control.
      * To contact the force sensor tightly, I can electrical weld the wire and sensor together.

*  Conclusion
      * Finally, the automatic pet feeder is build by Arduino Uno. The main purpose is provide convenience to people who have a pet. It can make more progress using Arduino. For instance, adding the timer makes the feeder more automatic. The food will be provide in certain time and it will be healthful for the pet. Besides the timer, there are more innovations about the feeder to be developed in the future. 

*  References
      *  (2017, October 09). Automatic Arduino Powered Pet Feeder. Retrieved March 16, 2018, from          https://www.instructables.com/id/Automatic-Arduino-Powered-Pet-Feeder/
      * Arduino Lesson 16. Stepper Motors. (n.d.). Retrieved March 16, 2018, from https://learn.adafruit.com/adafruit-arduino-lesson-16-stepper-motors/arduino-code