### Early Hardware Version
The idea to create a structure such as this for the robot came from a few videos I has seen on YouTube such as [this](https://www.youtube.com/watch?v=I6z26LVu5y0&t=180s) when I was initially researching self balancing robots. I thought that for this purpose, this structure would provide enough space for all the components as well and provide a large surface on top which would allow for demonstrations where I could placed heavy objects on top of the robot to be balanced.

<img src="https://user-images.githubusercontent.com/64502681/206869106-8e4ef391-75cc-465c-bf2e-4157142119e1.jpg" width=30% height=30%>

Figure 1: Initial Hardware Version containing only the body and motors.

### Final Hardware Version
The final version of the hardware only differs from the initial with the addition of the wheels. These wheels however gave me quite the challenge in finding a wheel which would both work and fit within my budget. For more details regarding sourcing of the wheels, visit the Challenges section below. Something to note is that I have included in this repo under the CADFiles folder the .stl file for the 3D printed wheels.

<img src="https://user-images.githubusercontent.com/64502681/206864908-a4ab2a54-4a83-4ebe-b86d-ed38c0b4bc4b.jpg" width=30% height=30%>

Figure 2: Final Hardware Version which extends the initial version with the addition of the wheels.

#### Components
* 3 x Wood Slates
* 4 x Threaded Steel Bars
* 24 x Nuts
* 2 x Nema 17 Stepper Motor (17HS4401) Mounts
* 2 x Universal 5mm Shaft Wheel Mounts
* 2 x 3D Printed Wheels (15mm Thick, 100mm Diameter)

#### Challenges

While developing the self balancing robot I only had one hardware challenge. However, this challenge was so difficult to find a solution to that it took several weeks to solve. Said issue was my inability to find viable wheels. Due to the configuration of the motors and base plate,  I required wheels which were at least 80mm in diameter in order for there to be enough clearance between the ground the bottom of the motors. My first attempt at getting viable wheels was to search for a supplier of robot wheels.

I spent over a week spending hours a day searching every website and every store I could find to see if they had wheels that would satisfy my requirements. After searching over 40 stores, I could not find a set of wheels which would work or a company which had wheels and would ship to Canada. Due to this failure, I decided to use my 3D printer to print wheels so that I could get a cheap, strong, and exact pair of wheels. I designed a simple wheel using Fusion 360 and then uploaded it to the printer and waited for it to finish. Approximately 20 minutes after starting, I checked on the print and it was completely messed up. After spending the next six hours trouble shooting the printer I realized that there was no way id be able to figure this issue out with my limited experience with 3D printing. My final attempt at finding wheels was to have the McGill University "The Cube" 3D printing service print them.

After I received the wheels from "The Cube" I inspected them and found the layer adhesion to be very bad meaning that the overall strength of the parts will be greatly lowered. In an attempt to resolve this problem I covered the edges of the wheels in super glue to try and add some layer adhesion to the finished part. With this the wheels were finally almost finished. The only aspect missing was a grippy surface for the wheels. My idea for adding grip was to stretch some rubber bands around the wheels so they could act as a rubber coating. With the success of this idea I officially had viable wheels to attach to the frame.

