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
![side 1](https://lh3.googleusercontent.com/AyWr5IO8HQc7tjAS4q-j6wSO1ue6tWdraZEntqlDCqwwveaW4CBVERfrLfmaLMWdfheCHmGEHHRl7MhatjPjLv81bP6ekcFoeakWuzHWn6bzQ9r9VSmTA6F28Qtv2Ha_q0hAUlpd-_i2p4-bGsibLTxlDIIrcEQe0QRQZy1HRD4Pw3U08U2R98JInGakFgpwp6Lt7UTvilQhIT1C-agUX2zj1gXHskCHqEEITmTDfJVYPSg7nwiwVYCcakZTP8EhLOREmc2KRNH7_M28i6T9yXjcR-8ro5616fdPOb1FvKX3bVyFCl5xqcqVazrdDhKppDREpgrgYDPF11goBrZrPvWGkL7QPky71EiAFrUl2xJhruoiGxlM2rOWXbkWgho9I-oDAPtisMeXsPrvWPypWck8rHEkiC6_1U1xQpqFc62avHXiklkCUbOxGgPRAAHnQFTkUa9yUf5ISY9JzUbdiAdYvY3mg2FyaWjgRvYFfCP_Cu7DwhhiAiSK_fE06XVs87EkKAmzlSStM8O_ap4DSfAAbhIECy-9ASA1CnwjuqV5pyp8VuaDn45GOef_DgOraKJyNNRkSLqttHkusvCwLPxpHInR-BLFPKXOmvQcLP_W9iliC8SbJ7y3WxJXmMDU64piy6oHlmakh0MKRt9Z7XaAi_Gr-cPz=w514-h386-no)
![Side One](https://lh3.googleusercontent.com/VtnsjRAAdTQ-5V_V0YJY_WcLX7fKNICRVQ6cBpKlPGbnwKrS_jJR7tUuSzlXEQg9LI576paj8zKqClywNWLU9LO-L9_PzsWe32DYnoPh2-vNnTpdYzWQ7SXIjPuYDTKgfIiqM-1JBcHVUt47FQZCjCEvqX06E6FgNMlAXryhoHkhgf7Qt-et_RZHV-Rj6IWhio4wWip0EQEZkir7Ryp-1aD0yhhCZr46kYy0CskVsqijwVglFoxFSx-G64GZCs3rQ6RZ0lImWLBQFtszmBPofMcNCpE3xohS-1pmsDbRNyrSSgMlL82tKU0zBxRS91gnPhDypgA9ZMq94kQpURy_gQGSHltUdMUGDdwPdvJNLT5ULINaparwX-rjMEmtHOljyeJsnAvNbvvPxr23RkiyoXgCabRUxVFz2FCPirqjxERHV8C24k4WJmDxe8wJ1FezigiIugCONw8jhJTUDlbrd5IBAWf8duzBPOwgbvVe7-kA03a2FuN9avLGis_-pYhhpyWMCNxpUHDM6GsqZ2QL9ddZHQC-VBoR9aMZFFiz9lGSPueDWerly2J140GvumBfxKKb5GVUV9PTtM9ClM0Qa9t7Ru0kfBADyz_7EeP49L5zH06Fe9CQNM8b059vg6W-2x2s0O1SybdYkPVLnxtNKq9IOsUQqiUo=w514-h386-no)

### Wifi Circuit for switching Garage Door