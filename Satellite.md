### **init()**:
Initializes the satellites by running current_path_file(), check_exists(), and check_start_end_time(). If satellite and/or sensor files are found in the current directory, executes load_sat_data() and/or load_sensor_data()

### **read_data()**:
Checks what data is available and runs it if data_reset = false and data isn't found faulty. Runs satellite, sensor, visitation heatmap, and power heatmap if they are enabled.

### **sensor_data(int senH, int senS, int senB, int senS)**:
Draws sensor data point by point.

### **Satellite_data()**:
Draws satellites as small ellipses. Also executes the drawing of satellites in the zoom window.

### **load_img()**:
Loads the appropriate image for the simulation. The images are the regular Earth map, the coverage heatmap obtained via visitation calculations, and white contour Earth map used for power heatmap simulation.

### **coverage_toggle**:
Toggles the images from load_img()

### **load_sat_file()**:
Loads the satellite file obtained from STK, searches for key words in headers, and writes the data into multiple files (one per satellite) in the needed format. These files are stored in the dataSplit directory.

### **check_start_end_time**:
Checks the start and end times of the satellites. This data is prioritized over any other time information.

### **load sat_data()**:
Creates buffers for each satellite to read the data line-by-line. This was done to take the load off of the RAM (faster simulation, but uses more buffers).

### **read_sat_data()** 
Reads satellite buffers one line per draw() function call.

### **sat_time_step()**
Checks the satellite time step and takes this as the priority time step in the simultaion.

### **load_sen_file()**:
Loads the sensor file obtained from STK, searches for key words in headers, and writes the data into multiple files (one per sensor) in the needed format. These files are stored in the dataSplit directory.

### **check_one_sensor_size()**:
Checks how many points one sensor instant is comprised of. This is done by searching for the first line that is equal to the first line of the sensor file. Thus, it is assumed that all the sensors are the same.

### **load_sen_data()**:
Creates buffers for each sensor to read the data line-by-line. This was done to take the load off of the RAM (faster simulation, but uses more buffers).

### **read_sen_data()**:
Reads sensor buffers one sensor impression per draw() function call.

### **store_sen_data()**:
Stores the data read in read_sen_data(). This was created to take the load off the program when the data isn't used but needs to be read.