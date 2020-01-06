# Minimum build ~$1,500
I estimate that the absolute minimum cost is going to be $1,500. Here I have included the minimum parts list with prices where I can.  
Because Parallax sells the Arlo Robotic Platform as a kit this list is fairly short.

## [Arlo Robotic Platform System from Parallax](https://www.parallax.com/product/arlo-robotic-platform-system)
The majority of the robot I use is just an [Arlo Robotic Platform](https://www.parallax.com/product/arlo-robotic-platform-system) from [Parallax](https://www.parallax.com/). [Parallax](https://www.parallax.com/) which is sold as a complete kit:  
* [Arlo Complete Robot System](https://www.parallax.com/product/28966)     $995.00  

## 3D Sensor
ROS needs a "LIDAR" or "Laser Scanner", but they are expensive, so the TurtleBot uses a 3D camera sensor instead. This can be either an XBox 360 Kinect or an Asus XTION PRO LIVE/B/U Depth Sensor or maybe an Orbbec Astra.  
Another option now is the new "rotary" scanners that, while similar to a "true LIDAR" are essentially a spinning single point distance measuring device. A few years ago these were expensive and returned poor resolution. They have improved a lot over the years though.  
**NOTE: The XBox ONE sensor will not work.** Although I've seen rumors online that it may be supported? Do some research.  

My **NEW** Recommendation:
* SLAMTEC RPLIDAR rotating scanners.
     * [RPLIDAR A1](http://www.slamtec.com/en/lidar/a1) - $100
     * [RPLIDAR A2](http://www.slamtec.com/en/Lidar/A2) - $350
     * [RPLIDAR A3](http://www.slamtec.com/en/Lidar/A3) - $600  

I recently swapped out my Asus Xtion for an A3 SLAMTEC RPLIDAR, and it is far superior to the 3D Camera option. Largely due to the 360 degree view, but also the simplicity.

A couple of people on the [ROS for Arlbot Google Group](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/ros-for-arlobot/jmHW2sj7duc/Ha7wPpUOAgAJ) have also had success with the A1 and A2 model on their robots.  
Each one is more expensive than the previous, but has higher resolution. **The A2 is probably the right compromise.** The A1 will probably be fussy due to the resolution, and the A3 is likely overkill, although I certainly enjoy it myself.  

**OR**

The old tried and true method has been to use a Kinect 360 Sensor. As of ROS Melodic, it is still functional.
* [Kinect 360 Sensor on Ebay](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=kinect+360&rt=nc&LH_BIN=1)     $40 (guess)
     * You will need a splitter for power if the sensor you get does not include one:
* [Xbox 360 Kinect AC Adapter/ Power Supply](http://www.amazon.com/gp/product/B004IXRXGY/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1)     $11
     * You can cut the AC adapter off of this and wire it to 12 volts.

**OR**

* ~[Asus XTION PRO LIVE/B/U USB 2.0 and USB 3.0 RGB and Depth Sensor](http://www.newegg.com/Product/Product.aspx?Item=N82E16826785030)     $169.99~  
**This item is discontinued. You might find one somewhere, but do not count on it.**  
NOTE: The Asus MUST be the "LIVE" version!  
     * The main benefits of the Asus over the Kinect are:
          * Smaller
          * Runs off of USB power

**OR**

* [Orbbec Astra](https://orbbec3d.com/product-astra/)     $149  
     * TurtleBot is experimenting with using the Orbbec Astra 3D camera: http://discourse.ros.org/t/new-depth-sensor-orbbec-astra-call-for-testing/252
     * I do not have one of these, and the support is still experimental, but I **think** this camera is the future direction for ROS.
     * Please check out this link and the links on it for more details: http://discourse.ros.org/t/new-depth-sensor-orbbec-astra-call-for-testing/252
     * I am not sure which "version" of the camera is best. I think you do **NOT** want the "S" version, but do some research and check the above link for more details.

* NOT recommended:
     * Scanse Sweep - Resolution is too low.
     * XV11 "Neato" Lidar from old vacuum cleaners - Resolution to low and rotation not stable.

## Laptop Computer     $200 to $300
ROS Runs on Ubuntu on a PC. My setup does **not** work on Android or Raspberry Pi.  
The original TurtleBot came with an [ASUS “Netbook”](http://netbooksspecs.blogspot.com/2012/01/asus-1215n-pu27-bk-specs.html?m=1) with an Atom N525 dual-core 1.8GHz CPU. While this works, I think it should be considered the absolute minimum for a usable laptop for ArloBot.
* [HP EliteBook 2760p from Ebay](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=HP+EliteBook+2760p&rt=nc&LH_BIN=1)     $250
     * This is what I bought. Obviously buying a laptop on Ebay is a crap shoot. Fortunately if it is beat up, or the keyboard or touch pad are broken that is ok.  

If you have an old laptop, or can borrow one, that is the best way to get started. Once you figure out what you want, then keep an eye on Amazon and/or Ebay for one you can buy.  
Remember that it is easy to dual boot Ubuntu with Windows, so you can always use a laptop that has to perform other duties to also run on the robot.

## USB Controlled Relay - 100% OPTIONAL
* [SainSmart USB Eight Channel Relay Board](http://www.amazon.com/SainSmart-Eight-Channel-Relay-Automation/dp/B0093Y89DE/)
     * This isn't required, and with the new DHB-10 motor controller it is even less important. However, it is built into my code and you can use it for doing nifty things on your robot later.
     * There is also a 4 port version that is smaller and a little cheaper. I haven't tried it, and the code will have to be modified to work with it, but I can help you with that and then we can make it automatic for future users.
