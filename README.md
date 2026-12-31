# Wireless-Smart-Water-Motor-Automation
Wireless Smart Water Motor Automation System

Using Dual ESP32 and ESP-NOW Communication

Project Overview

This project is a wireless smart water motor automation system developed to automate overhead water tank filling and prevent water overflow.

It uses two ESP32 DevKit V1 microcontrollers that communicate through ESP-NOW wireless technology without requiring a Wi-Fi router or internet connection.

Problem Statement

Traditional water motors are operated manually. This can cause water overflow, unnecessary electricity consumption and difficulties in monitoring overhead tanks.

Objectives

Automate water pump ON/OFF operation.
Monitor overhead tank water levels.
Reduce water wastage due to overflow.
Eliminate long sensor wires using wireless communication.
Provide real-time tank and motor status.
Hardware Components

2 × ESP32 DevKit V1
2 × ZP4510 Magnetic Float Switches
5V Optocoupler Relay Module
2N2222A NPN Transistor
0.96-inch I2C OLED Display
Active Piezo Buzzer
Submersible DC Water Pump
Technologies Used

Embedded C / C++
Arduino IDE
ESP-NOW Wireless Communication
OLED Display Interface
GitHub
Working Principle

The system consists of two independent units:

Tank Unit (Transmitter)
The first ESP32 monitors the overhead tank water level using two magnetic float switches. It sends the water-level information wirelessly using ESP-NOW.

Pump Unit (Receiver)
The second ESP32 receives the water-level information and controls the water pump through a relay module.

The OLED display shows tank status and pump operation. The buzzer provides audio alerts.

Key Features

Wireless communication without a Wi-Fi router.
Automatic water pump control.
Two-level water monitoring.
Real-time OLED status display.
Buzzer-based notifications.
Fail-safe pump shutdown during communication loss.
Applications

Residential buildings
Apartments
College campuses
Hostels
Agricultural water storage systems
Future Enhancements

Solar-powered transmitter unit.
Ultrasonic water-level monitoring.
Pump dry-run protection.
Mobile dashboard integration.
Water consumption monitoring.
Conclusion

The Wireless Smart Water Motor Automation System provides an automated approach to water tank management.

It helps reduce water overflow, manual operation and unnecessary water wastage through wireless communication and intelligent pump control.

Project Team

Team Nexus Squad

Project Category

Embedded Systems | IoT | Wireless Communication | Smart Home Automation | Water Conservation
