# PetFeeder
## - Project Idea
![alt text](https://raw.githubusercontent.com/marwanH1998/PetFeeder/main/pictures/WhatsApp%20Image%202021-11-17%20at%206.51.38%20PM.jpeg)
The automaic pet feeder, feeding your pet has never been easier!
An automated pet feeder for people who are outside the house for long periods of time and need help feeding their pet.
Will be integrated with Telegram to send notificattions to the owner for water levels and food supply.
Water will be refilled when empty and food will be dispensed at set times of the day.
## - Features
- Telegram Notifications to refill water and food tanks.
- Automated Water Refill.
- Automated Food Refill.
- Set Times for dispensing food automatically
## - Hardware Requirements
- STM32  (Used for all the logic/sensors/actuators with free RTOS and interrupts)
- ESP32  (Used as a wifi modile, to communicate between stm32 and telegram)
- Jumper Wires 
- 6V Battery
- Servo Motor (to open and close the food tank)
- Weight Sensor (to weight the amount of food and amount of water in the plates)
- Ultrasonic Sensor (to measure the available food and water in the tank)
- Water Valve Control (to control water flow)
- Real Time Clock Module (to open the servo motor at specific times)
- HX711 ADC (needed for signal amplification for the load cells (weight)
- 12V Relay (used as a switch for the water valve control)

## - Software Requirements

- Keil uVision
- Stm32CubeMX
- TeraTerm
- Arduino IDE
- Telegram

## Stm32cube configurations:
![alt text](https://raw.githubusercontent.com/marwanH1998/PetFeeder/main/pictures/WhatsApp%20Image%202021-12-03%20at%205.28.52%20PM.jpeg)

## - More hardware details

***

-STM32
    We did not buy this MCU, it was already provided by the course lab. we used this MCU as shown in the system design below.

***

-ESP32
    We did buy thi
s MCU from [Link to buy](https://ram-e-shop.com/product/kit-esp32-esp32s/). we used only its TX2 and RX2 to communicate with the STM32, and then send from it to telegram. For telegram, we used this library [library link](https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot)




## - System Design 1
![alt text](https://raw.githubusercontent.com/marwanH1998/PetFeeder/main/pictures/Untitled%20Diagram.jpg)

## - System Design 2
![alt text](https://raw.githubusercontent.com/marwanH1998/PetFeeder/main/pictures/Embedded.drawio.png)

## - Connections 1
![alt text](https://raw.githubusercontent.com/marwanH1998/PetFeeder/main/pictures/connection_1.jpeg)

## - Demo 
Demo 1 [Link](https://drive.google.com/file/d/1ngfxHc1YyZAuZVRz9Wq4pAjel6HeNgwg/view?usp=sharing)
