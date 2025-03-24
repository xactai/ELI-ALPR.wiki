# Installation on nVIDIA-PC

## Dependencies

To run the ELI-ALPR application, the following dependencies are required:

- OpenCV 64-bit installed.
- Darknet ([the Alexey version](https://github.com/AlexeyAB/darknet)) installed.
- MongoDB, Node.js and JSON for C++ installed.
- TDarknet models (to be downloaded from Google Drive).
- Code::Blocks (optional for C++ source).

**Note**: Ensure all dependencies, particularly CUDA and CUDNN, are compatible with your GPU model.

---

## Installing the dependencies.

### Step 1: General Setup

Update and upgrade your system packages first:

```bash
$ sudo apt-get update 
$ sudo apt-get upgrade
$ sudo apt-get install curl libcurl3
$ sudo apt-get install cmake wget
$ sudo apt-get install libcanberra-gtk*
```
## Step 2: Install Node.js

To install Node.js, run the following commands:

```bash
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
## Step 3: Install MongoDB

For MongoDB, use the following steps:

```bash
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
$ echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
$ sudo apt-get update
$ sudo apt-get install -y openssl mongodb-org
```
Start and enable the MongoDB service:
```bash
$ sudo systemctl start mongod
$ sudo systemctl enable mongod
```
## Step 4: Install JSON for C++

This library is required for JSON support in C++ applications:

```bash
$ git clone https://github.com/nlohmann/json.git
$ cd json
$ mkdir build
$ cd build
$ cmake ..
$ make -j4
$ sudo make install
```
## Step 5: Install Code::Blocks

Install Code::Blocks for developing in C++:

```bash
$ sudo apt-get install codeblocks
```
## OpenCV Installation

Follow these steps to install OpenCV with CUDA support for optimal performance on nVIDIA GPUs:

```bash
$ git clone --depth=1 https://github.com/opencv/opencv.git
$ git clone --depth=1 https://github.com/opencv/opencv_contrib.git 
$ cd ~/opencv
$ mkdir build
$ cd build
$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules -D EIGEN_INCLUDE_PATH=/usr/include/eigen3  -D WITH_OPENCL=OFF  -D WITH_CUDA=ON  -D CUDA_ARCH_BIN=7.5  -D CUDA_ARCH_PTX="sm_75"  -D WITH_CUDNN=ON  -D WITH_CUBLAS=ON  -D ENABLE_FAST_MATH=ON  -D CUDA_FAST_MATH=ON  -D OPENCV_DNN_CUDA=OFF   -D WITH_QT=OFF  -D WITH_OPENMP=ON  -D BUILD_TIFF=ON  -D WITH_FFMPEG=ON  -D WITH_GSTREAMER=ON  -D WITH_TBB=ON  -D BUILD_TBB=ON  -D BUILD_TESTS=OFF  -D WITH_EIGEN=ON  -D WITH_V4L=ON  -D WITH_LIBV4L=ON  -D WITH_PROTOBUF=ON  -D OPENCV_ENABLE_NONFREE=ON  -D INSTALL_C_EXAMPLES=OFF  -D INSTALL_PYTHON_EXAMPLES=OFF  -D PYTHON3_PACKAGES_PATH=/usr/lib/python3/dist-packages  -D OPENCV_GENERATE_PKGCONFIG=ON  -D BUILD_EXAMPLES=OFF .. 
```

- Need to change the values of CUDA_ARCH_BIN & CUDA_ARCH_PTX. It depends on your GPU model.

```bash
$ make -j4
$ sudo rm -r /usr/include/opencv4/opencv2
$ sudo make install
- cleaning (frees 300 MB)

# Clean up
$ make clean
$ sudo apt-get update

# Verify installation
$ dpkg -l | grep libopencv
```
Follow this [guide](https://qengineering.eu/install-opencv-4.5-on-jetson-nano.html).

## Darknet Installation

Clone and install Darknet:

```bash
$ git clone https://github.com/AlexeyAB/darknet.git
$ cd darknet/
```
- Modify the Makefile to enable GPU, OpenCV, and other features:

```bash
$ nano Makefile
```
- Edit the following settings:

```bash
$ GPU=1 
$ OPENCV=1 
$ CUDNN=1 
$ OPENMP=1
```
- Then build Darknet:

```bash
$ make clean
$ make -j8
```

Follow this [guide](https://qengineering.eu/install-darknet-on-jetson-nano.html).

## Darknet models.

Due to their large size, The required Darknet models for ELI-ALPR can be downloaded from Google Drive:
[ELI-ALPR_models.zip](https://drive.google.com/file/d/1UCQi0BwtzOgcblaIPGi_V0Yim2yXBHKI/view?usp=share_link).<br>

After downloading, unzip the models and place them in the corresponding folder within the MyDir/models directory.

------------

## Installing the Application.

To clone the repository and install the ELI-ALPR application:

```bash
$ mkdir MyDir
$ cd MyDir
$ git clone https://github.com/xactai/ELI-ALPR.git
```
Your directory structure should look like this:

```bash
.
├── models
│   ├── lp-detection-layout-classification.cfg
│   ├── lp-detection-layout-classification.data
│   ├── lp-detection-layout-classification.names
│   ├── lp-detection-layout-classification.weights
│   ├── lp-recognition.cfg
│   ├── lp-recognition.data
│   ├── lp-recognition.names
│   ├── lp-recognition.weights
│   ├── vehicle-detection.cfg
│   ├── vehicle-detection.data
│   ├── vehicle-detection.names
│   └── vehicle-detection.weights
├── include
│   ├── darkunistd.h
│   ├── http_stream.h
│   ├── MJPG_sender.h
│   ├── Numbers.h
│   ├── Regression.h
│   ├── RTSPcam.h
│   └── Tjson.h
├── src
│   ├── http_stream.cpp
│   ├── MJPG_sender.cpp
│   ├── main.cpp
│   ├── Regression.cpp
│   ├── RTSPcam.cpp
│   └── Tjson.cpp
├── CMakeLists.txt
├── config.json
└── YOLO_ALPR.cbp
```
------------

## Running the Application.

Before running, update the config.json file with your desired parameters (such as the video input source).

### Option 1: Using CMake

```bash
$ cd MyDir
$ mkdir build
$ cd build
$ cmake ..
$ make
```
After building, you will find the ALPR application in MyDir.

![alt text](../outputs/Images/Installation_steps_ELI_ALPR.png)

![Installation_steps](../outputs/Images/Installation_steps_ELI_ALPR.png)

![alt text](../outputs/Images/ELI-ALPR_Succesfully_installed.png)

### Running the Application
```bash
$ ./ALPR
```
This will start processing the input based on the defined video source and display real-time results.

#### Option 2: Using Code::Blocks
Load the project file YOLO_ALPR.cbp in Code::Blocks and run with `<F9>`.<br>

## Additional Notes
- For a full hands-on guide, refer to the Hands-On Guide provided by Q-Engineering refer to the [Hands-On](https://qengineering.eu/deep-learning-examples-on-raspberry-32-64-os.html#HandsOn).<br/>

