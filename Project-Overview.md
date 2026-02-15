# Overview

My final project is a smart door system. It leverages the BeagleBone Black running a custom Embedded Linux OS. The system consists of 3 pieces of hardware - a servo to open/close the "door", a magnetic switch to detect if the door is opened or closed, and a numpad which is used to enter the pin code required to make the "door" open.

Here is a rough schematic I drew up using kicad. The schematic shows a pocketbeagle as the MCU since I was unable find a diagram for the BeagleBone Black. However, it shows the basic idea of how things are expected to be connected. Pin numbers in this schematic do not correlate to the actual pins to be used on the BeagleBone. However, the functionality of those pins does. The magnetic switch and keypad will connect to the GPIO pins, while the servo will connect to a PWM pin. The keypad pins will be pulled up through the BeagleBones built in resistors (in software), while the contactor will be pulled up physically through a 10k ohm resistor.

<img width="1280" height="900" alt="image" src="https://github.com/user-attachments/assets/eb7268ba-fea1-4e07-8ca9-ddc62d7bd371" />


Below is also a basic flowchart of how things might work

```mermaid
---
title: Expected System Flowchart
---
graph TD
    %% System Initialization
    Start((Power On)) --> Init[System Initialization]
    Init --> HW[Configure PWM, GPIO & Keypad]
    HW --> Ready[Wait for Event]

    %% Event Loop
    Ready --> Keypress{Key Pressed?}
    Ready --> DoorChange{Door State Change?}

    %% Keypad Logic
    Keypress --> KeyType{Is Key #?}
    KeyType -- No --> AddBuffer[Append to Code Buffer]
    AddBuffer --> Ready
    KeyType -- Yes --> Verify{Matches Secret Code?}

    %% Verification & Actuation
    Verify -- No --> Error[Signal Error / Reset Buffer]
    Error --> Ready
    Verify -- Yes --> ReedCheck{Is Door Closed?}
    ReedCheck -- No --> Alert[Notify: Door Already Open]
    Alert --> Ready
    ReedCheck -- Yes --> Unlock[Actuate Servo: UNLOCK]
    Unlock --> Timer[Wait X Seconds]
    Timer --> Lock[Actuate Servo: LOCK]
    Lock --> Reset[Reset Code Buffer]
    Reset --> Ready

    %% Security Monitoring
    DoorChange --> Log[Log Event / Update Status]
    Log --> Ready

	style Ready fill:#bbf,stroke:#333,stroke-width:2px,color:#000000
	style Error fill:#fbb,stroke:#333,stroke-width:2px,color:#000000
	style Unlock fill:#bfb,stroke:#333,stroke-width:2px,color:#000000
	style Start fill:#f9f,stroke:#333,stroke-width:2px,color:#000000
```

# Target Build System

I am planning to use BuildRoot to generate an appropriate image that targets the BeagleBone Black.

# Hardware Platform

1x BeagleBone Black
1x Adafruit 3x4 membrane keypad
1x SG09 micro servo
1x Adafruit Magnetic contact switch

# Open Source Projects Used


# Previously Discussed Content

I plan to use epoll and read/write operations to get/set data to the components. Additionally, I plan to use a similar service start up pattern as aesd socket server to configure my service on buildroot.

# New Content

I will have to learn how to interact with GPIO and how to configure the pins to have certain functionality through either sysfs or an available GPIO library.

In the course, we discussed but never implemented epoll, so I will be using that.

# Shared Material


# Source Code Organization

TODO: Modify the content below:

Buildroot Repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-kevrocks67]

Application code will be hosted in a repository at [https://github.com/kevrocks67/final-project-assignment-aesd-kevrocks67]

# Group Overview

This project will be completed individually

## Team project members:

Kevin Diaz

# Schedule Page

[Sprint Board](https://github.com/users/kevrocks67/projects/4)