### **setup_powerHeatmap()**:
To enable, set setup_PowerHeatmap_done to false. This function creates the "mask" to display the earth contour on top of the heatmap as well as other initializations. Runs min_max_alt() function.

### **run_PowerHeatmap()**:
Runs setup_PowerHeatmap(), powUpdate(), and process_data() functions.

### **max_min_alt()**:
Loads all satellite data one file at a time and looks for instances of highest and lowest power received on earth (currently accounting only for losses due to distance). min_pow is set to be 3dB less than the minimum power received in direct sight of a satellite.

### **powUpdat()**:
Updates maximum and minimum power values using the method in max_min_alt() depending on the user inputted powers.

### **process_data()**
Calculates and draws the heatmap. This is done using an image of a circular heatmap that is attached to the shape of the sensor using the line
```java
pow[i1].vertex(s.sensor_data[i1][i2][0],s.sensor_data[i1][i2][1]);
```
This way, any sensor shape can be used. This shape is then repeatedly stamped over itself (while being rescaled) in order to accurately represent the received power of the satellite. It is done in 2 parts: one for regular satellites, and one for the edges. At the edges the shape is shifted to the center in order to be drawn correctly, and then back to its original place.