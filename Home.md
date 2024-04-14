# Vibration Sensor Interfacing
For this project, I have interfaced with the SW-420 vibration sensor. This chip has three pins, VCC, GND, and Digital Output. When the chip has power, it will output a 0 when it does not detect vibration, and a 1 when the chip detect vibration.

## Code
The code in the repository interfaces with the chip and displays readings onto an LCD screen. Upon powering the Arduino, the code will do an initial check to display the class code and that the LCD is working correctly. After the initial LCD check, the code will display the amount of times the vibration sensor is triggered, and display an integer number of times the sensor is triggered. The sensor will detect vibration by shaking, tapping, or bumping the chip.

## Demonstration (Click Image)
[![Video Demo](https://i9.ytimg.com/vi_webp/7wFhUVTiVyA/mq1.webp?sqp=CJi78bAG-oaymwEmCMACELQB8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGGUgWShQMA8=&rs=AOn4CLB0Kr--6mhlYoeKMNCptdhAbA7jQQ)](https://www.youtube.com/watch?v=7wFhUVTiVyA)