# Project and Scenario Description
The project requires the users to construct and integrate a network of bluetooth devices to measure the air quality and to act as a weather station. This would be done through the use of 3 nodes, each having the capability to measure the air quality. The task will be using 2 Thingy52 and 1 SEN54 to detect the air quality. It will involve integrating the systems together to get valueable data on the current weather conditions and will be displayed on a web dashboard viewer for ease of access.

# at least 5 Key Performance Indicators- how is the ’success’ of the project measured?

## 1. Mesh Network Connectivity: 
This KPI measures the successful establishment and maintenance of Bluetooth Mesh connections between the air quality monitoring stations and the base node. It ensures that all stations are interconnected and capable of transmitting data within the network.

## 2. Data Transmission Reliability: 
This KPI assesses the reliability of data transmission within the network, measuring factors such as packet loss rate and data latency. It ensures that air quality and weather data collected by the sensors are accurately transmitted to the base node without significant delays or data loss.

## 3. Real-time Data Visualization: 
This KPI evaluates the responsiveness and accuracy of the web dashboard viewer in displaying real-time air quality and weather data collected from the monitoring stations. It measures the time taken for updated data to be reflected on the dashboard, providing stakeholders with timely information for decision-making.

## 4. Node Health Monitoring: 
This KPI focuses on monitoring the health and status of individual monitoring nodes within the network. It tracks parameters such as battery levels, sensor functionality, and connectivity status to ensure that all nodes are operational and contributing to the data collection process.

## 5. User Engagement and Feedback: 
This KPI assesses the level of engagement and satisfaction of users with the web dashboard viewer. It includes metrics such as user interactions, feedback submissions, and feature requests, providing insights into user preferences and areas for improvement in the dashboard interface and functionality.


# System Overview (Hardware Architecture- block diagram of the system, Top-level flowchart of software implementation (mote and PC).
![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/d20457f5-c5a4-430f-978d-6bcd8f9ea94e)

![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/1d011f0c-e406-49da-b9e2-ed57f79aa15c)

![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/a08afa4f-40db-4522-a11c-6fc32be44ad9)


# Sensor Integration- What sensors are used? What type of data is required? How are the sensors integrated?
The pair of thingy52 will use their air quality sensors (CCS811) to detect and then relay the information onto the base node (nrf52840dk_nrf52840) via bluetooth advertising.
The SEN54 will be equiped with its own VOC sensors to transmit the data to the base node through a uart connection.

# Wireless Network Communication or IoT protocols/Web dashboards- e.g. What is the network topology or IoT protocols used? What protocols are used and how?, What sort of data rate is required? You must also include a message protocol diagram.

![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/a04a2857-4961-463d-91f0-b3f72256d314)

![image](https://github.com/Mnguyen4000/CSSE4011-Vulcan-Yellow/assets/98261443/7f756d80-c86a-4cec-9512-b40ccbb3085e)

# Algorithms schemes used- e.g. Machine learning approaches


# DIKW Pyramid abstraction. Provide a scenario in which your system can operate. Consider what DIKW Pyramid layers that your system can contribute to.

## Data:
The data that will be extract from the project will be the immediate air quality of the vicinity. It will measure the CO2 levels and volatile organic compounds.

## Information:
Volatile organic compounds are man-made chemicals such as Formaldehyde, which forms in the atmosphere by heating plastics, or Methylen chloride which is present in paint removers, and other flame retardant chemicals. By detecting the atmosphere's VOC levels, we will be able to evaluate if the atmosphere is at a safe level.

Carbon Dioxide is molecule which traps heats in our atmosphere, and is therefore an important green house gas but can also aid global warming. The effects of Carbon Dioxide poisoning are also deadly if exposed in close proximity to it for too long. This would include having headaches, drowsiness and eventual death if the subject does not remove themself from the vicinity.

## Knowledge:



## Wisdom:

By acquiring the information of the air quality, we can determine if atmosphere is at a safe level soley through technological means instead of sampling the air and testing it through chemicals. It will allow us to get an almost instantanous value in which we can access at a safe remote distance. For example this could help in environments such as mines, where they could keep a constant reading to let the workers know if the levels reach a dangerous level. Another example could be in more pollutant cities where they take data periodically and compare it with previous data to keep a constant track of the pollution levels.