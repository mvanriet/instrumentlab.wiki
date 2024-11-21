
## Base API

adsfadfadfasdf


## Comparison with IVI

API defines an array of outputs, and extensions for a trigger and measurements.

### Outputs[]

Following methods/properties apply for each `output` :

| Property/Method  | Description | Equivalent |
| ------------- | ------------- | ----- |
| ConfigureCurrentLimit() | Set current limit behaviour (constant current or turn off) and value | TBD |
| ConfigureOvp() | Enable or disable overvoltage protection, and set value | TBD |
| ConfigureRange() | Set max allowed current or voltage | TBD |
| CurrentLimit :heavy_check_mark: | Current Limit | output[].current |
| CurrentLimitBehavior | Current Limit Behavior | TBD |
| Enabled :heavy_check_mark: | Output enabled or not ? | output[].enabled |
| Measure() :heavy_check_mark: | Return actual current or voltage| channel[].read |
| Name :x: | User defined name for channel | Not supported |
| OvpEnabled  | OVP Enabled  | TBD |
| OvpLimit | OVP Limit  | TBD |
| QueryCurrentLimitMax() | Get max current for a particular voltage level | TBD |
| QueryState()  | Get state : constant current/voltage, OVP, overcurrent, ...  | TBD |
| QueryVoltageLevelMax() | Get max voltage for a particular current level | TBD |
| ResetOutputProtection() | Reset protection after overcurrent or overvoltage | TBD |
| TriggeredCurrentLimit | Current limit to set after trigger  | TBD |
| TriggerSource | Trigger source  | TBD |
| TriggeredVoltageLevel | Voltage to set after trigger  | TBD |
| VoltageLevel :heavy_check_mark: | Set output voltage | output[].voltage |


### Trigger

`trigger` is a member with following methods :

| Property/Method  | Description | Equivalent |
| ------------- | ------------- | ----- |
| Abort() | Stop waiting for trigger| TBD |
| Initiate() | Start waiting for trigger| TBD |
| SendSoftwareTrigger() | Send Software Trigger | TBD |

Icons
* :heavy_check_mark: supported
* :x: will not be supported
* :bulb: good idea to support this
* :watch: a watch
* :pushpin: a pushpin
* :hourglass: an hourglass

