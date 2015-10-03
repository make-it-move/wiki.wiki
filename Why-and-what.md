# Why and what are we doing this?

This is a one-hour video about a MIT Media Lab talk about machines that make. Genereally, a CNC milling machine can do lots of stuff, but needs a lot of engineering, since it needs to cover a broad spectrum. However, small machines with a single purpose do not necessarliy need the same amount of engineering, and thus you can be quicker in producing a final product:

[**Making machines that make - Nadya Peek**](http://media.ccc.de/browse/congress/2013/30C3_-_5587_-_en_-_saal_1_-_201312291130_-_making_machines_that_make_-_nadya_peek.html#video) (approx. 45min geek-talk)

## So who is doing this?

1. Project RepRap: This is a community about making machines, that are able to replicate themselves. There are lots of design of 3D printers freely available. One example I want to point out is the [FoldaRap](http://reprap.org/wiki/FoldaRap), a 3D printer that you can fold. At the point of this writing, since the first design, in January 2013, there are already 263 copies (see [Hall of Builds](http://reprap.org/wiki/FoldaRap_Hall-of-Builds))

2. All the makers in the big wide world. all people who you use Arduino, would potentially also buy some motors just for fun.

# Why?

If you ask, why would you buy some kinematics, that make your life easy when trying to move them with a keystroke, let me ask you: Why do you use an Arduino (for example)?
If you dont know, please look at the [Arduino Introduction](https://www.arduino.cc/en/Guide/Introduction). Basically you will find out, that before Arduino, programming a microcontroller was pretty hard. You need to think about your circuits, fuses, resistors, voltages and all that kind of stuff. Pretty heavy, if you only want to blink some leds, and have a little actuator.
If you need more information, look for [google](http://www.wired.com/2010/07/hardware-hobbyists-arduino/) on [why](http://makezine.com/2011/02/10/why-the-arduino-won-and-why-its-here-to-stay/) [arduino](http://www.varesano.net/blog/fabio/what%20arduino%20why%20we%20choose%20it%20what%20can%20we%20do%20it)
* http://www.wired.com/2010/07/hardware-hobbyists-arduino/
* http://makezine.com/2011/02/10/why-the-arduino-won-and-why-its-here-to-stay/
* http://www.varesano.net/blog/fabio/what%20arduino%20why%20we%20choose%20it%20what%20can%20we%20do%20it

A quote frome makezine: 
> Why Arduino is Here to Stay: The barrier to entry isn’t a monetary one, it’s a philosophical one. This requires boldness and getting out of committee-think. A chip company needs to show off chips — they don’t care about Mac support, or writing tons of software, libraries, and IDEs. Chip companies are (historically) the ones who usually make the platforms. We’ll see some of the big players flood the market with subsidized hardware to beat the $30 price point of the Arduino, but that doesn’t matter if the Arduino support and quality stay high.

> Why else is it here to stay? The community. How can you get 100,000+ people to jump ship? You can’t. To get close, you’ll need to develop something just like the Arduino, support its shields and accessories, and write a lot of code (something chip companies hate to do.) Great software for multiple systems, lots of libraries, drivers that work, simple, low cost, and open source. And you know what? I think that’s what the Arduino team really wants. They’re techno-hippies — they want to see other platforms with the same ideals — that’s the game they’re actually playing. And I think it’s what we all want, whether it’s called an Arduino or not.

> If you want to beat them, you’ll need to take a leap and become them. The best solution for users is what really already won, and it’s here to stay. Long live King Arduino!

## How many?

An interview from [David Cuartielles, Co-founder from Arduino, 2013](http://medea.mah.se/2013/04/arduino-faq/): 
> [...] How many users are there?

> Arduino has registered over 700,000 official boards, but we have estimated that there is at least one derivative or clone board per every official one (read The Power of the Copy of the Copy). Our server statistics seem to indicate so. [...] 

Also, the numbers on the makezine.com indicate, that starting in 2005 Arduino sold at least 100.000 boards in the first 3 years. The community is at least the same number. That means it is a heavily growing market, because in 2013, 5 years later, it sold another 600.000, while the market was growing by the double amount, if you count the copy-boards. That means 1.400.000 'arduino' boards total (2013).

# Inspiration

* Google: [arduino stepper motor linear (pictures)](https://www.google.de/search?q=arduino+stepper+motor+linear&tbm=isch&tbo=u&source=univ&sa=X&ved=0CCUQsARqFQoTCNeVoP-Xn8gCFYQHLAodDQ4NVA&biw=1394&bih=783)
* Youtube: Home Made precision robotic arm (2x rotary): https://www.youtube.com/watch?v=ninoFHccRcM
* Youtube: 2D Plotters: https://www.youtube.com/watch?v=gTH3VjvCfpA
* http://www.makingthingsmove.com/ - apparently a random collection of moving stuff

# Stores and existing solutions:

* http://www.robotis.com/xe/dynamixel_en
* https://nodna.de/
* http://zoobotics.de/projekte/
* http://tinkerbots.com/de/steuerung

# Technology for high-level programming

* http://node-ardx.org/
* https://tessel.io/ - program your embedded hardware directly in high-level JavaScript
* https://tessel.io/docs/hardwareAPI#uart-serial
* https://github.com/rwaldron/johnny-five - Johnny-Five is a JavaScript library that lets you control robotics hardware, very much like ROS (imho)

# Arduino-stuff

* http://playground.arduino.cc/Main/SimilarBoards - list of compatible hardware or similar boards

# Electronic

* A collection of the most common electronic parts: http://node-ardx.org/electronics-primer

# 3D printer / milling

* http://www.cnczone.com/forums/diy-cnc-router-table-machines/ - all information you need for your own CNC machine
* http://www.instructables.com/id/How-to-Make-a-Three-Axis-CNC-Machine-Cheaply-and-/
* ... many many more, see reprap, etc.