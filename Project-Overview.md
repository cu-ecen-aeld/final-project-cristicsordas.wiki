
**Overview**

Basic controlling of the 4WD SmartCar for Raspberry Pi developed by Freenove (www.freenove.com).

Goals: 
Develop an application based on the aesdsocket server and the corresponding drivers for controlling the robot (find obstacles,
move the car, ...). Following the model of real car messages the application should handle communication messages in the format ID, PDU.

A client should be able to create use-case actions by sending different commands to the robot.
The real scope is to extend the actions by implementing drivers (GPIO configuration, motor and light control through PWM values, ... ) for the raspberry pi linux kernel. 

The message has the format:

| ID | PDU |

This is an example for moving the left wheel of the car:

1 2 0 2000

where:

* 1 - the Message "1" means move the wheels of the car   

The PDU in this case has the following meaning:
* 2 - the action : move the left wheel of the car
* 0 - Forward ( 1 is for Backward)
* 2000 - pwm value, it can be increased for having more speed



![](https://github.com/cristicsordas/raspi_robot/blob/main/doc/diagram2.png)

**Target Build System**

Buildroot

**Hardware Platform**

Raspberry Pi 4B, 64 Bit, 4WD Smart Car for Raspberry Pi

**Open Source Projects Used**

No open source projects used 


**Previously Discussed Content**

The controlling application is based on the aesdsocket.

**Shared Material**

For the driver development I used examples from these sources:
* https://github.com/ALIBERA/linux_raspberrypi_book.git (the book "Linux Driver Development with Raspberry PI" from Alberto Liberal)
* for the PCA9685 https://github.com/barulicm/PiPCA9685.git
* the examples written in python delivered by Freenove https://github.com/Freenove/Freenove_4WD_Smart_Car_Kit_for_Raspberry_Pi/tree/master/Code

**Source Code Organization**

Buildroot Repository is hosted at 
[buildroot repository](https://github.com/cu-ecen-aeld/final-project-cristicsordas.git)

Application code is hosted in the repository at 
[application repository](https://github.com/cristicsordas/raspi_robot.git)

**Team project members:**

Cristian Csordas

**Schedule Page**

[project schedule](https://github.com/users/cristicsordas/projects/2)

**Video outline page**

[https://github.com/cu-ecen-aeld/final-project-cristicsordas/wiki/Video-Outline](https://github.com/cu-ecen-aeld/final-project-cristicsordas/wiki/Video-Outline)

**How To**

For testing the project you need to follow these steps:
* checkout the buildroot repository
* Update the file base_external/post_buid/wpa_supplicant.conf with the credential of your wifi router
* build the linux image with the build.sh script
* insert the sdcard into the pc and flash it with the command:
 sudo dd if=buildroot/output/images/sdcard.img of=/dev/sdb conv=fdatasync bs=1M
* checkout the application
* for testing the motor run the script "python main.py --app=motor --ip_address=... --port=9000 --file_name=test_car". 
Use the ip address of the raspberry pi
* for testing the motor-light run the script: "python main.py --app=light --ip_address=... --port=9000". 
  