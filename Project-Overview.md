# Overview

My final project is a smart door system. It leverages the BeagleBone Black running a custom Embedded Linux OS. The system consists of 3 pieces of hardware - a servo to open/close the "door", a magnetic switch to detect if the door is opened or closed, and a numpad which is used to enter the pin code required to make the "door" open.

Here is a rough schematic I drew up using kicad. The schematic shows a pocketbeagle as the MCU since I was unable find a diagram for the BeagleBone Black. However, it shows the basic idea of how things are expected to be connected. Pin numbers in this schematic do not correlate to the actual pins to be used on the BeagleBone. However, the functionality of those pins does. The magnetic switch and keypad will connect to the GPIO pins, while the servo will connect to a PWM pin. The keypad pins will be pulled up through the BeagleBones built in resistors (in software), while the contactor will be pulled up physically through a 10k ohm resistor.

<img width="1280" height="900" alt="image" src="https://github.com/user-attachments/assets/eb7268ba-fea1-4e07-8ca9-ddc62d7bd371" />


Component | Header Pin | Function | Mode | Logic/Notes
-- | -- | -- | -- | --
Servo PWM | P9_14 | ehrpwm1a | MUX_MODE6 | Output to Signal Wire
Door Sensor | P9_12 | gpio1_28 | MUX_MODE7 | Active Low, 20ms Debounce
Keypad Row 0 | P8_11 | gpio1_13 | MUX_MODE7 | Input Pull-up
Keypad Row 1 | P8_12 | gpio1_12 | MUX_MODE7 | Input Pull-up
Keypad Row 2 | P8_15 | gpio1_15 | MUX_MODE7 | Input Pull-up
Keypad Row 3 | P8_16 | gpio1_14 | MUX_MODE7 | Input Pull-up
Keypad Col 0 | P9_23 | gpio1_17 | MUX_MODE7 | Output
Keypad Col 1 | P9_25 | gpio3_21 | MUX_MODE7 | Output
Keypad Col 2 | P9_27 | gpio3_19 | MUX_MODE7 | Output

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

To enable this hardware, the am335x-boneblack.dts was modified to disable the HDMI framer and define the new input/output nodes.
Key Snippets

    HDMI Disable: Removed #include "am335x-boneblack-hdmi.dtsi" and set nxp_hdmi_bonelt_pins to status = "disabled".

    Keypad Node: Uses the gpio-matrix-keypad compatible driver with a custom linux,keymap.

    Door Sensor: Configured as a gpio-keys device on gpio1 28 with linux,code = <256> (mapped to BTN_0).

    PWM Node: &ehrpwm1 enabled and linked to servo_pwm_pins.

## State Machine

```mermaid
---
title: Mealy State Machine
---
stateDiagram-v2
    direction LR

    state "LOCKED (PWM 90)" as LOCKED
    state "UNLOCKED (PWM 0)" as UNLOCKED
    state "ALARM (Siren/LED)" as ALARM

    [*] --> LOCKED

    %% LOCKED Transitions
    LOCKED --> UNLOCKED : [Code Match & Door Closed] / Actuate Unlock
    LOCKED --> LOCKED : [Code Match & Door Open] / Notify "Close Door"
    LOCKED --> LOCKED : [Code Wrong & Attempts < Max] / Inc Counter
    LOCKED --> ALARM : [Code Wrong & Attempts >= Max] / Trigger Alarm
    LOCKED --> ALARM : Door Opens [Forced] / Trigger Alarm

    %% UNLOCKED Transitions
    UNLOCKED --> LOCKED : Timer Expired [Door Closed] / Actuate Lock
    UNLOCKED --> UNLOCKED : Timer Expired [Door Open] / Restart Timer

    %% ALARM Transitions
    ALARM --> LOCKED : [Code Match] / Silence & Reset Attempts
```

Table: State Transition Table
Current State | Event | Condition | Action | Next State
-- | -- | -- | -- | --
LOCKED | # (Submit) | Code Match AND Door Closed | Actuate Servo (Unlock) | UNLOCKED
LOCKED | # (Submit) | Code Match AND Door Open | Notify: "Close door to lock" | LOCKED
LOCKED | # (Submit) | Code Mismatch AND Attempts $\le$ Max | Increment Attempt Counter | LOCKED
LOCKED | # (Submit) | Code Mismatch AND Attempts $\ge$ Max | TRIGGER ALARM | ALARM
LOCKED | Door Opens | None | TRIGGER ALARM | ALARM
UNLOCKED | Timer Expired | Door Closed | Actuate Servo (Lock) | LOCKED
UNLOCKED | Timer Expired | Door Open | Restart Timer (Wait) | UNLOCKED
ALARM | # (Submit) | Code Match | Silence Alarm & Reset Attempts | LOCKED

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