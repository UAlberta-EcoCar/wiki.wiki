= Introduction =
The goal of this page is to document basic design guide lines and tips that we have developed over the years. It should serve as a useful document for new members of the team to learn PCB design. It will also help with keeping all our boards consistent (same general components and connections, etc) and reduce the number of different parts we use. For example, it will prevent us from using different resistor sizes on each board for no apparent reason.

= Resources =
https://learn.sparkfun.com/tutorials/tags/eagle

= Design Guide Lines =
== Ground Plain ==
== Decoupling Caps ==
=== Power Inputs to Board ===
Put one 10 uF ceramic capacitor and one 100 uF electrolytic capacitor beside each power input to the board.
(insert schematic)
=== Beside ICs / MCUs ===
Place a 1 uF ceramic capacitor and a 0.1 uF capacitor directly beside the power inputs to any ICs or micro-controllers.
== Choosing Capacitor Voltage Rating ==
It is a good idea to choose a capacitor that is rated for at least twice the voltage you are using. For more information read [https://www.sparkfun.com/news/1271 this.]
== Traces ==
=== Positioning Traces ===
45 degree angles, strategies for keeping routing neat... round vias look nicer.
=== Calculating Trace Width ===
In general, it is best practice to keep traces as wide as possible. However, you can determine the minimum required trace width using this calculator (insert link here)
== Some Common Circuits ==
This will be a collection of circuits that can be copied and pasted into your design.


= Standardized Components =
Eagle libraries for these parts can be found [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries here.]
== Resistors ==
90 % of the resistors used on our boards can be almost identical.
=== Package Sizes ===
What has seemed to work best is to use 0603 resistors with the [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/Resistor.lbr 0805 eagle parts.] The 0603 size does not take up much space on PCBs but is still large enough to solder by hand. The extra pad space given by the 0805 part makes hand soldering much easier than 0603 part.

=== Resistance Values ===
The number of resistors lying around can be greatly reduced by using the same values for common purposes across all boards.
==== Powering an LED ====
[[File:led_resistors.png]] <br>
Use a 1k ohm resistor for limiting the current to an LED if it is powered by 5V. 1k should also be good for 3.3V but if you want the LED to be very bright, go with 100 ohms. 1k ohm should also be good when using 12 V (need to chSck this).

==== Pull Up / Pull Down Resistors ====
In general, use 10k ohm resistors for pull down resistors. 1k ohm can also be used but they increase the power consumption of the board.
==== MOSFET Gate ====
The resistors placed on a MOSFET gate depend on what switching characteristics you want it to have. The following are standard values commonly used when using a MOSFET as a switch.
===== N-MOS =====
(insert circuit diagram)
10k pull down, 100 gate current limit
===== P-MOS =====
(insert circuit diagram)
10k pull up, 100 gate current limit

== Capacitors ==
=== Package Sizes ===
=== Decent Manufactures ===
{| class="wikitable"
|-
! Good
! Ok
! Avoid like the Plague
|-
| Nichicon
| Cornell Dubilier
| G-Luxon
|-
| Rubycon
| Illinois Capacitor
| Teapo
|-
| Panasonic
| Kemet
| CapXon
|-
| United/Nippon Chemi-con
| Vishay
| Su'scon
|-
| ELNA
| EPCOS
| Elite
|-
| 
| Wurth
| Lelon
|-
| 
| 
| Letec
|-
| 
| 
| Jun Fu
|-
| 
| 
| Fuhjyyu
|-
| 
| 
| Evercon
|-
| 
| 
| Taicon
|-
| 
| 
| SamXon
|-
| 
| 
| OST
|-
| 
| 
| Toshin Kogyo
|-
| 
| 
| Jamicon
|-
| 
| 
| Everyone Else
|}

==== Decoupling Caps: 100 uF Electrolytic Caps ====
Package sizes of electrolytic caps are not standard at all. To keep things the same, I'm going to specify a standard component here.(Michael: if you don't like this cap feel free to change it)
{| class="wikitable"
|-
! Brand
! Digikey Number
! Eagle Part
! Voltage Rating
|-
| Panasonic
| [https://www.digikey.ca/product-detail/en/panasonic-electronic-components/EEU-FR1H101/P14454-ND/2433588 P14454-ND ]
| [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/100uF_Cap.lbr link]
| 50 V
|}

== Light Emitting Diodes ==
Surface mount LEDs smaller than [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/led.lbr 1206] are hard to solder.

== MOSFETS ==
=== Driving Coils / Relays ===
==== High Side Switch ====
==== Low Side Switch ====
The following part is recommended for switching loads <= 1 A with a 5 or 3.3V micro-controller.
{| class="wikitable"
|-
! Manufacturer Number
! Digikey Number
! Package
! Max Voltage
|-
| DMN3023L-7
| [https://www.digikey.ca/product-detail/en/diodes-incorporated/DMN3023L-7/DMN3023L-7DICT-ND/5453155 DMN3023L-7DICT-ND]
| SOT-23 ([https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/n-mos%20switch.lbr Eagle lbr]) 
| 20 V
|}

=== Crazy High Power ===

== TVS Diodes ==
I read this [https://www.microsemi.com/document-portal/doc_view/14650-how-to-select-a-transient-voltage-suppressor document] when selecting these components. I also chose parts that are easy to solder.
{| class="wikitable"
|-
! Type
! Digikey Number
! Eagle Part
! Note
|-
| 3.3vV
| [https://www.digikey.ca/product-detail/en/bourns-inc/CD143A-SR3.3/CD143A-SR3.3CT-ND/1630598 CD143A-SR3.3CT-ND ]
| 
| This protects the power rails as well as 2 signals.
|-
| 5 V
| [https://www.digikey.ca/product-detail/en/comchip-technology/CPDT-5V0-HF/641-1198-1-ND/1559159 641-1198-1-ND ]
|
| Is actually 2 diodes.
|-
| 12 V
| [https://www.digikey.ca/product-detail/en/vishay-semiconductor-diodes-division/P6KE15A-E3-54/P6KE15A-E3-54GICT-ND/2880346 P6KE15A-E3/54GICT-ND ]
|
| Will NOT work with 12 V lead acid batteries, etc as breakdown voltage is only 12.8 V.
|}

== Connectors ==
=== PCB Power ===
We use RJ 11 (6P6C) connectors for routing power directly to boards. 
{| class="wikitable"
|-
! Manufacturer Number
! Digikey Number
! Eagle Part
|-
| 5555140-6 
| [https://www.digikey.com/product-detail/en/te-connectivity-amp-connectors/5555140-6/A119660-ND/4898448 A119660-ND]
| [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/5555140-6%20RJ11.lbr link]
|}
The following is the standard pin-out for the team. (Note: Ryan previously messed up the eagle part :) This has been fixed as of May 9 2017 and the pin-out has changed from 2016. Be careful using older boards)

== Fuse Holders ==
These are the smallest fuses I could find on Digikey.
{| class="wikitable"
|-
! Manufacturer Number
! Digikey Number
! Eagle Part
! Fuse Size
|-
| 65600001009 
| [https://www.digikey.ca/product-detail/en/littelfuse-inc/65600001009/WK6245-ND/653441 WK6245-ND]
| [https://github.com/UAlberta-EcoCar/Standard-Eagle-Libraries/blob/master/GlassFuseHolder.lbr link] 
| 5 mm x 20 mm
|}
