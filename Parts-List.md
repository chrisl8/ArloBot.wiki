# Minimum build ~$1,000
I estimate that the absolute minimum cost is going to be $1,000. Here I have included the minimum parts list with prices where I can.  
This is the minimum cheapest build that will function. Upgrades and improvements will be on the next page.
I will include links where I can find them to possible sources, although some small items I obtained locally from [Radio Shack](http://comingsoon.radioshack.com/store-locator) and/or [Ace Hardware](http://www.acehardware.com/mystore/storeLocator.jsp).

## [Arlo Robotic Platform System from Parallax](https://www.parallax.com/product/arlo-robotic-platform-system)
The majority of the robot I use is just an [Arlo Robotic Platform](https://www.parallax.com/product/arlo-robotic-platform-system) from [Parallax](https://www.parallax.com/). Unfortunately [Parallax](https://www.parallax.com/) does not yet sell a complete kit, so I will list he parts here for you. Everything here is also listed in the [Arlo Robotic Platform System](https://www.parallax.com/product/arlo-robotic-platform-system) page.
* [Arlo Robot Base Kit (28960)](https://www.parallax.com/product/28960)     $39.00
* [Caster Wheel Kit Rev. B (28961)](http://www.parallax.com/product/28961) **x 2**     $98.00 total (**You MUST have 2 of these!**)
* [Motor Mount & Wheel Kit – Molded Plastic (28963) (20 lb. payload capacity)](http://www.parallax.com/product/28963)     $199.00 
     * There is also an upgraded Aluminum wheel kit with a higher payload capacity.
* [Arlo Robot Top Deck Kit (28965)](http://www.parallax.com/product/28965)     $49.00
* [Arlo Power Distribution Board (28996)](http://www.parallax.com/product/28996)     $99.99
* [Arlo Battery Charger (700-00240)](https://www.parallax.com/product/700-00240)     $44.99
     * **OR** [Battery Tender Junior 12V] (http://www.amazon.com/gp/product/B000CITK8S/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)     $27
     * **NOTE: IF you get the Battery Tender you will need a 2.5mm ID 5.5mm OD plug to connect it to the Arlo Power Distribution Board.**
* [Propeller Activity Board (32910)](http://www.parallax.com/product/32910)     $49.99
* [HB-25 Motor Controller (29144)](http://www.parallax.com/product/29144) **x 2**     $99.98 total (**You MUST have 2 of these!**)
* [HB-25 Mounting Bracket (725-29144)](http://www.parallax.com/product/725-29144) **x 2**     $9.98 total (**You MUST have 2 of these!**)
* [PING))) Ultrasonic Sensor + Protector Stand](https://www.parallax.com/product/910-28015b)     $39.99
     * NOTE: You really do need a PING sensor. The robot with only the 3D sensor will:
          * Run into objects within 40cm of the robot
          * Run into glass and mirrors
     * You can add more of these later, but one is enough to get started.

## Batteries
* [PS-1290 12 Volt 9 Amp Hour Rechargeable SLA Battery](http://www.amazon.com/Power-Sonic-PS-1290-Rechargeable-Battery-Terminals/dp/B002L6R130/ref=pd_bxgy_23_img_y)     $25
     * Or install two! The Arlo Platform is designed to accept one or two. Two will give you twice the run time for your 12 volt devices, although this will not make your laptop run longer.
          * [PS-1290 12 Volt 9 Amp Hour Rechargeable SLA Battery – PACK OF 2](http://www.amazon.com/gp/product/B008BLS14W/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1)     $44
     * Or you can use a 1270 if you want to save money. The 1290 is the same size & weight as the 1270, but with 9 Amp Hours instead of 7.

## 3D Sensor
ROS needs a "LIDAR" or "Laser Scanner", but they are expensive, so the TurtleBot, and our robot, uses a 3D camera sensor instead. This can be either an XBox 360 Kinect or an Asus XTION PRO LIVE/B/U Depth Sensor  
**NOTE: The XBox ONE sensor will not work.**  
**NOTE: The Asus MUST be the "LIVE" version!**  
I suggest looking on Ebay for a Kinect sensor.
* [Kinect 360 Sensor on Ebay](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=kinect+360&rt=nc&LH_BIN=1)     $40 (guess)
     * You will need a splitter for power if the sensor you get does not include one:
* [Xbox 360 Kinect AC Adapter/ Power Supply](http://www.amazon.com/gp/product/B004IXRXGY/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1)     $11
     * You can cut the AC adapter off of this and wire it to 12 volts.

**OR**

* [Asus XTION PRO LIVE/B/U USB 2.0 and USB 3.0 RGB and Depth Sensor](http://www.newegg.com/Product/Product.aspx?Item=N82E16826785030)     $169.99
     * The main benefits of the Asus over the Kinect are:
          * Smaller
          * Runs off of USB power
     * These are **not** out of production yet, but they are out of stock often. Just keep checking back.
     * Or I could be wrong, but as of the time I wrote this, they were still showing up in stock regularly on NewEgg, you just have to keep checking back.

## Laptop Computer     $200 to $300
ROS Runs on Ubuntu on a PC. It doesn't work on Android or Raspberry Pi. Maybe someday, but right now that is not going to accomplish the task.  
The TurtleBot comes with an [ASUS “Netbook”](http://netbooksspecs.blogspot.com/2012/01/asus-1215n-pu27-bk-specs.html?m=1) with an Atom N525 dual-core 1.8GHz CPU. While this works, I think it should be considered the absolute minimum for a usable laptop for ArloBot.
* [HP EliteBook 2760p from Ebay](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=HP+EliteBook+2760p&rt=nc&LH_BIN=1)     $250
     * This is what I bought. Obviously buying a laptop on Ebay is a crap shoot. Fortunately if it is beat up, or the keyboard or touch pad are broken that is ok.  

If you have an old laptop, or can borrow one, that is the best way to get started. Once you figure out what you want, then keep an eye on Amazon and/or Ebay for one you can buy.  
Remember that it is easy to dual boot Ubuntu with Windows, so you can always use a laptop that has to perform other duties to also run on the laptop.

## Wire and Connectors
* Wire from batteries to Arlo Power Distribution Board for 10 Amp 12V power.
* Wire from Arlo Power Distribution Board to HB-25 Motor Controllers for 10 Amp 12V power.
     * The screw terminals on the Arlo Power Distribution Board are designed for 14-30 AWG wire, so consider 14 AWG as an upper limit. 16 AWG may be more manageable. While a lot of amperage may be used, most runs will be less than two feet, which means gauge is not a big issue. I used wire I already had from other projects.
* Wire from Arlo Power Distribution Board to Activity Board for 6.5V power.
     * This can be small wire such as used on a battery holder or wall charger
* Wire from Activity Board to HB-25 Motor Controllers for control signals
     * This can be tiny wire such as used on the PING sensor, it is only signals
* Ring terminals x 4
     * You will need ring terminals to connect wire to the HB-25 screw posts. I’m not sure on the exact size here. I used some I already had on hand.
* Female blade terminal x 4
     * For the two 1290 (or 1270/1280) batteries, you will need female blade terminals to connect wires to the batteries.
     * You can also buy batteries with other connectors. So be sure to have terminals that match those on your batteries.
* [2.1 mm center-positive barrel plug](https://www.parallax.com/product/753-00007)
     * This is required to connect from the Arlo Power Distribution Board to the Activity Board.
     * I just cut the cord off of a battery holder from Parallax.

## Resistors
* 2 Resistors for Activity Board for HB-25 Motor Controller control pins
* 1 Resistor for Activity Board for the PING Sensor pin.
     * According to the [PING part of the Propeller C tutorial](http://learn.parallax.com/propeller-c-simple-devices/sense-distance-ping) you need a 2 k-ohm [pull-up resistor](https://learn.sparkfun.com/tutorials/pull-up-resistors) between the signal wire and the Propeller pin for each PING sensor.
     * Other tutorials list different resistor values for the same PING sensors and even some forums claim that the PING has the needed resistor built in. I’m not sure, I just know I used what was specified in the tutorial I noted.

## Screws
* 8 (or more) #6-32 x 1/2” Socket Cap Screws
     * ![Socket Cap Screws](http://i0.wp.com/ekpyroticfrood.net/wp-content/uploads/2014/10/screws.jpg?resize=300%2C112)
     * I got these at my local [Ace Hardware](http://www.acehardware.com/mystore/storeLocator.jsp) store. Note that "big box" home improvement stores don't seem to have these.
     * 4 to attach Activity Board to Arlo Robot Base Kit deck
          * NOTE: The Activity Board’s holes are not large enough for these screws, BUT if you use smaller screws they just slip into the holes in the Arlo Deck without threading. So I used a small drill bit and drill to enlarge the mounting holes in the Activity Board.
          * When mounting the Activity Board I suggest 
     * 4 (2 each) to attach HB-25 Mounting Brackets to Arlo Robot Base Kit deck
     * You will doubtless find other uses for these screws that work so well with the pre-drilled holes in the Arlo deck, so get a bunch of them.
* Nylon Spacers - I also suggest getting some short plastic/nylon spacers to put under the Activity Board, so that you can gently tighten the screws without pressing the board against the deck.

## USB Controlled Relay
* [SainSmart USB Eight Channel Relay Board](http://www.amazon.com/SainSmart-Eight-Channel-Relay-Automation/dp/B0093Y89DE/)
     * This isn't required, but its use is built into my code and it will make your life so much easier. Without it you will be fussing with turning the robot's motors on and off at just the right time. With it the motor startup will be automatic and you can bring up the robot remotely.
     * There is also a 4 port version that is smaller and a little cheaper. I haven't tried it, and the code will have to be modified to work with it, but I can help you with that and then we can make it automatic for future users.