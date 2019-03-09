##  **1. ABSTRACT**

Accelerometers are sensors that send the acceleration values through 3 axis: x, y and z. A intuitive way to get some information about the sensor position is to double integrate the acceleration. However, numerical integration (which is the only way for us to integrate) is far from perfect. In fact, numerical integration generate a hell of a drift that can be enormous. Drift and noise from the sensor is what need to be filtered.

##  **2. Raw acceleration data**

The software I used to analyse the data and get this work done is MATLAB. Through an app in my smartphone, I can get the acceleration data set for a defined time and with a defined frequency. Here is an exemple of raw data from a walk of 6 meters: 

                             ![img1](file:///C:/Users/Mountassir%20Youssef/Desktop/Capture.JPG)

As you can see, the data is pretty noisy and appear to be difficult to filter. CONTINUE READING.

##  **3. Harnessing useful data**

In this stade of my work, I used the trapzoidal method to integrate the acceleration. This method is not optimized and have it's own drift that can be challenging to get rid off, because of it's stochastic nature. But I happen to have acceptable results for the methods used.


