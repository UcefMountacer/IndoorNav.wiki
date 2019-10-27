## getting accelerometer data from the sensor
We will get started by viewing the data on textViews in order to check if the sensor is good

        // Create our Sensor Manager
        SM = (SensorManager)getSystemService(SENSOR_SERVICE);

        // a sensor manager contains : default for type, and listener to get data from it;

        // Accelerometer Sensor
        mySensor = SM.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

        // Register sensor Listener
        SM.registerListener(this, mySensor, SensorManager.SENSOR_DELAY_NORMAL);

        // Assign TextView
        xText = (TextView)findViewById(R.id.xText);
        yText = (TextView)findViewById(R.id.yText);
        zText = (TextView)findViewById(R.id.zText);
    }


    @Override
    public void onSensorChanged(SensorEvent event) {
        xText.setText("X: " + event.values[0]);
        yText.setText("Y: " + event.values[1]);
        zText.setText("Z: " + event.values[2]);
    }
  
We get this: 

![56897067_268520610570643_8435052797086400512_n](https://user-images.githubusercontent.com/47783157/67629029-2eff0000-f870-11e9-80e5-cfb10aff4224.jpg)