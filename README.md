# PID-control-in-LabVIEW

The goal was to hold an LED at a brightness chosen by the user. We placed a Vernier light sensor facing the LED and measured the ambient light with the LED off. During a run, the sensor sent its reading to LabVIEW through a SensorDAQ. LabVIEW compared the measured illuminance with the target, expressed in lux, and adjusted the electrical drive to the LED. If the reading fell below the target, the controller increased the drive. If it rose above the target, the controller reduced the drive.
With the LED off, we measured the ambient light with the sensor in its operating position. We used that reading to correct the feedback signal. On each pass through the loop, LabVIEW subtracts the corrected measurement from the setpoint. If the LED is too dim, the error is positive and the proportional term increases the drive. The integral term accumulates error across iterations, so a persistent shortfall continues to increase the drive even when the instantaneous error is small.

The front panel displays the measured illuminance and output command separately. Its waveform chart shows how the light reading evolves as the controller approaches the setpoint.
Tuning the LED
Parameter	Setting in our setup
Setpoint range	50–600 lux
Ambient reading with LED off	25 lux
Proportional gain	0.001
Integral gain	0.001
Derivative gain	0


The LED responds quickly to changes in drive. Differentiating the sensor reading would also amplify sample-to-sample fluctuations, so we set the derivative gain to zero. The integral term uses a running sum of sampled errors. Its effective strength per second therefore depends on how often the loop runs. <br>

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/f883b026-b056-4580-a5b1-9c1a19e1241a" />
 <br>Figure 1. Measured LED illuminance rises toward the 200 lux setpoint under PI control and levels off near the target. The front panel reads 200.175 lux at the instant shown.  <br>
 <img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/00187e27-15bc-4503-8a0b-1c4524452459" /> <br>
 Figure 2. LabVIEW code for the LED tuning PID. 


### Ping-pong ball levitation
A fan blows air upward beneath a ping-pong ball. The ball floats when the upward force from the moving air balances its weight. Increasing the fan speed gives the ball more lift and makes it rise. Reducing the fan speed lets gravity pull it lower. The goal of the experiment was to hold the ball at a chosen height by adjusting the fan as the ball moved.

We first tried LabVIEW’s built-in PID VI, then built our own controller to regulate the fan. On each pass through the loop, LabVIEW reads the ball’s position from a motion sensor and compares it with the target. If the ball falls below the target, the controller calls for more airflow. If it rises above the target, the controller calls for less.

https://github.com/user-attachments/assets/af989621-a38d-4f0b-8cad-4ddfd4e249c4


Video 1. A ping-pong ball floats in the fan’s airstream while the custom LabVIEW PID controller adjusts fan drive using position feedback. <br>
<br>
<img width="656" height="358" alt="image" src="https://github.com/user-attachments/assets/879fbae7-94ed-4ff0-983c-8ff426421292" /> <br> 
Figure 3. LabVIEW code for the levitating ping-pong PID. 

