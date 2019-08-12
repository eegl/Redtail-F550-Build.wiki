# Components

Getting all the parts to build the Redtail drone was a bit tricky, especially in Europe.
I've sourced the following the components:
* DJI F550 ARF kit - this includes the motors, ESCs, propellers. I'd suggest getting better propellers though. I got this from a local shop, some online retailers are selling it though.
* Flight controller and accessories: these are available from Holybro. Getting all the stuff that's in the Redtail wiki is tricky though, since they use the [Pixfalcon](https://shop.holybro.com/pixfalcon_p1021.html) controller and the accessories from [Pixhawk Mini](https://shop.holybro.com/pixhawk-mini_p1078.html). They are shipping from China. The Pixhawk mini in itself is not really suitable for this project. I had to modify the source code of PX4 and compile it to make it work. As an alternative, with all the experience I got through making this work, I'd rather buy a [Pixhawk Cube](https://drones.altigator.com/the-cube-here-2-combo-black-standard-carrier-board-p-42440.html?zenid=tj0re4nr8le73glr6vg9dne101).
* I got [this](https://drones.altigator.com/4500mah-4s-lipo-35c-p-41537.html?zenid=tj0re4nr8le73glr6vg9dne101) 4500mAh - 4S LiPo - 35C battery. They also sell good quality chargers.
* I added [this](https://hobbyking.com/en_us/turnigy-multistar-twin-output-5-10-amp-6-50v-sbec-for-lipoly.html) SBEC for safety. It is not in the Redtail build wiki, but it's safer to use this to power the Jetson TX2, instead of connecting it directly to the batteries.
