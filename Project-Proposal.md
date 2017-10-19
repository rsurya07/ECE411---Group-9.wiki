TITLE: Automatic Temperature Control System Requirements 
TEAM 9: Dai Ho, Dawit Amare, Erik Fox, Surya Ravikumar
VERSION: 1.0
DATE: Oct 18, 2017

Summary

In every home and apartment there is a system in place for regulating temperature.  Unfortunately, these systems have many inefficiencies and nuisances. The largest problems are with energy use and with comfort. Our project seeks to solve these problems by creating a smarter device. Our controls will change/maintain room temperature depending on outdoor and indoor temperatures. One temperature sensor will record the outdoor temperature, while another temperature sensor, placed in the room, will record indoor temperature. The microcontroller will then turn on the fan or heater depending on the input data to change temperature accordingly (include maintaining a constant temperature).

Marketing Requirements

1. User should be able to know the indoor and outdoor temperatures easily.

2. User input will override system temperature control.

3. Device has to easily interface with home power.

4. Temperature control has to stay within “comfortable” region.  The comfortable region is  adjustable based on outdoor reading. If it is cold outside then the comfortable temperature will be higher than if it is warm outside.

5. System needs to be upgradable.

6. System should be affordable.

7. System will be safe for home users.

Engineering Requirements

Performance:

-The system and user should be able to determine the indoor and outdoor temperatures within at least +-  3 degrees
Marketing Requirement: 1, 4

-The system should autonomously adjust temperature within at least one minutes of a change in temperature.
Marketing Requirement: 4

-The system should adjust temperature immediately to a user input.
Marketing Requirement: 2


Functionality

-The system will convert ambient temperature of the indoors and outdoors to a digital readout of temperature.
Marketing Requirement: 1

-The system should be able to interchange sensors, allowing for more accurate temperature measurements.
Marketing Requirement: 5

-Users will be able to bypass the system temperature setting within the range of 50 degrees and 80 degrees.
Marketing Requirement: 2

-The controller should be able to be plugged into a standard power outlet.
Marketing Requirement: 3

-The system will automatically increase the indoor ambient temperature if the sensor reading falls at least 3 degrees below the comfortable temperature and reduce the temperature if the sensor reading is 3 degrees above the comfortable temperature. 
Marketing Requirement: 4

-The system should have two settings. One Automatic setting, where the controller determines the temperature, and the user setting, where the user can set an exact temperature. 
Marketing Requirement: 2


Economics

-Cost for developing the system should not exceed $200.
Marketing Requirements: 6


Health and Safety

-The controller will maintain a safe, non-combustible, temperature when the environmental temperature is between minus 40 degrees and 105 degrees.  
Marketing Requirements: 7


Legal

-We will operate under GPL Version 2 Open Source License.

-An intellectual property search will be conducted to ensure that there is no infringement on prior patents.


Maintainability

-System software should be able to be updated
Marketing Requirements: 5


Manufacturability

-The system must be manufactured on a circuit board with dimensions of no greater than 900 cm^2 and no less than 9 cm ^ 2.

-The system will be manufactured by using a two layer printed circuit board technology.

-The design shall incorporate only components that are available on the internet.


Operational

-The system should be able to operate in the temperature range of -40 degrees and 105 degrees.


Usability

-User of the system should be able to learn functionality within 5 minutes. 

