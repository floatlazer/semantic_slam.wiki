### Install semanticFusion

- Install java 8
- Install OpenNI2 from source
- Install Pangolin from source (should install eigen first)
- Install Cuda 9.1
- Install SuiteSparse 
  - sudo make install INSTALL=/usr/local
  - install liblapack-dev and libblas-dev libopenblas-dev
  - ccEdit SuiteSparse_config.mk, set CUDA_PATH

## Mai 18

### Build ORB-SLAM

- Add <unistd.h> in include/System.h
- Add Boost to ROS dependency, see [issue](https://github.com/raulmur/ORB_SLAM2/pull/507/files)

### Open camera in ROS

```sh
roslaunch openni2_launch openni2.launch
```

### Calibrate camera with ros camera_calibration with checkBoard

```sh
rosrun camera_calibtration cameracalibrator.py --size 8x6 --square 0.101 image:=/camera/rgb/image_raw camera:=/camera/rgb
```

### Run ORB-SLAM

- Redirect topics

```
rosrun topic_tools relay /camera/rgb/image_raw /camera/image_raw
```

- SLAM

```sh
rosrun ORB_SLAM2 Mono ORB_SLAM2/Vocabulary/ORBvoc.txt xtion/xtion.yaml
```

- AR

```sh
rosrun ORB_SLAM2 MonoAR ORB_SLAM2/Vocabulary/ORBvoc.txt xtion/xtion.yaml
```

##Mai 22

### Discussion with David and Clément

- Try first SfM (Structure from Motion) learning for single image depth prediction
- Then try DepthNet by computing orientation information from ORB-SLAM
- Try 3D reconstruction in ROS with ORB-SLAM

### Fork ORB-SLAM2

- Try to use octomap to make a 3D map

## Mai 23

### Write a tf broadcaster for camera pose

- Tcw: World position transformed into camera coordinate
- sendTransform(…, "parent frame", "child frame")

### ORB-SLAM coordinate system

- +x to right
- +y to down
- +z to forward

## Mai 24

- Change to tf2 in ORB_SLAM ros mono
- Add launch file for octomap
- octomap works with depth camera

### Octomap

- Need to set `frame_id` to world frame

```
rosrun octomap_server octomap_server_node
```
### Frequency

- On computer .44 
  - ORB-SLAM2: 15hz-20hz (depends on feature points extracted)
  - ORB-SLAM2 + octomap + rviz: 5.5hz - 10 hz

### Create multiple git account

- [Link](https://code.tutsplus.com/tutorials/quick-tip-how-to-work-with-github-and-multiple-accounts--net-22574)
- Install ros kinetic on machine demo
- local install: 

```
cmake -DCMAKE_INSTALL_PREFIX=/home/interns/xuan/
```

##Mai 25

- Try to use ORB-SLAM RGB-D to resolve scale problem
- Try to use RGB-color in octomap
- Try to do semantic segmentation based on single image 
- Should use depth_registered to match color information
- ros rgbd-slam

## Mai 29

- Catkin for ORB_SLAM2 works, fix bug of not finding libORB_SLAM.so [pull request](https://github.com/raulmur/ORB_SLAM2/pull/2)

- remap topic

  ```
  <remap from="topic1" to="topic2">
  ```

## Mai 30

- Custom Octomap node works.
- Need to set parameters and enable open mp to achieve real time performance.