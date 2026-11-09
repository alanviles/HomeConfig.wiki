Esp32 to control Mitsubishi Heat Pump (MSZ-AP35VGD2)

## Useful References:

[ESPHome CN105 Page](https://esphome.io/components/climate/mitsubishi_cn105/)

MSZ-AP35VGD2 Discussion:
https://github.com/echavet/MitsubishiCN105ESPHome/discussions/254

echavet Mitsubishi CN105 ESPHome:
https://github.com/echavet/MitsubishiCN105ESPHome


## Guide

I purchased [m5stamp Pico diy kit](https://shop.m5stack.com/products/m5stamp-pico-diy-kit) and pre-made [5-pin cable](https://www.aliexpress.com/item/1005002904897793.html).

My cable colours were as folows but you should check and use the pin numbers.

<table>
<tr> 
 <td> Pin 
 <td> Colour
 <td> CN105 Function
 <td> PICO Pin
<tr>
 <td> 1
 <td> Blue
 <td> +12V
 <td> No Connect
<tr>
 <td> 2
 <td> Green
 <td> Ground
 <td> GND (Ground) (G)
<tr>
 <td> 3
 <td> Yellow
 <td> +5V
 <td> 5V
<tr>
 <td> 4
 <td> Black
 <td> Tx
 <td> 32
<tr>
 <td> 5
 <td> Red
 <td> Rx
 <td> 33
</table>

I soldered the male pins to GND, 5V, 32, 33 and female pins to 3V3, G1, G3, EN, G0, and GND.
When trying to flash with the included USB to serial no LED's lit and there was no voltage across the output pins, so I used a different usb to serial adapter.
 
<img width="2646" alt="656891491-7667ede8-5334-4b73-88d5-ccecc7df2651" src="https://github.com/user-attachments/assets/a3699e92-001a-488a-8ed5-51ba5ca623b7" />



I connected  the following pins:

<table>
<tr>
 <td> USB to serial PIN
 <td> PICO Pin
<tr>
 <td> GND
 <td> GND
<tr>
 <td> CTS
 <td> No Connect
<tr>
 <td> 5V
 <td> 5V
<tr>
 <td> TXD
 <td> G3 (RXD)
<tr>
 <td> RXD
 <td> G1 (TXD)
<tr>
 <td> DTR
 <td> No Connect
</table>
On the Pico make sure to short G0 to GND to enable boot mode so that you can upload ESP Home binary.

With ESP Home flashed I disconnected the usb to serial adapter and connected the CN105 Cable, removing the plastic pin separator so that the connector DuPont pins could securely connect. Then I covered the Pico in electrical tape (I didn't have large enough heat shrink) and the connector in heat shrink.
<img width="3024" alt="656891581-555d1351-3528-4969-981a-a3b1629864ec" src="https://github.com/user-attachments/assets/5c457d69-e5b8-4d9a-8c4a-222967f3f30b" />


<img width="3024" alt="656891612-24250245-5254-4350-82af-c5375ce3ec4f" src="https://github.com/user-attachments/assets/b55e455e-52d9-40db-bde1-512da82e1408" />



To install I turned off the breaker for the heat pump and removed the front cover of MSZ-AP35VGD2.

<img width="4032" alt="IMG_5820" src="https://github.com/user-attachments/assets/42681461-a18f-4369-9b5b-dd043b081c97" />
There are 5 screws to remove with a PH2 bit, the bottom two are covered with a screw cover. DO NOT remove the screw with the red X it contains the mains power and does not need to be removed to access the CN105 connector. 

Once the font plastic cover is removed the control board has a screw securing the cover. After removing the screw the control board cover can be removed by pushing the cover to the right to release a latch and then pulling.
<img width="3024" alt="IMG_5817" src="https://github.com/user-attachments/assets/ca1b5fe0-4c27-40d7-813a-6aa00c6b5543" />
The Pico and adapter can be installed:
<img width="3024" alt="IMG_5818 2" src="https://github.com/user-attachments/assets/474dc80e-d1d3-4f31-b682-a4031bcda00b" />

My YAML config can be found at: 
[https://github.com/alanviles/HomeConfig/blob/main/esphome/hallway-heat-pump.yaml](https://github.com/alanviles/HomeConfig/blob/main/esphome/hallway-heat-pump.yaml)
