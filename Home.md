# Garage Door Opener Using Raspberry Pi Zero W

### Parts
* Raspberry Pi Zero W  $5 [Microcetner](https://www.microcenter.com/product/486575/raspberry-pi-zero-w)  
* 3V Relay 10 for $6 [ebay](https://www.ebay.com/itm/Mini-3V-DC-10A-High-Current-SONGLE-Power-Relay-5-PINS-SRD-3VDC-SL-C-PCB-Type/232997532979?hash=item363fbc3533:m:maj0QmuTwzxPiXn7h_uSPpQ) (Just need a relay that will actuate using 3V-5V DC)  
  * You can probably find more for cheaper or you could make things easier and go with a [relay components](https://www.ebay.com/sch/181693/i.html?_from=R40&_nkw=relay&LH_TitleDesc=0&Number%2520of%2520Pins=5%252DPin)
* If you don't use a replay component then you will need a transistor.
  * [NPN Transistor](https://www.ebay.com/itm/50-x-2N3904-NPN-Transistor-USA-SELLER-Free-Shipping/223348377084?epid=1401502903&hash=item340099c5fc:g:mWEAAOSwBahVT8uv) 50 for $3
* I used a 4ohm resistor instead of directly shorting the wires.
  * Just find some bulk deal that has some low ohm resistors. 600pcs $5.45 [ebay](https://www.ebay.com/itm/600pcs-1-4W-1-30-Values-Metal-Film-Resistor-Resistance-Assortment-Kit-Set/153282430445?epid=22002644390&hash=item23b05845ed%3Ag%3A4d4AAOSw-RFcd0PH&LH_BIN=1)

### Garage Door Circuit
With  my garage door I only had to short the B and W wires (labeled B and W on the circuit board).  
I think the light works off a voltage divide but I didn't add that to my circuit. 
![side 1](https://github.com/scirelli/garageDoorOpener/blob/master/resources/gd1.jpg)
![Side One](https://github.com/scirelli/garageDoorOpener/blob/master/resources/gd2.jpg)

### Wifi Circuit for switching Garage Door