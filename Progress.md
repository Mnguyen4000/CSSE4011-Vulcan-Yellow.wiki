List the current progress made in the project (must be kept up to date, as the project progresses).

# Time synchronisation data fusion algorithm prototype (Date: 28/04/2024)
![timesync code](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/167829376/606787ba-9a79-4816-b277-6af4ea59781e)

# Thingy52 Bluetooth Packets Signals (Date: 28/04/2024)

The code for the data structuring for the ibeacon bluetooth packets, it first sends the type of information and from which device (ranging between 1 and 2). Then it follows up with the sensor's data.
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/e799587b-9fa8-4805-9c37-d785abebe8c6)


The data of the first packet of the ibeacon protocol is "VOC1"
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/547dcfc8-2b28-47a5-adef-2e039e5b2900)

The data of the second packet of the ibeacon protocol is "0001"
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/4ef8577d-d655-4b06-939f-122d03fd8041)

Therefore, the thingy52 is transmitting the data correctly.

# Base Node Receiving Code (Date: 28/04/2024)
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/ae518cd6-c132-4b57-ac5c-2c0a680b149f)

After adding a printk statement, we can see that the nrf52840dk board does receive and decipher the thingy52 bluetooth code fine.
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/3cac16c0-dd0a-42ca-9d66-b91923b9426b)

# Mobile nodes receive other mobile node information and relaying it (Date: 01/05/2024)
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/769a0553-8878-4a86-9ea7-814daafbbe74)
The format was swapped from iBeacon to EddyStone to allow for more information to be conveyed through a single packet.
* In this case, the information being conveyed is THINGY2, V, 2, 0002. 
* Meaning that the device that the info is coming from is the THINGY52 (device 2)
* The 'V' corresponds to the type of data being in the packet, in this case is the TVOC.
* The '2' corresponds to the device which the information belongs to (in this case would be THINGY52 (device 2).
* And the last 4 characters would be the data, in this case, 0002 ppm for the TVOC.

![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/817225c7-b1bd-4490-9b0d-4a7d477f4d9c)
This is an example where the THINGY52 (device 2) is relaying the info for THINGY52 (device 1)
* In this case, the information being conveyed is THINGY2, V, 1, 0234. 
* Meaning that the device that the info is coming from is the THINGY52 (device 2)
* The 'V' corresponds to the type of data being in the packet, in this case is the TVOC.
* The '1' corresponds to the device which the information belongs to (in this case would be THINGY52 (device 1).
* And the last 4 characters would be the data, in this case, 0234 ppm for the TVOC.

# Base Node JSON decoding and time synchronisation completed (Date: 06/05/2024)
Able to receive sensor data from NRF, process and synchronise clocks for each sensor.
![json py](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/167829376/913cedf6-5be7-4069-8996-86a18c21234d)

# Database working (Date: 07/05/2024)
Can upload json data to local database via flask.

![database](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/167829376/237c51a0-8353-4ad1-8a89-c1c7e4725bd5)

# Dashboard viewer complete (Date: 10/05/2024)
Sensor dashboard viewer with live updates complete
![dashboard](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/167829376/4f72f373-ef1d-4fd8-bb86-598fdda11d3a)

# JSON Formatting outputting correctly and all sensors are transmitting (Date: 16/05/2024)
All the sensors transmit onto the base node correctly with calibration offset to get more accurate readings from the THINGY52 and the SEN54 is transmitting correctly.
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/ea14a024-5bff-4f5f-bf32-e3ac98592752)
