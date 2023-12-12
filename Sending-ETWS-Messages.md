# Sending Messages through Browser API Access
5GM serves SwaggerUI at http://<5GM IP>:4000/doc/

You can trigger an ETWS message at POST /warning_messages. 

Click on "Try it out", adjust the "message" parameter to your liking, and click "Execute":

**You will have to manually increase the serial_number each time you wish to send a new message.**

<img src="https://github.com/bitstem/5GM/assets/1220339/688fdc6a-3067-401c-a94c-44768991e45c" width="450">

# Sending UCS-2 Coded Messages

5GM exposes the data_coding parameter in the RestAPI, which lets you set the coding format according to  23.038 - 5. CBS Data Coding Scheme. This is passed on transparently in the SIB12s.

UCS-2 message text can be sent to the API in Base64 coding in the message_base64 field. If message_base64 is present, the contents of message are ignored.

Example Input:
* Data Coding 0100 1000 (uncompressed, no msg class | UCS2) = 0x48 = 72
* Message text 示例字符串 -> UCS2 coded 793A 4F8B 5B57 7B26 4E32 -> Base64 coded  eTpPi1tXeyZOMg==

Parameters to send:
```
{
  "message_identifier": 4355,
  "serial_number": 12309,
  "repetitions": 0,
  "data_coding": 72,
  "message": "",
  "message_base64": "eTpPi1tXeyZOMg=="
}
```

# Building a Big Red Button

To build one of these...

<img src="https://github.com/bitstem/5GM/assets/1220339/3b477f1c-0c16-46c9-9f8f-8145df346156" width="450">

... you need:
- KEYESTUDIO W5500 Arduino board with Ethernet, or a standard Arduino with Ethernet shield
- 100 mm red Arcade button. I used this one: https://www.amazon.de/gp/product/B0771MK1TD/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1
- Standard red 5mm LED + 68Ω current limiting resistor
- weak (10k or 100k) pullup resistor

The button comes with an LED for 12V. I replaced this with a standard red LED and a resistor calculated for 3.3V supply voltage. 
The LED cathode is connected directly to GND on the Arduino, and the anode to pin ~9 through the 68 ohm resistor.

One contact of the microswitch is connected both to Arduino pin 0 and to +3V3 through a 10k pullup, the other contact to GND.

Schematics:
![unnamed](https://github.com/bitstem/5GM/assets/1220339/fe551c2d-fa17-4c8a-be2e-5707a9077264)

The Arduino source code is available at https://github.com/bitstem/emergency-cube

* Download Arduino IDE: https://www.arduino.cc/en/software
* Open Library Manager and install:
  * Ethernet 2.0.2
  * ArduinoHttpClient 0.5.0
  * ArduinoJson 6.21.3
  * ButtonDebounce 1.0.1
* `IPAddress ip(192, 168, 2, 40);` is the static IP of the Arduino board. Adjust as required.
* `char serverAddress[] = "192.168.2.10";` is the IP of 5GM.  Adjust as required.
* The parameters of the REST call to 5GM can be set just like in the Swagger UI. You can also use message_base64 as described above.
  The Arduino program starts with a random serial number and increases it automatically.
```
    msg["message_identifier"] = 4355;
    msg["serial_number"] = msg_serial++;
    msg["repetitions"] = 0;
    msg["message"] = "5G-MAG RT Emergency Warning Demo says: Do not press this button again.";
```

