# IoT Crop Storage Monitoring System

An ESP32-based IoT crop storage monitoring system that monitors temperature and humidity, allows crop selection, controls a fan, displays status on an LCD, updates a Blynk dashboard, and sends phone alerts when storage conditions become unsafe.

## Project Overview

This project was developed through problem-based learning.

The problem was:

**How can we monitor crop storage conditions and protect crops from unsafe temperature and humidity?**

To solve this, I built an IoT system using an ESP32. The system allows a user to select a crop profile. Each crop has its own safe temperature and humidity limits.

When the storage condition is safe, the system displays **SAFE**.

When the condition becomes unsafe, the system:

- Turns on the fan
- Sounds the buzzer
- Blinks the LED
- Shows ALERT on the LCD
- Updates the Blynk dashboard
- Sends a phone notification

## Features

- Temperature and humidity monitoring
- Crop profile selection using push buttons
- LCD display output
- Automatic fan control using a relay
- Buzzer and LED alert system
- Blynk dashboard integration
- Phone notification when conditions become unsafe
- Object-Oriented Programming structure
- PlatformIO and VS Code setup

## Crop Profiles

The system supports the following crop profiles:

| Crop | Max Temperature | Max Humidity |
|---|---:|---:|
| Maize | 27°C | 70% |
| Cassava | 25°C | 65% |
| Coffee | 24°C | 60% |
| Beans | 25°C | 65% |
| Sorghum | 28°C | 68% |

## Components Used

- ESP32 Dev Module
- DHT11 Temperature and Humidity Sensor
- 16x2 I2C LCD Display
- Relay Module
- DC Motor/Fan
- Buzzer
- LED
- Push Buttons
- Breadboards
- Jumper Wires
- Blynk IoT Platform

## Pin Configuration

| Component | ESP32 Pin |
|---|---|
| LCD SDA | GPIO21 |
| LCD SCL | GPIO22 |
| DHT11 Data | GPIO4 |
| Relay Signal | GPIO26 |
| Buzzer | GPIO5 |
| LED | GPIO23 |
| Select Button | GPIO18 |
| Confirm Button | GPIO19 |
| Back Button | GPIO27 |

## Blynk Datastreams

| Virtual Pin | Purpose |
|---|---|
| V0 | Temperature |
| V1 | Humidity |
| V2 | Crop |
| V3 | Fan Status |
| V4 | Condition |
| V5 | System Status |

## Blynk Event

The phone notification event code used in this project is:

```text
unsafe_storage
