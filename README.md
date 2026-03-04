# Embedded IoT System Implementation for Environmental Monitoring

## Overview
This project is an embedded IoT prototype developed during an initiation internship. The system was designed to monitor environmental conditions in real time by measuring temperature and humidity levels using embedded hardware and cloud connectivity.

## System Objective
The main goal of this project is to provide a simple prototype for continuous environmental supervision, enabling early detection of abnormal temperature conditions through a mobile alert mechanism.

## Hardware Components
- ESP32 microcontroller with integrated Wi-Fi capability  
- DHT11 temperature and humidity sensor  

## Software Technologies
- Embedded firmware development in C/C++  
- Firebase Realtime Database for cloud data synchronization  
- Android application development using Java and Firebase SDK  

## System Architecture
The system follows a basic IoT pipeline:

1. Data acquisition from the DHT11 sensor via ESP32 GPIO interface.  
2. Local evaluation of temperature measurements against a predefined threshold.  
3. Transmission of sensor data to cloud storage.  
4. Real-time data visualization on an Android mobile application.  
5. Generation of notification alerts when temperature exceeds the critical limit.

## Testing Environment
The prototype was tested in a local personal environment.

## Limitations
- The project represents an educational prototype rather than an industrial deployment.  
- The system was implemented for demonstration purposes during the internship period.

## Keywords
ESP32, DHT11, IoT, Embedded System, Firebase, Android, Real-time Monitoring
