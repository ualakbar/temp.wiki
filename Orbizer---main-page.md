## Functions:

### **settings()**:
Checks the number of monitors, if there is only 1 monitor, size is set to 1000x600 pixels, else, the main window is sent to the second monitor in fullscreen mode. The display monitor  or the window size can be changed by changing the values in the following lines:

```java
if(numberOfMonitors==1){
   size(1000,600,P3D);
}
else{
  fullScreen(P3D,2);
}
```

### **key_func(char k)**:
Checks keyboard inputs and executes the functions that are called when the user inputs them. The inputs are as seen below:

!!!!!IMAGE!!

### **restoreDefaults()**: 
Restores default projection settings.


