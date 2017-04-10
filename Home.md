# Project Hardware:

* [UP board 4GB RAM+ 32 GB eMMC](http://up-shop.org/up-boards/43-up-board-4b-32-gb-emmc-memory.html)
* [Intel RealSense R200](https://software.intel.com/en-us/realsense/r200camera)
* [Adafruit 16-Channel PWM / Servo HAT for Raspberry Pi](https://www.adafruit.com/products/2327)
* [Adafruit DC & Stepper Motor HAT for Raspberry Pi](https://www.adafruit.com/products/2348)
* [Robot Chassis](https://www.amazon.com/UniHobby-Chassis-Maximum-Aluminum-Projects/dp/B01IRKKGKI/ref=sr_1_6?ie=UTF8&qid=1491499571&sr=8-6&keywords=Smart+Car+Chassis+4WD)

# Setting up the UP Board:

The UP board does not come with an operating system installed. We are currently running Ubuntu 16.04 with an UP board specific Kernel.

To setup the UP board, follow these steps in order.

1. Install Ubuntu 16.04 using a bootable usb drive (Daniel has a drive available, or a new drive can be made. If making a new drive, it is easiest to do from a Linux machine.)

2. Install Librealsense with necessary patches. Librealsense is a cross platform API for the Real Sense depth camera.
* The GitHub repository for Librealsense can be found here: [librealsense](https://github.com/IntelRealSense/librealsense)
* To install librealsense, follow the instructions in the installation guide here: [instructions](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)

3. Install pyrealsense, which is a python wrapper for the Librealsense API.
* The GitHub repository for pyrealsense is here: [pyrealsense](https://github.com/toinsson/pyrealsense)
* Best way to install pyrealsense is to use pip as root
`sudo pip install pyrealsense`
* pip should already be installed with python, but if not you may have to install setuptools and wheel

4. Install OpenCV computer vision software
* Easiest way to install OpenCV is to use an install script
* create a file "install-opencv.sh": `emacs install-opencv.sh`
* Copy the script here into the new file and save: [install script]( https://github.com/milq/milq/blob/master/scripts/bash/install-opencv.sh)
* Run the install script- this will take some time `bash install-opencv.sh`

5. Install QT Creator development IDE (This needs to be updated with final file association steps)
* Follow installation guide here: [install guide](https://wiki.qt.io/Install_Qt_5_on_Ubuntu)

6. Install the UP board linux kernel for Ubuntu 16.04
* Installation instructions can be found on the UP wiki here: [UP wiki](https://up-community.org/wiki/Ubuntu)

7. Remove generic linux kernels
* This ensures the board boots using the UP board kernel
* Instructions for removing the generic kernel are here: [kernel removal](https://up-community.org/wiki/Ubuntu)

# Using the AdaFruit DC & Stepper Motor Hat:

The Adafruit DC & Stepper Motor Hat is found here: [Product page](https://www.adafruit.com/products/2348)

1. Download and install the AdaFruit python code that has been modified by Emutex for the Up Board

* Install the "Adafruit_GPIO" library following the instructions at the top of the page here under "overview": [GPIO library](https://up-community.org/wiki/Adafruit)
* Install the "Adafruit Motor HAT Python library" following instructions here: [Motor hat library](https://up-community.org/wiki/Adafruit#Using_Adafruit_DC_.26_Stepper_Motor_HAT_on_UP)

2. Solder headers and terminal blocks as shown here: [hardware setup](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi)

3. Connect to power supply or battery: [powering the hat](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/powering-motors)

4. Connect appropriate DC motor (NOTE: example code DCTest.py works with block M3, not M1): [connecting DC motors](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/using-dc-motors)

5. To run an example, follow the directions here: [examples](https://up-community.org/wiki/Adafruit#Using_Adafruit_DC_.26_Stepper_Motor_HAT_on_UP)

NOTE: examples must be run as root: `sudo python DCTest.py`

# Using the AdaFruit 16 Channel PWM/Servo Hat:

The Adafruit 16 Channel PWM/Servo Hat is found here: [product page](https://www.adafruit.com/products/2327)

1. Download and install the AdaFruit python code that has been modified by Emutex for the Up Board

* Install the "Adafruit_GPIO" library following the instructions at the top of the page here under "overview": [GPIO library](https://up-community.org/wiki/Adafruit)
* Install the "Adafruit_PCA9685" Python library following instructions here: [Servo hat library](https://up-community.org/wiki/Adafruit#Using_Adafruit_16-Channel_PWM_.2F_Servo_HAT_on_UP)

2. Install MRAA which is needed to manage some I2C communication tasks
* MRAA GitHub repository is here: [MRAA](https://github.com/intel-iot-devkit/mraa)
* Follow the instructions under "Installing on Ubuntu"

3. Solder headers and terminal blocks as shown here: [hardware setup](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/)

4. Connect to power supply or battery: [powering the hat](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/powering-servos)

5. Connect appropriate servo: [servo connection](https://learn.adafruit.com/adafruit-16-channel-pwm-servo-hat-for-raspberry-pi/connecting-servoss)

6. To run an example, follow the directions here: [examples](https://up-community.org/wiki/Adafruit#Using_Adafruit_16-Channel_PWM_.2F_Servo_HAT_on_UP)

NOTE: examples must be run as root: `sudo python simpletest.py`
