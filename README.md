# This article contains code for mapping and visualizing an object from probing the target
**PLEASE NOTE THIS CODE IS MEANT AS AN EXAMPLE/TEMPLATE AND SHOULD NOT BE RAN!!! USE THIS TO CREATE MODIFICATIONS TO ENSURE SAFETY AND COMPATABILITY WITH YOUR ROBOT**


### Requirements to run:
- Fairino robot (This code was written with an FR5; joint values and cartesian positions will vary with model)
- XJC Force/Torque sensor
- Any end of arm tool with precision end effector for accurate probing
- Python packages: numpy, matplotlib, time, Fairino SDK (available at Fairino Documentation Page)


# The main code (Grid_test.py) is meant to accomplish the following:
- Given a starting joint position, size, and number of loops (number of probes per row and column) move to a hover point above an object (offsets determined by BASE COORDINATE SYSTEM)
- From the hover point, use servoCart() movements to slowly approach the target until a resistance force is met (controlled touch to the object)
- Record the point of detection and send that data to a .txt file

## The grapher (joint_torque_grapher.py) is meant to accomplish the following:
- Read and parse values from the .txt files 
- Display results as a 3D heatmap model to show rough shape of object probed (accuracy correlates with number of loops and size of map) shown below
![alt text](image.png)