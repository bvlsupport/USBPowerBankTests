# <div align="center"> USB Battery Pack Low-Power Load Retention Test </div>
**Author:** Biraj Shrestha 
**Date:** 2026-05-28  

During EEG recording sessions using the LiveAmp (+ STE) system, intermittent power loss and device disconnects were observed when powered from certain USB battery packs.

Initial investigation suggested that some consumer USB power banks automatically disable their output under low-current load conditions in order to conserve battery life. Since the LiveAmp + STE system may enter low-power or idle operating states between recordings, this behavior can result in unintended shutdown of external battery packs.

To better characterize this behavior, a comparative evaluation of several USB battery packs, as listed below, was performed using a representative low-power USB load device designed to simulate the operational characteristics of the LiveAmp + STE system.

| Manufacturer | Model | Capacity | Picture|
|:---|:---|:---|:---:|
|Skullcandy | Fat Stash| 10000mAh| <img src="static/Skullcandy_Fatstash.png" width="100"> |
|Belkin | F7U021 | 15000mAh| <img src="static/Belkin_F7U021.png" width="100"> |
|Voltaic Systems | V50| 13400mAh| <img src="static/VoltaicSystems_V50.png" width="100"> |

<div style="page-break-after: always;"></div>

## Objective
The purpose of this test was to evaluate the behavior of several USB battery packs when powering a low-current USB device over an extended period. Specifically, the test focused on identifying the automatic shutdown behavior commonly implemented in portable USB power banks when the load current falls below a minimum threshold.

An additional objective was to compare the performance of the Voltaic Systems V50 battery pack, which includes an “Always On” feature, against conventional consumer USB power banks.

## Test Configuration

### Test Device
<img src="static/TestDevice.png" width="300">
<p><em>Figure 1: Low-power USB-powered test device.</em></p>


Current draw sufficiently low to potentially trigger automatic shutdown mechanisms in some battery packs.
- 0.025A - 0.08A when Active
- <0.001A when Idle

This test configuration simulates the expected operating conditions of the LiveAmp + STE.

<div style="page-break-after: always;"></div>

### Test Method
Each battery pack was connected to the Test Device and monitored over time to determine whether output power remained active. Observations were recorded at predefined time intervals.

A test was considered:
- <span style="color:green">PASSED</span>, if the Test Device remained powered and operational.
- <span style="color:red">FAILED</span>, if the battery pack automatically shut off power output.


## Test Results
| Battery Pack | Result | Maximum Verified Runtime | Shutdown Behavior | Notes |
|:----|:---:|---:|:---|:---|
| Belkin | <span style="color:red">FAILED</span> | 4 min | Auto shutdown before 16 min | Intermittent low-load support |
| Skullcandy | <span style="color:red">FAILED</span> | 23 sec | Immediate low-load shutdown | Unsuitable for low-power devices |
| Voltaic V50 | <span style="color:green">PASSED</span> | >52 min | No shutdown observed | "Always On" feature successful |

## Observations
- ### Belkin USB Power Bank
    The Belkin unit successfully maintained output power for short-duration operation but automatically shut down during longer-duration testing. This behavior suggests the device implements low-load detection with a timeout period between approximately 4 and 16 minutes.

- ### Skullcandy USB Power Bank
    The Skullcandy battery pack shut down after approximately 23 seconds under low-load conditions. This indicates an aggressive power-saving implementation and poor suitability for ultra-low-current applications.

- ### Voltaic Systems V50
    The Voltaic Systems V50 demonstrated continuous operation throughout all test intervals without interruption. The integrated “Always On” functionality appears effective in preventing automatic shutdown under low-current load conditions.

<div style="page-break-after: always;"></div>

## Conclusion

The test results demonstrate significant differences in low-power load handling among commercially available USB battery packs.

Some general consumer targeted battery packs, such as the Belkin and Skullcandy units, employ automatic shutdown logic intended to conserve battery life and are primarily optimized for charging consumer electronics such as phones and tablets. For sustained operation of low powered devices, these battery packs are unsuitable for long duration applications.

In contrast, the Voltaic Systems V50 maintained uninterrupted power delivery for the duration of testing and appears well suited for our use case, and other low-current USB-powered applications requiring extended uptime.

Further testing is recommended to determine exact numbers using more sensitive USB power meters and other testing tools.


## Summary
Only the Voltaic systems V50 successfully maintained uninterrupted operation over the course of 1 hour under ultra low current load conditions.