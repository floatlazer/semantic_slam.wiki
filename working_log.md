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

## Mai 31

### CPU percentage

- orb_slam2  ~2 cpu core
- openni2 ~ 1 cpu core
- rviz ~ 1 cpu core

### octomap insertion

307200 points per frame

- resolution 2cm, range 5m ~ 20s
- resolution 2cm, range 2m ~ 10s
- resolution 2 cm, range 10m ~30s
- resolution 5cm, range 10, ~8s
- Speed up insert cloud point [mail list](https://groups.google.com/forum/#!topic/octomap/rsD2tPs-6tc), [mail List](https://groups.google.com/forum/#!topic/octomap/mqQVoX7k2Uo)

### Voxel filter

- Voxel Filter 5cm, ~18000 points after filter, 5cm resolution, range 10 m, insertion ~ 1.1s
- Voxel Filter 2cm, depends a lot on distance. Long distance ~ 60000 points, ~ 15s. Short distance ~ 15000 points, ~1.5s.

## June 1

- xtion pro live: 0.8 - 3.5m [specifications](https://www.asus.com/3D-Sensor/Xtion_PRO_LIVE/specifications/)
- Octomap insertion, 3.5m ~ 7s
- Tested openmp with octomap, no improvement seen, use 4 core instead, abandoned

## June 4

### Facts

- octomap insertion takes 7 with a range 3.5m at 2cm resolution with 15000 points.
- message passing of ROS to rviz takes 1s.

### Possibilities to accelerate octomap generation and visualization

- A GPU version of octomap
- Homemade GUI in the place of rviz, message passing takes 1 s
- Down sample point cloud
  - Lower resolution
  - Different resolution at different distance (Difficult to implement with octomap)
  - Less point cloud density at large distance (Discret visualization)
- Do visualization in a lower frequency (every 10s ?, bad for demo)
- Incremental map visualization (with rviz max at 1fps)
- Put visualization in a seperate thread 
- Don't use ray casting (Cannot clear free space)
- Do ray casting only in a limited range

### Solution

- Move far points to raycast range then do voxel filter(by octomap)
- 2m 2cm  raycast ~1hz
- 3.5m 2cm raycast ~0.3hz

### Get pytorch version

```python
import torch
print(torch.__version__)
```

## June 5

PASCAL2012 

- username: XuanZ
- mdp: pre2018

PSPNet

## June 6

ADE20K dataset: unlimited vocabulary, objects & parts

## June 11

PSPNet inference at 473x473: 0.43s per frame

## June 12

FCN8s inference at 480x640: 0.4s per frame

Register color:

https://www.codefull.org/2016/03/align-depth-and-color-frames-depth-and-rgb-registration/

pcl python

camera intrinsic: ksimek.github.io/2013/08/13/intrinsic

ROS subscriber delay:  https://answers.ros.org/question/50112/unexpected-delay-in-rospy-subscriber/

Increase buffer size of subscriber

## June 15

Fixed point cloud converting efficiency problem

- For loop takes 0.7 s per 640x480 frame
- Vectorization of points data: using x.view('<f') to convert np array rows, takes 0.01s

Fixed converting to ros point cloud too slow problem
- x.tolist() ~0.15s,  x.tobytes ~ 0.30s. Too slow
- Solution: using cloud_data = np.getbuffer(pcl)[:]  ~0.01s (possibly because of in place operation)

Fixed new publishing pcl too slow problem

- Should convert directly to bytes before sending. Send data as list takes 0.6s. Send data as bytes takes ~0.01s

Overall fps : 30s :+1: :+1: :+1: 

## June 18

### Choice for seg CNN

- ICNet: 
  - good: accurate, 30fps on 1024x2048
  - bad: designed for high resolution image, net is complicate
- SegNet
  - good: architecture is clear
  - bad: not fast enough, accuracy 
- ENet
  - good: very fast
  - bad: accuracy

## June 19

SegNet: loss cannot go below than ~0.9

##June 20

- Fine tune PSPNet 50 on SUNRGBD, pretrained on ade20k

- Input size 473x473, batch size 4

- Try first to overfit a small dataset (40 images)

  - loss droped to 0.3 after 24 epochs. 

- ros + PSPNet 50 on 473x473: ~3hz (0.26 for inference) on 321x321 ~7hz (0.12 for inference)

- start fine tuning

  - image size 321x321
  - batch size 10
  - learning rate 0.001
  - epoch 50 (shall not needed)
  - training: 5200
  - validation: 5000
  - ~18:30

  

- about input size: https://github.com/hszhao/PSPNet/issues/15

## June 21

Training result:

- 36 epochs

- Overfitting after 13 epoch
  - train loss: 0.457
  - FreqW acc: 0.489
  - Overall Acc: 0.644
  - Mean Acc: 0.439
  - Mean IoU: 0.317

Migrate to pytorch 0.4.0

```sh
screen -S xuan_train
ctrl a + d
screen -r xuan_train
exit
```

## June 25

Train result of the weekend

- train PSPNet 5285, val 5000, batch size 2 on one GPU

- 21 epochs 1h50 / epoch
- learning rate 0.001 for first 12 epochs, 0.0001 for later 9,
- best model on 19 epoch (val mIoU 0.248)
- overfitting after 10 epochs
- mean IoU: train 0.417, val: 0.24

## June 26

Train result:

- train PSPNet 1000, val 1000, image size321x321
  - SGD, lr 0.001, weight decay 0.001
  - overfiting after ~8 epochs. Mean IoU go up slowly after. reach mIoU 0.268
- train 5285, val 5000 on same settings
  - overfiting after ~3 epochs. Mean IoU reached 33.6
- Try to augment weight decay
- ***BUG of requires_grad: I was actually fine tuning all net work ...***

## June 27

Training PSPNet result of june 26:

- fine tuning final convolutional layer + final classifier

- train 5285 val 5050 batch size 16, image size 321x321
- use scheduler lr = lr *0.95 ^ epoch
- Still overfiting, best val mIoU 0.30 at epoch 6

ros reindex packages after catkin_make:

```sh
rospack profile
```

Make seg_cnn into a ros package

Clean code and files

## June 28

Training PSPNet, resulat of june 27:

- Train all network, try increase weight decay to 0.005 (old value 0.001), not working
- 321x321
- All dataset

Fix batchNorm2d layers and fine tune the whole network, no improvement seen on 1k train-val

Camera use hardware registration. Quality improved a lot.

Tested semantic segmentation 3D reconstruction
## June 29

***model.eval() DON'T freeze paremeters, should use requires_grad=False to prevent param update***

I actually was also training the batchNorm2d layers... Just  didn't estime the mean and variance...

Let's try it again.

Add doxygen style comments for octomap generator

## July 2

Training result of weekend:

All dataset, freeze bn, res101, no improvement seen

Semantic label fusion:

- Recursive Bayesian udate:
  - pros: optimal for estimation
  - cons: cost too much memory, dont scale well with number of semantic classes
- Keep only the best label and its confidence

## July 3

Add SemanticOctree class to keep track of color confidence.

Color updating:

- Same color: average the confidence
- Different color
  - Less confident: keep old color, reduce confidence by multiplying 0.9
  - More confident: update color and confidence

Tried freeze bn layers and train on SUNRGBD 473x473. No improvement val mIoU ~33% after 7 or 8 epochs

## July 4

TODO:

- Bayesian Fusion
- Publish semantic color image
- Use ADE20K trained model
- Depth prediction
- Color depth synchronization

## July 6

Peudo code for selective recursive bayesian update:

```python
Current: L_k: set of labels, others_k, mesure P_k
New: L_k+1, others_k+1, mesure P_k+1

if L_k == L_k+1:
	do nothing
else:
	for label in L_k not in L_k+1, ordered by P_k(label):
		Add label into L_k+1
		P_k+1(label) = alpha * P_k+1(others_k+1) # Asign probabilty of new label as a 													   portion of others probability. e.g. 													   alpha = 0.8
		P_k+1(others_k+1) -= P_k+1(label) # Update others probability
	# Same thing for the other L_k
	for label in L_k+1 not in L_k, ordered by P_k+1(label):
		Add label into L_k
		P_k(label) = alpha * P_k(others_k)
		P_k(others_k) -= P_k(label)
# Now L_k and L_k+1 have the same elements
L_update, others_update = Bayesian_fusion({L_k, others_k}, {L_k+1, others_k+1})
Keep N first elements in L_update, put others into others_update
```

## July 9

Training for July 06:

- Image size 473x473
- Whole dataset
- With scheduler 0.9 ** epoch
- mIoU 0.313

PointSemantic

```c++
xyz float[4]
rgb float
semantic_color[3] float[4]
confidence[3] float[4]
```

 ## July 13

Finish Bayesian fusion. 

Compile old rgb version with same code.

Add service to toggle semantic color.

### July 16

TODO:

-  Launch file
- Color depth synchronization
- Depth prediction ???
- Inner node of semantic octree