# Project Introduction and Problem Statement
My goal for this project was to control a Baxter robot to catch a ball. My research is in robotics and I felt like this would be a fun challenging project. For the robotic vision side of things, I would need to be able to track a ball and identify the 3D position of the ball relative to the robot. For the robot control, I would need to be able to control Baxter's end effector accurately to cartesian positions. My final implementation was as shown in the block diagram below.
![](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/flow_diagram.png)

Each of the blocks is discussed in the sections below. The code to get the 3D ball position, update the ball trajectory, and predict the catching location is [here](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/pose_publisher_webcam.py). The code to determine the desired joint angles is [here](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/qdes_baxter_publisher.py).

# Get 3D Ball Position
To get the 3D ball position relative to Baxter's base frame, I made a stereo camera pair using a laptop camera and a webcam mounted to a board (so that once I found a calibration between the two cameras, it wouldn't change). The setup is shown in the image below where 'B' is the baxter base frame, 'RC' is the right camera frame, and 'LC' is the left camera frame (note that the frames in the image are not necessarily oriented as shown, but are in the correct cartesian positions).

![](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/bax_frames.png)

I used the following steps to calibrate the cameras and get 3D data:
1. Calibrate each individual camera using the instructions and repository provided [here](https://github.com/pmarke/camera_calibration). From this you should get a calibration matrix K and distortion parameters d for each camera.
2. Calibrate the stereo pair using ROS by following the instructions [here](http://wiki.ros.org/camera_calibration/Tutorials/StereoCalibration). Note that in this case, I wasn't using synchronized stereo cameras, so I had to pass the following arguments as instructed [here](http://wiki.ros.org/camera_calibration): --approximate=0.01 (this makes it so it uses the closest time stamped images from each camera for the calibration) and --no-service-check (this disables the check for set_camera_info services at startup. This calibration gives you a rotation R and translation T between the two cameras. In this case it gives you the transform to move you from the right camera frame into the left camera frame; I used the inverse of this as I wanted the ball position relative to the right camera (the laptop) since it was easier to define a transformation matrix from the right camera to Baxter's base. In order to calibrate the cameras, I needed to print a large calibration board as a small one is not visible in full scale by both cameras at the same time. ![](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/IMG_20180425_120817.jpg)
3. Define a transformation from the right camera to Baxter's base. I did this manually by measuring.
4. Blur then threshold the image from each camera using a HSV thereshold for a blue ball (or whatever color ball you are using). Then perform multiple erosions and dilations to eliminate unwanted noise. I then passed this thresholded image into a [camshift tracker with a Kalman filter](https://github.com/kraudust/byu_classes/blob/master/robotic_vision/final_project/mean_shift.py) in order to track the ball and get a pixel location for the center of the ball in each image.
5. Convert the pixel locations to normalized image coordinates using the K and d parameters for each camera (cv2.undistortPoints).
6. Pass the normalized pixel coordinates for each image along with the transformation matrix (3x4) for each camera (which you obtained from the stereo calibration using the identity for the right camera) into cv2.triangulatePoints in order to get a 3D location of the ball (note that you need to divide by the 4th element of the result to get correct results). This gives you a 3D location of the ball.
# Update Ball Trajectory
In order 
# Predict Ball Catch Location
# Determine Desired Joint Angles
# Command Robot

