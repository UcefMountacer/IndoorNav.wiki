##  **1. ABSTRACT**

Accelerometers are sensors that send the acceleration values through 3 axis: x, y and z. A intuitive way to get some information about the sensor position is to double integrate the acceleration. However, numerical integration (which is the only way for us to integrate) is far from perfect. In fact, numerical integration generate a hell of a drift that can be enormous. Drift and noise from the sensor is what need to be filtered.

##  **2. Raw acceleration data**

The software I used to analyse the data and get this work done is MATLAB. Through an app in my smartphone, I can get the acceleration data set for a defined time and with a defined frequency. Here is an exemple of raw data from a walk of 6 meters: 


![image](https://user-images.githubusercontent.com/47783157/67629005-c44dc480-f86f-11e9-9aa9-0f22b82e5c05.png)
                  
_figure1: 6 meters walk. From x(left) to z(right) axis_
 
As you can see, the data is pretty noisy and appear to be difficult to filter. CONTINUE READING.

##  **3. Harnessing useful data**

In this stage of my work, I used the trapzoidal method to integrate the acceleration. This method is not optimized and have it's own drift that can be challenging to get rid off. But I happen to have acceptable results.

First thing we need to know the difference between drift and noise. Noise is a fluctuation from the stright baseline of the signal, while Drift is a shift from the stright base line. 

![](http://hplc.chem.shu.edu/NEW/HPLC_Book/Detectors/noise.gif)

Numerical integration methods cause drift to occur. This is general for all method of integration even the sophisticated ones. This drift occur when the integration time increase. The noise however comes from the accelerometer. It is important to know that the frequency of the input of our sensor-which is mouvement-affects the type of noise that we will have. Fast, high frequency mouvements (vibrations) suffer from Gaussian noise. Slow, low frequency motion suffer from drift. Since we are making a system to be used by humans, it's safe enough to considerate that the input of the sensor will be composed from low frequency motion (the human walk) and vibrations (you'll have to expect some vibrations from anywhere even people's sound 🗣️ or stereos 📾).

Now, to harness to useful data the choice I made was to filter high frequency noise from the accelerometer. Meaning that I applied a lowpass 50th order FIR filter on the acceleration data ax, ay & az.


![Capture2](https://user-images.githubusercontent.com/47783157/67629017-fa8b4400-f86f-11e9-97cc-1ea2483aebc5.JPG)

_From x(left) to z(right) axis_

I then double integrated the acceleration data to get the displacement in time (see matlab function cumtrapz). The result is a bit messsy due to the drift from the integration. Note also that we have 3 displacements: x, y and z. Likely to what is used in kalman filter but more simpler (when fusing 2 sensors and deciding which info to get at an instant), I gave importance to y-axis which is the nearest to the mouvement direction of a man moving with his smartphone (80%). I gave the last 20% of the information to x and z. 

![](https://github.com/UcefMountacer/IndoorNav/blob/master/Capture.JPG)

For another example with a distance of 28 meter, the algorithm gave in result 28.0064. Even that the test was done on changing environment that include stairs!

![](https://github.com/UcefMountacer/IndoorNav/blob/master/plot.JPG)

##  **4. Choosing filters frequencies**

This is where the task get difficult. The fundamental thing of any filter is it's cutoff frequency. It's essential to know which value to use since making a mistake could leave some of the noise in the result, or worse eliminating some of the useful data leaving us with incomplete one.

For the lowpass freaquency used to filter the noise from the sensor, using a single value for all the test was enough. You may wonder why I talked about a "single value", that's because for the other highpass filter, the cutoff frequency is not the same. It depends on the distance traveled in each test and so it depends on the recording time.

I have found that the frequency tend to have a pseudo-exponential law that looks like this one: 

![plot](https://user-images.githubusercontent.com/47783157/67629022-0d057d80-f870-11e9-99bb-1471753094d6.JPG)

It tend to grow fastly when moving in between small distances but in higher distances the difference is small (10^-2). 

The next step would be to implement this algorithm in an android app.