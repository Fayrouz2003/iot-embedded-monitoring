# Embedded IoT System Implementation for Environmental Monitoring

## Overview
This project is an embedded IoT prototype developed remotely during an initiation internship. The system was designed and tested in a local environment to demonstrate real-time temperature monitoring and alert generation.

## Hardware Components
- ESP32 microcontroller  
- DHT11 temperature and humidity sensor  

## Software Technologies
- Embedded programming in C/C++ for ESP32 firmware development  
- Firebase Realtime Database for cloud data storage and synchronization  
- Android mobile application development using Java  

## System Architecture
The system follows a simple IoT data flow:

1. The ESP32 microcontroller acquires temperature and humidity data from the DHT11 sensor.  
2. The firmware performs a basic comparison against a predefined threshold value.  
3. If the temperature exceeds the threshold, an alert condition is generated.  
4. Sensor measurements are transmitted to Firebase Realtime Database.  
5. The mobile application retrieves the data from the cloud and displays it in real time.

## Testing Environment
- The system was tested locally in a personal environment using a prototype setup.

## Features
- Real-time environmental data acquisition  
- Threshold-based alert detection  
- Cloud data synchronization  
- Mobile notification system  
