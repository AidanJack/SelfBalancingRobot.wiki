### Early Versions
Since I wrote all the software versions in one day, I did not push any of the code to the repository until I arrived at later versions. Due to this mistake, the early versions of code cannot be found however, they can be described. The very first version comprised only of reading from the MPU unit. I used this first version as a way for me to learn how to manually read from the MPU and fuse the data to estimate the pos of the robot. In the next version, I built on top of this software by beginning to experiment with controlling the stepper motors and testing how fast they could reliably be turned. The first version which attempted to fully integrate the sensor with the motors worked by pipping the theta estimate directly into the motor delay. In this version, I discovered that the motors top speed was significantly less when integrated with the pos estimation. This was when I decided to try and use a library by jrowberg (more about the library below) which used interrupts to interact with the MPU. Switching to this library completely solve the above problem and therefore, I kept using this library for all later versions. 

### Final Version
#### Components
* I2C Communication
* Control System
* State Estimation

#### Control Systems
The Control system for this project has the two following subcomponents:
* PID Controller
* PID output to Actuator Delay

**PID Controller**
Since this project is relatively quite simple I decided that using a simple control system such as a PID would be the most affective. I implemented this controller in such a way which would support two modes; POS_HOLD and POS_FREE. When the system is in POS_HOLD, the controller uses a cascading PID design in which the outer loop considers the robots x position and the inner loop considers the robots theta position. The reason for having the theta as the inner loop is because in a cascading design, the inner loop reacts to changes in state faster than the outer loop and since the theta is the main goal variable, theta must be the inner loop. For POS_FREE, the system switches to using a single PID which only considers the theta and disregards robot position.

**PID Output to Actuator Delay**
Bridging the output from the PID to the input for the Motors presented an interesting design choice. Since stepper motors are being used, the rotational velocity of the motors is set by the length of delay that is set between each step taken. This means that when the PID controller says "go faster" it outputs a higher value however, to make the motor go faster the delay needs to be lowered. 

My first attempt at design this conversion was to have the PID output values in revolutions per second (rps) and then I would calculate the time delay needed by applying the kinematics formula Omega = Theta / Time. This approach was quickly found to have a flaw. As the rps increases, the delay asymptotically approaches zero. the fastest the stepper motors can safely spin is with a delay of 50us. Therefore, I decided to try an even simpler approach which would allow me to easily set the bounds for the delay.

The next approach taken was to take a constant maximum delay (minimum speed around theta = 0) and subtract from that maximum delay the direct output from the PID controller. This waY I can easily set the bounds for the maximum delay and I can easily set the minimum delay (maximal speed) by setting the PID output to the maximum delay - 50 when the PID output is greater than the maximum delay - 50. This has the effect of clamping the delay of the motors between two easily configurable values. For this reason, I decided to use this approach for conversion from PID output to actuator input.

#### State Estimation
State estimation is the process of using observations (sensor data) to estimate the state of the system (state variables). For the purposes of this robot, the sensor data being read is the [MPU 6050](https://github.com/AidanJack/SelfBalancingRobot/wiki/Electrical-Document) and the state of the robot is a 2D state composed of the x position and the theta position in degrees. Originally, I was going to read the sensor data manually and fuse the gyroscope and accelerometer data using a complementary filter. This is what I had done in early versions of the software however the major problem with this was that it did not make use of the MPU 6050s interrupt pin. Moving into the later software versions, I quickly realized I did not have sufficient time to implement the sensor fusion with the interrupt pin myself so therefore I made use of the Arduino [I2C library by jrowberg](https://github.com/jrowberg/i2cdevlib) under the MIT License. This library handles reading and parsing the sensor data using interrupts for me so that I could focus on the control systems.