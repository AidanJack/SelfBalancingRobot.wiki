### Early Version
The initial electrical version as seen below in Figures 1 & 2 contained all the components which required soldering with the exception of the wiring and a terminal block. When initially planning how to tackle the creation of the PCB, I had decided that it would be best to attach all major components first, then attach the wiring, then attach the power cables. One thing to note is the long line of solder seen in Figure 2 connecting the power terminal to the stepper motor drivers Vmot and GND pins. The reason I chose to do this instead of using wire was because the amperage that would be drawn from the drivers would be far too high for the 24 AWG wire that I had. Therefore, I opted to create my own connection by soldering a line so that the width would be larger and would indeed safely support the current required by the motors. If I had obtained the 14AWG wire earlier in the project then I would have opted to use that instead to save time.

<img src="https://user-images.githubusercontent.com/64502681/206869637-525010e1-c906-4f46-affe-21b8e6443d2f.jpg" width=30% height=30%>

Figure 1: Top side of the proto board, Version 1.

<img src="https://user-images.githubusercontent.com/64502681/206864045-0e1221d2-09b0-4641-9cda-15769fc6ea4c.jpg" width=30% height=30%>

Figure 2: Underside of the proto board, Version 1.

In the second version as seen in Figures 3 & 4, there are several key additions such as the battery wiring, further additions to control wiring, and wiring for the DC-DC converter. Although there are no drastic changes in design or implementation from the initial version, there is one thing to note that was a lesson learnt for me. In this version, I tried to create a parallel connection from the battery with one end going to the board and the other going to the DC-DC converter. I did this by attempting to solder on 14 AWG wire to directly to the board which did not work very well and eventually fell off. This Failure made me rethink my strategy for creating parallel section in the wires. I ended up teaching myself how to splice one wire onto the middle section of another wire to create a desired parallel section. This lesson served me greatly as I into the future versions.

<img src="https://user-images.githubusercontent.com/64502681/206864084-e9584026-b058-47d1-b39f-64dafd41ea40.jpg" width=30% height=30%>

Figure 3: Top side of the proto board, Version 2.

<img src="https://user-images.githubusercontent.com/64502681/206864090-0bfbad8e-e869-4998-a767-55b724af0e01.jpg" width=30% height=30%>

Figure 4: Underside of the proto board, Version 2.

#### Components

### Final Version
In comparison to version one, the final version has vastly changed as many more things have been added and removed to create the board shown below in Figure 5. While working on this version I tried to go back and fix some of the issues that I had created in earlier versions using the lessons I have learnt along the way such as the splicing technique described in version 2. One key thing to notice in Figure 5 is the fact that there are two separate Elegoo Nanos. Only one of these are actually in use since I had encountered an issue with the first one which made it unusable and therefore I had to replace it. For more details on my approach to solving this issue, see Challenges below.

<img src="https://user-images.githubusercontent.com/64502681/206864116-255945e4-b438-48db-97b1-a87752e6f89f.jpg" width=30% height=30%>

Figure 5: Final Version of the proto board mounted on the robot using hot glue.

#### Components
* 2 x Nema 17 Stepper Motors (17HS4401)
* 2 x A4988 Stepper Motor Drivers
* 1 x MPU 6050 IMU
* 1 x Elegoo Nano
* 1 x LIPO Battery 3S 11.1V 2150mah
* 1 x DC - DC Converter (7V-35V -> 5V)
* 2 x Proto Board
* 24 AWG Hookup Wire
* 14 AWG Wire

### Challenges
Throughout the course of developing this project I ran into a multitude of challenges. Some challenges I faced were technical such as components malfunctioning and some challenges were non-technical like not being able to find where to buy the necessary components. Despite this wide range of challenges, I learnt greatly from each and every one. However, there was one specific challenge which is easily the greatest electrical challenge I faced.

In the earlier electrical versions a cheap Arduino knockoff was used to try and save money. This was evidently a mistake as after I finished soldering the microcontroller and the rest of the components to the proto board I began testing the components. In this phase of testing I realized that the cheap knockoff was built incorrectly and therefore the I2C communication pins where connected to ground internally therefore , making them useless. My initial attempt to fix this issue was to desolder the microcontroller by using a solder wick and flux however after several hours of trying this I could not get the wick to absorb the solder. Therefore, I had to disconnect all the wire and route them to a new microcontroller which I mounted on another proto board next to the main board. This is why in the final version image there are two Unos mounted. After reflecting on this challenge and my solution the lesson I learnt was to never forget to test every component individually on a breadboard before soldering it as there is a good chance it will never come off.

