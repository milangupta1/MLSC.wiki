
Layouts consist of the following key elements :
- [Blocks](#blocks)
- [Occupancy Detectors](#occupancy-detectors)
- [Signals](#signals)
- [Turnouts or Switches](#turnouts-or-switches)
- [Lighting](#lighting)
- [DCC Control](#dcc-control)
- [Train Control Software (optional)](#train-control-software--optional-)

***

## Blocks
- Blocks are sections of tracks that are connected to other blocks or turnouts. A block always has 2 ends. A train can enter or exit from either end. 
- Blocks are associated with two signals (A & B) that show the occupant of the block whether it is safe to proceed from the A or B end. 
- Blocks are associated one-to-one with an occupancy detector that controls the state of the signals for the block. 

***

## Occupancy Detectors
Occupancy detectors are available in two types 
- Optical/proximity sensor based<p>
There are a number of magnetic or IR (optical) sensors available. The upside of using optical/proximity based sensors is that you do not need to mess with the power wiring to the track (electrically isolated blocks). The downside is that these detectors depend on the train position, so, not suitable for longer blocks. 
- **Current sensing** [BD20](https://ncedcc.zendesk.com/hc/en-us/articles/201254549-BD20-Block-Detector)<p>
The current sensing block detectors require each block to be supplied by its own "isolated" power feed. Whilst the whole layout can be powered via a common power-supply, a power distribution strip is typically used to feed each block with a block-current-sensor wired in-line to each block power feed.
Critically, the rails for each block need to be electrically isolated using insulating type rail joiners. This can be done on the +ve of the rail only with the other rail remaining GND/Common.<p>
Block detectors also require a "control" board that interface/integrate them into DCC controllers and/or software. Examples of these control boards are the NCE [AIU01](https://www.ncedcc.com/online-store/AIU01-Auxiliary-Input-Unit-p38322145) or the Digitrax [BDL168](https://www.digitrax.com/static/apps/products/detection-signaling/bdl168/documents/BDL168.pdf)

***

## Signals
Aspect signals are available with 1-4 heads in ground mounted or mast mounted varieties. Also, aspect signals may be dual-facing. BLMA (now owned by Atlas) makes some of the finest prototypical signals (although pricey). 
Automatic Block Signalling (ABS) is a common signaling scheme used in the UK and North America. 
#### Links
[BLMA (now owned by Atlas)](https://shop.atlasrr.com/c-1103-ho-signal-system.aspx)

***

## Turnouts or Switches
Switches or Turnouts allow trains to switch between two tracks (2-way switch). <p>
There are a number of variants available (3 way, double crossover etc.), however, the basic building block is a 2-way switch. In other words, a 3-way switch can be logically seen as 2 consecutive 2-way switches. <p>
Switches or Turnouts can be either manually or electrically controlled. The electrical control is achieved using a switch or turnout machine (motor) available from a number of manufacturers (PECO, Tortoise, Kato etc.). There are basically two types - twin-coil or switch motors. [A good article.](https://www.thesprucecrafts.com/model-train-switches-2382606) <p>
Switches are controlled by controllers that enables integration with either DCC control systems and/or software. Some examples - [NCE Switch8](https://www.ncedcc.com/online-store/Switch8-Mk2-accessory-decoder-controls-8-Tortoise-switch-machines-p38322141)
#### Links
- [Atlas](https://shop.atlasrr.com/c-497-h930.aspx)
- [PECO](https://peco-uk.com)
- [Kato](https://www.katousa.com/index.html) [Unitrak](https://www.katousa.com/HO/unitrack.html#)
- [Tortoise](http://www.circuitron.com/index_files/Tortoise.htm)
- [Walthers Servo Controlled](https://www.walthers.com/products/walthers-control-system)

***

## Lighting

#### Links
[Miniatronics]
[Miller Engineering](https://www.google.com/search?q=miller+engineering+billboard+signs&tbm=isch&ved=2ahUKEwjhh47cxMbtAhVKnnIEHeseBbUQ2-cCegQIABAA&oq=miller+engineering+billboard+signs&gs_lcp=CgNpbWcQA1CapwJY3b4CYM3BAmgAcAB4AIABO4gBvweSAQIxOZgBAKABAaoBC2d3cy13aXotaW1nwAEB&sclient=img&ei=jbfTX6GNAcq8ytMP672UqAs&bih=1062&biw=1402)

***

## DCC Control
DCC or Digital Command & Control revolutionized the world of model railroading a decade ago. NMRA or National Model Railroad Association govern the standards associated with DCC. 

DCC basically operates by overlaying a "protocol" over AC power (typically 12-16V) supplying the track/layout. Each train has a "decoder" that rectifiers the power for the train motor as well as separates the "protocol packets" or "instructions". 

Popular Manufacturers
- [NCE (North Coast Engineering)](https://ncedcc.com)
- [Digitrax](https://www.digitrax.com)
- MRC
- Lenz

#### Links
- [Beginners Guide - NMRA.org](https://www.nmra.org/beginners-guide-command-control-and-dcc)
- [Wikipedia](https://en.wikipedia.org/wiki/Digital_Command_Control)
- [Tony's Trains](https://tonystrains.com/news/tonys-off-the-cuff-dcc-comparison)
- [Mixing Digitrax LocoNet & NCE DCC](https://sites.google.com/site/markgurries/home/nce-info/nce-boosters/nce-digitrax-notes/nce-trains-loconet-signals)

***

## Train Control Software (optional)
- TrainController [Friewald Software](https://www.freiwald.com/pages/index.html)