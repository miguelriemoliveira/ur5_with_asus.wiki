# UR5 with Asus Calibration

Packages to calibrate and use an universal robot UR5 with an Asus Xtion camera

# Usage

1 - Execute Launch file to get the Translation of ORIGIN, X AXIS and Y AXIS.

2 - 

# Accumulate Point Clouds 

1 - Connect to the ur5 network (default robot IP is 192.168.1.102)

2 - Connect camera USB

3 - Run the launch file roslauch ur5_with_asus_bringup demo_accumulate.launch

# Create Model Octomap

1 - Connect to the ur5 network (default robot IP is 192.168.1.102)

2 - Connect camera USB

3 - Run the launch file roslaunch ur5_with_asus_bringup demo_octomap.launch


# Save Octomap as Model

This will save the current octomap being published in topic /octomap_full to a octomap file called model.ot in world_model_consistency_check/octomaps

1 - Run the launch file roslaunch ur5_with_asus_bringup save_octomap_as_model.launch


# 

This will launch a file to octomap msg to load the model.ot as a ROS message and start up the compate octrees node

1 - Run the launch file 
    
	roslaunch ur5_with_asus_bringup model_check.launch




Creation of the Model octomap
4 - Run rosrun world_model_consistency_check octomap_msg2file _input:=/octomap_full to create the Model Octomap

Play the Model octomap
generate a ros message with the .ot file created on the previous step
5 - Run rosrun world_model_consistency_check file2octomap_msg _input:=NAMEOFFILE.ot



