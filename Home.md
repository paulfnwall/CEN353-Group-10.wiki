**Introduction**

The purpose of this project was to create a Simon says game using the Arduino kit. There will be a random light up a series of LED lights one at the time. In order to win the player has to repeat the sequence correctly. However, if the player messes up the sequence it will make a buzz sound saying its incorrect and start all over again. TinkerCAD was also used to help create the prototype of what had to be build. 

**Summary**

 The first led light of the sequence will light up for about a second and you will press the button corresponding with the light in order to play. If you get the sequence right another LED light will be added to the sequence. However, if you get the sequence wrong, the night rider lighting effect occurs and multiple sounds to indicate failure. After this occurs the sequence resets all over again starting a new sequence. 

**How the project works**
<br><br>
	We have five LEDs and five buttons. We generate a random sequence from one to five. Depending on what number is generated, an LED will light up. We have it set to the following: one will light up the red LED, two will light up the green LED, three will light up the blue LED, four will light up the yellow LED, and five will light up the white LED. There is a tone associated with each LED. As the appropriate LED lights up, the tone associated it will play.
<br><br>
	The user is supposed to press the button next to the LED once it lights up. We get the user input by reading the state of the button. When the user presses a button, the LED associated with the button will light up and the tone associated will play. We need to check if the user pressed the correct button. If they did, we will add another LED to the sequence and repeat. If the user presses the wrong button, we will play the Knight Rider effect. For this, first pin turns on, the next pin turns on, then turn off the previous pin, go through all the LEDs, and repeat going back to the first pin. There is a different sound associated with each LED that will play depending on which LED that lights up. These tones are deeper compared to the tones when playing the game because it sounds nicer. 

**TinkerCAD**

![](https://github.com/paulfnwall/CEN353-Group-10/blob/master/Tinker%20Cad%20Project.png)

**Schematic**

![](https://github.com/paulfnwall/CEN353-Group-10/blob/master/Diagram.png)

**Actual Circuit**

![](https://github.com/paulfnwall/CEN353-Group-10/blob/master/SimonSetup.jpg)

**Parts List**
* Arduino Uno R3
* 5 LEDs
* 5 330 Ohms resistors
* 1 Piezo
* 5 Push buttons
* 5 10k Ohms resistors
* 1 Breadboard

![](https://github.com/paulfnwall/CEN353-Group-10/blob/master/Parts%20List.png)

**Who did what**

We all built the physical project with the Arduino kit we were given. We got together to work on the code. We used Arduino.cc as reference for the incorrectAnswer function and the playTone function. The team used GroupMe as a form of communication and collaboration then when we were done we uploaded everything to GitHub which resulted in an incorrect contribution breakdown.
