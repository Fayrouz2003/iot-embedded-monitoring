# iot-embedded-monitoring
Embedded IoT system for real-time environmental monitoring using ESP32 and DHT11 sensors. The system collects temperature and humidity data and transmits them to the cloud, with mobile notification alerts triggered when critical thresholds are exceeded.
# Embedded IoT System Implementation for Environmental Monitoring

## Overview

This project is an embedded IoT prototype developed remotely during an initiation internship. The system was designed and tested in a local environment to demonstrate real-time temperature monitoring and alert generation.

## Hardware Components

* ESP32 microcontroller
* DHT11 temperature and humidity sensor

## Software Technologies

* Embedded programming in C/C++ for ESP32 firmware development
* Firebase Realtime Database for cloud data storage and synchronization
* Java-based Android application for real-time data visualization and notifications

## System Architecture

The system follows a simple IoT data flow:

1. The ESP32 microcontroller acquires temperature and humidity data from the DHT11 sensor.
2. The firmware performs a basic comparison between the measured temperature and a predefined threshold value.

   * If the temperature exceeds the threshold, an alert condition is generated.
3. Sensor measurements are transmitted to Firebase Realtime Database.
4. The mobile application retrieves the data from the cloud and displays it in real time while triggering a notification when the threshold is exceeded.

## Testing Environment

* The system was tested locally in a personal environment using a prototype setup.

## Features

* Real-time environmental data acquisition
* Threshold-based alert detection
* Cloud data synchronization
* Mobile notification system

