### Early Version
![PXL_20221108_183435698](https://user-images.githubusercontent.com/64502681/206864045-0e1221d2-09b0-4641-9cda-15769fc6ea4c.jpg)

![PXL_20221108_183435698](https://user-images.githubusercontent.com/64502681/206864030-86132399-b774-46e5-8022-f4e5c671b065.jpg)

![PXL_20221112_175300098](https://user-images.githubusercontent.com/64502681/206864084-e9584026-b058-47d1-b39f-64dafd41ea40.jpg)

![PXL_20221112_175252385](https://user-images.githubusercontent.com/64502681/206864090-0bfbad8e-e869-4998-a767-55b724af0e01.jpg)

#### Components

### Final Version
![PXL_20221210_155725380](https://user-images.githubusercontent.com/64502681/206864116-255945e4-b438-48db-97b1-a87752e6f89f.jpg)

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

