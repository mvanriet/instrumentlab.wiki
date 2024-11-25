## Base API

### Oscilloscope

| Property/Method  | Description |
| ------------- | ------------- |
| channels[] | List of channels, 0-based. |
| trigger| Trigger subsystem |

### OscilloscopeChannel

| Property/Method  | Description |
| ------------- | ------------- |
| enabled | Show/hide channel |


## Example


## Comparison with IVI

IVI defines several subsystems for a scope

### Acquisition

| Property/Method | Description | Equivalent |
| ------------- | ------------- | ----- |
| ConfigureRecord() | Configure Record | TBD |
| Interpolation  | Interpolation | TBD |
| NumberOfAverages  | Number of Averages | TBD |
| NumberOfEnvelopes  | Number of Envelopes | TBD |
| NumberOfPointsMin  | Minimum Number of Points | TBD |
| RecordLength  |  Record Length | TBD |
| SampleMode  | Sample Mode | TBD |
| SampleRate  | Sample Rate | TBD |
| StartTime |  Start Time | TBD |
| TimePerRecord  | Time Per Record | TBD |
| Type |  Type | TBD |

### Channels

| Property/Method | Description | Equivalent |
| ------------- | ------------- | ----- |
| Configure() | Configure Channel | TBD |
| ConfigureCharacteristics() | Configure Channel Characteristics | TBD |
| Coupling |  Channel Coupling | TBD |
| Enabled  | Channel Enabled | TBD |
| Name  | Channel Name | TBD |
| Offset |  Vertical Offset | TBD |
| Range  | Vertical Range | TBD |
| ProbeAttenuation  | Probe Attenuation | TBD |
| ProbeAutoSense  | Probe Auto Sense | TBD |
| ProbeSense | Auto Probe Sense | TBD |
| InputFrequencyMaximum  | Maximum Input Frequency | TBD |
| InputImpedance | Input Impedance | TBD |
| <b>Measurement</b> |
| &#x2022; FetchWaveform() | Fetch Waveform | TBD |
| &#x2022; FetchWaveformMeasurement() | Fetch Waveform Measurement | TBD |
| &#x2022; FetchWaveformMinMax() | Fetch Min Max Waveform | TBD |
| &#x2022; ReadWaveform() | Read Waveform | TBD |
| &#x2022; ReadWaveformMeasurement() | Read Waveform Measurement | TBD |
| &#x2022; ReadWaveformMinMax() | Read Min Max Waveform | TBD |

### Measurement

| Property/Method | Description | Equivalent |
| ------------- | ------------- | ----- |
| Abort() | Abort Acquisition | TBD |
| AutoSetup() | Auto Setup | TBD |
| CreateWaveform() | Create Waveform | TBD |
| Initiate() | Initiate Acquisition | TBD |
| Status() | Acquisition Status | TBD |

### ReferenceLevel

| Property/Method | Description | Equivalent |
| ------------- | ------------- | ----- |
| Configure() | Configure Reference Levels | TBD |
| High |  High Reference Level | TBD |
| Low  | Low Reference Level | TBD |
| Middle  | Middle Reference Level | TBD |

### Trigger

| Property/Method | Description | Equivalent |
| ------------- | ------------- | ----- |
| <b>ACLine</b> | 
| &#x2022; Slope  |  AC Line Trigger Slope | TBD |
| Configure() | Configure Trigger | TBD |
| Continuous |  Continuous Acquisition | TBD |
| Coupling  | Trigger Coupling | TBD |
| <b>Edge</b> |
| &#x2022; Configure() | Configure Edge Trigger Source | TBD |
| &#x2022; Slope  | Trigger Slope | TBD |
| <b>Glitch</b> |
| &#x2022; Configure() | Configure Glitch Trigger Source | TBD |
| &#x2022; Condition |  Glitch Condition | TBD |
| &#x2022; Polarity  | Glitch Polarity | TBD |
| &#x2022; Width  | Glitch Width | TBD |
| Holdoff  | Trigger Holdoff | TBD |
| Level  | Trigger Level | TBD |
| Modifier |  Trigger Modifier | TBD |
| <b>Runt</b> |
| &#x2022; Configure() | Configure Runt Trigger Source | TBD |
| &#x2022; Polarity  | Runt Polarity | TBD |
| &#x2022; ThresholdLow |  Runt Low Threshold | TBD |
| &#x2022; ThresholdHigh  | Runt High Threshold | TBD |
| Source  | Trigger Source | TBD |
| <b>TV</b> |
| &#x2022; Configure() | Configure TV Trigger Source | TBD |
| &#x2022; LineNumber |  TV Trigger Line Number | TBD |
| &#x2022; TriggerEvent  | TV Trigger Event | TBD |
| &#x2022; Polarity |  TV Trigger Polarity | TBD |
| &#x2022; SignalFormat  | TV Trigger Signal Format | TBD |
| Type  | Trigger Type | TBD |
| <b>Width</b> | 
| &#x2022; Configure() | Configure Width Trigger Source | TBD |
| &#x2022; Condition |  Width Condition | TBD |
| &#x2022; Polarity  |  Width Polarity | TBD |
| &#x2022; ThresholdLow  | Width Low Threshold | TBD |
| &#x2022; ThresholdHigh | Width High Threshold | TBD |
