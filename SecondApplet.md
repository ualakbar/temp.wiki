### **initialize_heights()**:
Initializes heights of the components of the applet. This function allows for the proper resizing of the window.

### **check_resized()**:
Checks if the window has been resized to adjust the components accordingly.

### **get_values()**:
Gets projection parameter value inputs.

### **tab_manu**:
Creates the slide-out menu.

### **sim_options(boolean en, int x, int w)**:
Creates the simulation menu (1st tab).

### **projection_adjustments(boolean en, int x, int w)**
Creates the projection adjustments input menu.

### **sim_buttons(boolean en, int x, int w)**:
Creates the simulation options menu.

### **heatmap_func()**:
Creates the components for the adjustment of the visitation and power heatmaps.

### **heatMapInit()**:
Initializes both heatmaps.

### **sim_params(boolean en, int x, int w)**:
Creates the menu to input values for the simulation.

### **new_sim_f()**:
Executes when "New Simulation" button is pressed. Creates a JFileChooser dialog box (first for satellites, then for sensors) and re-initializes the simulation.

### **load_sim_f()**:
Executes when "Load Simulation" button is pressed. Creates a JFileChooser dialog box that opens to the "Saved Simulations" directory. allows to choose a folder only.

### **add_plne_f()**:
Executes when "Add Plane" button is pressed. Creates a JFileChooser dialog which allows for multiple file selection.

### **add_ground_station**:
Executes when "Add Ground Stations" button is pressed. Creates a JFileChooser dialog which allows to load a single file.

### **compute_coverage()**:
Executes when "Compute Coverage" button is pressed. Executes an external program "Generate_heatmap.exe" which does the calculation of visits and generates a file to the data directory. This function also writes a "info_sen_file" indicating the sensor files needed for the Generate_heatmap program.

### **generate_heatmap()**:
Calls the calculate_heatmap function and reinitializes the needed varibles.

### **generate_power_heatmap()**:
Calls the setup_power_heatmap function and reinitializes the needed varibles.

### **save_sim_f()**:
Saves the satellite, sensor, visits, coverage, and airplane data to the "Saved Simulations" directory.

### **close_all() -- NOT CURRENTLY USED**: 
Closes buffers.

### **restart_sim()**:
Reinitializes the simulation and reloads all buffers to start reading from the first line.

### **message_box()**:
Displays error messages, time, and satellite and sensor data.

### **check_data()**:
Checks if satellites and sensors exist, and if so, whether there is the same number of each. Also, checks if airplane data is within the satellite time frame. If not, they are deleted.

### **delete_sim()**:
Deletes satellites and sensors when a new simulation is created.

### **current_path_file()**:
Checks the current path to allow for saved simulations to be loaded.

### **zoomButton()**:
Creates the button to open and close the zoom window.
