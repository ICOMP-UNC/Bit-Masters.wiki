## State Machine

The state machine represents the system's behavior and its various transitions between states. It is defined as follows:

``` mermaid
stateDiagram-v2

    [*] --> MonitorEnvironment : Start Monitoring
    MonitorEnvironment --> MotionDetected : Motion Sensor Triggered
    %% MotionDetected --> Alarm : Nearby Threat Detected
    MotionDetected --> GateClosed : Close Gate
    
    MonitorEnvironment --> FireDetected : Fire Sensor Triggered
    %% FireDetected --> Alarm : Fire Detected Inside
    FireDetected --> GateOpened : Open Gate

    [*] --> ManualMode : Manual Override Activated
    ManualMode --> GateOpened : Panic button pressed
    ManualMode --> GateClosed : Panic button released

    MonitorEnvironment --> GateClosed : Temp < 24°C, Close Gate
    
    MonitorEnvironment --> FanOn : Temperature > 27°
    FanOn --> IncreaseFanSpeed : Temperature raises
    FanOn --> DecreaseFanSpeed : Temperature decreases
    FanOn --> FanOff : Temperature < 27°
    
    [*] --> BatteryCheck : Check Battery Level
    BatteryCheck --> LedSteadyOn : Battery level full
    BatteryCheck --> LedBlinkSlow : Battery level medium
    BatteryCheck --> LedBlinkFast : Battery level low
```

## Block diagram
The design is modular and organized into separate components, as shown in the following block diagram:

```mermaid
flowchart TD
    Main["Main"]
    GeneralConfiguration["General Configuration"]
    SystemResponse["System Response"]
    AlarmNotification["Alarm and Notification"]

    Main --> GeneralConfiguration
    Main --> SystemResponse
    Main --> AlarmNotification
```