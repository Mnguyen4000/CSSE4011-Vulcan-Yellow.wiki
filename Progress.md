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

