# 3D Multi Object Tracking with Ardupilot Copter, TX2 nad stereo camera

## Papers

### Multi Object Tracking

Simple Online and Realtime Tracking with a Deep Association Metric: https://arxiv.org/abs/1703.07402

Towards Real-Time Multi-Object Tracking: https://arxiv.org/abs/1909.12605

### Object Detection models

YOLOv3: https://arxiv.org/abs/1804.02767

CenterNet (DLA or Resnet): https://arxiv.org/abs/1904.07850

### UAV specific

Object detection on aerial imagery using CenterNet: https://arxiv.org/abs/1908.08244

* MOT datasets
VisDrone: http://www.aiskyeye.com/

* TensorRT C++: 
1. PyTorch + ONNYX
2. Tensorflow + UFF
https://www.tensorflow.org/versions/r2.1/api_docs/python/tf/experimental/tensorrt/Converter

https://github.com/dusty-nv/jetson-inference

tensorNet subclass

https://github.com/NVIDIA/TensorRT/tree/release/7.0/samples/opensource/sampleUffSSD

* Other C++ libs:
** DLib

* ROS
1. https://github.com/dusty-nv/ros_deep_learning
2. Implement Nodelets
3. MAVROS: https://dev.px4.io/v1.9.0/en/ros/mavros_installation.html
4. Stereo camera wrappers
4.1. Realsense D435: https://github.com/IntelRealSense/realsense-ros
4.2. ZED Stereo: https://github.com/stereolabs/zed-ros-wrapper




TX2:
* Jetpack 4.3 (CUDA, TensorRT)
* ROS
* Stereo Camera SDK

PC
* PyTorch
* AirSim



