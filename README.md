---
name: ired-framework
description: "Provides integration patterns, API specifications, and SwiftUI code snippets for iREdFramework. Use this skill when pairing, connecting, disconnecting, controlling, or collecting data from iRED Bluetooth health and sports devices: thermometer/體溫計, oximeter/血氧儀 (SpO2, pulse), sphygmometer/血壓計 (pressure, systolic, diastolic), scale/體重秤/體重磅 (weight, BMI), jump rope/跳繩 (count, time, modes), and heart rate belt/心率帶 (BPM). Guides reactive state management via iREdBluetooth.shared, data models, and SPM setup."
---

# iREdFramework

## 1. Integration Workflow

Follow these 5 steps to integrate the framework:

### Step 1: Add SPM Dependency
- **Package URL**: `https://github.com/iredchapman/iREdFramework.git`

### Step 2: Configure Bluetooth Permissions (Info.plist)

Add `Privacy - Bluetooth Always Usage Description` (`NSBluetoothAlwaysUsageDescription`) to `Info.plist` (configure via the target's **Info** tab; do not add a physical `Info.plist` to **Copy Bundle Resources** to prevent `Multiple commands produce` build conflicts).

### Step 3: Import Modules
Import the required modules at the top of your SwiftUI views or service files:
```swift
import SwiftUI
import Combine
import iREdFramework
```

### Step 4: Inject the Bluetooth Manager Singleton
Inject the global singleton manager into your SwiftUI View:
```swift
@StateObject private var ble = iREdBluetooth.shared
```

### Step 5: Device Control and Data Observation
- **Pairing**: `ble.startPairing(to: .<deviceType>)` (automatically persists UUID and stops scanning)
- **Stop Scanning**: `ble.stopPairing()`
- **Connect**: `ble.connect(from: .<deviceType>)` (reconnect to an already paired device)
- **Disconnect**: `ble.disconnect(from: .<deviceType>)` or `ble.disconnect(from: .all_ired_devices)`
- **Read State & Data**: Read state from `ble.iredDeviceData.<deviceType>Data.state` and telemetry from `.data`

---

## 2. Unified Device State Machine (`DeviceStatusModel`)

All peripherals observe device state via `ble.iredDeviceData.<deviceType>Data.state`:

| State Property | Type | Description |
| :--- | :--- | :--- |
| `isPairing` | `Bool` | Whether the device is scanning/pairing |
| `isPaired` | `Bool` | Whether pairing has succeeded (persisted locally) |
| `isConnecting` | `Bool` | Whether connection is in progress |
| `isConnected` | `Bool` | Whether the device is currently connected |
| `isConnectionFailure` | `Bool` | Whether the last connection attempt failed |
| `isDisconnected` | `Bool` | Whether the device is disconnected |
| `isMeasuring` | `Bool` | Whether measurement is in progress (e.g. cuff inflating, jumping) |
| `isMeasurementCompleted` | `Bool` | Whether measurement has completed |
| `isPauseMeasurement` | `Bool` | Whether measurement is paused |
| `isMeasurementError` | `MeasurementError?` | Measurement error details (`errorCode: Int`, `errorDescription: String`) |

---

## 3. Device Specifications and Data Models

### 3.1 🌡️ Thermometer (`.thermometer`)

- **Access Path**: `ble.iredDeviceData.thermometerData`
- **Control APIs**: `ble.startPairing(to: .thermometer)`, `ble.connect(from: .thermometer)`, `ble.disconnect(from: .thermometer)`
- **Data Fields (`HealthKitThermometerModel`)**:
  - `temperature: Double?`: Measured body temperature in °C
  - `modeCode: Int?` / `modeDescription: String?`: Measurement mode code and description. Possible values for `modeDescription`: `"Adult Forehead"`, `"Child Forehead"`, `"Ear Canal"`, `"Object"`
  - `battery: String?`: Battery percentage string (e.g., `"85%"`)
  - `peripheralName: String?` / `macAddress: String?`: Peripheral name and MAC address
  - `lastUpdatedTime: Date`: Timestamp of the last received update
- **Measurement Errors**: Inspect `state.isMeasurementError` for error code and description.
- **SwiftUI Example**:
```swift
Text("Status: \(ble.iredDeviceData.thermometerData.state.isConnected ? "Connected" : "Disconnected")")
Text("Temperature: \(String(format: "%.1f", ble.iredDeviceData.thermometerData.data.temperature ?? 0)) °C")
Text("Mode: \(ble.iredDeviceData.thermometerData.data.modeDescription ?? "-")")
Button("Pair") { ble.startPairing(to: .thermometer) }
Button("Connect") { ble.connect(from: .thermometer) }
Button("Disconnect") { ble.disconnect(from: .thermometer) }
```

---

### 3.2 🫁 Oximeter (`.oximeter`)

- **Access Path**: `ble.iredDeviceData.oximeterData`
- **Control APIs**: `ble.startPairing(to: .oximeter)`, `ble.connect(from: .oximeter)`, `ble.disconnect(from: .oximeter)`
- **Data Fields (`HealthKitOximeterModel`)**:
  - `spo2: Int?`: Real-time blood oxygen saturation level (%)
  - `pulse: Int?`: Real-time pulse rate (BPM)
  - `pi: Double?`: Perfusion Index (PI)
  - `battery: Int?`: Battery percentage (0 ~ 100)
- **SwiftUI Example**:
```swift
Text("SpO₂: \(ble.iredDeviceData.oximeterData.data.spo2 ?? 0)%")
Text("Pulse: \(ble.iredDeviceData.oximeterData.data.pulse ?? 0) BPM")
Text("PI: \(String(format: "%.1f", ble.iredDeviceData.oximeterData.data.pi ?? 0.0))")
Button("Pair") { ble.startPairing(to: .oximeter) }
Button("Connect") { ble.connect(from: .oximeter) }
Button("Disconnect") { ble.disconnect(from: .oximeter) }
```

---

### 3.3 🩺 Sphygmometer (`.sphygmometer`)

- **Access Path**: `ble.iredDeviceData.sphygmometerData`
- **Control APIs**: `ble.startPairing(to: .sphygmometer)`, `ble.connect(from: .sphygmometer)`, `ble.disconnect(from: .sphygmometer)`
- **Data Fields (`HealthKitSphygmometerModel`)**:
  - `pressure: Int?`: **Real-time cuff inflation pressure** (mmHg) (continuously updated while `state.isMeasuring == true`)
  - `pulseStatus: Int?`: Pulse heartbeat detection during measurement (`0` = no beat detected, `1` = heartbeat pulse detected; used for pulsing heart animation or beep)
  - `systolic: Int?`: **Systolic blood pressure (high)** (mmHg) (available upon completion)
  - `diastolic: Int?`: **Diastolic blood pressure (low)** (mmHg) (available upon completion)
  - `pulse: Int?`: **Final pulse rate** (BPM)
  - `irregularPulse: Int?`: **Irregular heartbeat flag** (`1` = irregular/arrhythmia, `0` = normal)
- **SwiftUI Example**:
```swift
if ble.iredDeviceData.sphygmometerData.state.isMeasuring {
    Text("Measuring: \(ble.iredDeviceData.sphygmometerData.data.pressure ?? 0) mmHg")
} else {
    Text("Systolic: \(ble.iredDeviceData.sphygmometerData.data.systolic ?? 0) mmHg")
    Text("Diastolic: \(ble.iredDeviceData.sphygmometerData.data.diastolic ?? 0) mmHg")
    Text("Pulse: \(ble.iredDeviceData.sphygmometerData.data.pulse ?? 0) BPM")
    Text("Irregular Pulse: \(ble.iredDeviceData.sphygmometerData.data.irregularPulse == 1 ? "Yes" : "No")")
}
Button("Pair") { ble.startPairing(to: .sphygmometer) }
Button("Connect") { ble.connect(from: .sphygmometer) }
```

---

### 3.4 ⚖️ Scale (`.scale`)

- **Access Path**: `ble.iredDeviceData.scaleData`
- **Control APIs**: `ble.startPairing(to: .scale)` pairs the scale; `ble.startScaleMeasurement()` starts scanning for measurement advertisements; `ble.stopScaleMeasurement()` stops scanning.
- **How It Works**: The scale sends data through Bluetooth advertisements without establishing a GATT connection. Pairing uses a device MAC address allowlist. After pairing, call `startScaleMeasurement()`, then step on the scale. The method returns `false` if Bluetooth is unavailable or there is no pairing record, and `true` if scanning starts or is already in progress. `ble.isScaleMeasurementScanning` indicates whether scanning is active. After a stable weight is locked, scanning continues while waiting for impedance. It stops automatically upon receiving valid impedance, detecting a zero reading, or after 10 seconds, retaining the final weight. Call `stopScaleMeasurement()` to stop manually. `state.isMeasuring` and `state.isMeasurementCompleted` reflect the weight reading's status. The compatibility field `isConnected` means a valid advertisement has been received from the paired scale; it does not indicate a GATT connection.
- **Data Fields (`HealthKitScaleModel`)**:
  - `peripheralName: String?` / `macAddress: String?`: Device name and MAC address
  - `weight: Double?`: Latest weight (kg)
  - `isFinalResult: Bool?`: Whether the latest reading is stable (`true` = stable, `false` = unstable)
  - `weightDetails: ScaleWeight?`: Latest weight frame with weight in grams (`grams`) and kilograms (`kilograms`) and a stability flag (`stable`)
  - `impedance: Int?`: Impedance in ohms (Ω)
  - `unit: ScaleUnit?`: Unit selected on the scale
  - `lockedWeight: ScaleWeight?`: Locked stable weight; subsequent changes or a zero reading do not overwrite the final result
  - `composition: BodyComposition?`: Body composition calculated from the profile and measurement data
  - `lastUpdatedTime: Date`: Time the last valid data frame was received
- **Profile**: Set `ble.scaleProfile = ScaleProfile(height: 175, age: 25, sex: .male, athlete: false)`. Height is in cm and sex is `.male` or `.female`. `athlete` controls athlete mode: when `true`, body composition is calculated using the athlete-mode formula; it defaults to `false`, which uses the standard mode. `composition` is `nil` if the profile or measurement data is insufficient, or if calculation inputs are outside the valid range. Changing the profile recalculates the existing result; setting it to `nil` clears the calculated result.
- **Body Composition Fields (`BodyComposition`)**: These fields are calculated from measurement data and the profile. Read them through `scale.data.composition` after valid data has been received and calculation has completed.

  | Field | Meaning | Unit |
  | :--- | :--- | :--- |
  | `bmi` | Body mass index | kg/m² |
  | `bodyFat` | Body fat percentage | % |
  | `fatMass` | Fat mass | kg |
  | `subcutaneousFat` | Subcutaneous fat percentage | % |
  | `muscleRate` | Muscle percentage | % |
  | `muscleMass` | Muscle mass | kg |
  | `skeletalMuscleRate` | Skeletal muscle percentage | % |
  | `boneMass` | Bone mass | kg |
  | `proteinRate` | Protein percentage | % |
  | `proteinMass` | Protein mass | kg |
  | `waterRate` | Body water percentage | % |
  | `waterMass` | Body water mass | kg |
  | `leanMass` | Lean body mass | kg |
  | `visceralFat` | Visceral fat level | level |
  | `bmr` | Basal metabolic rate | kcal/day |
  | `bodyAge` | Body age | years |
  | `standardBMI` | Standard BMI reference | kg/m² |
  | `standardWeight` | Standard weight reference | kg |
  | `standardFatMass` | Standard fat mass reference | kg |
  | `standardLeanMass` | Standard lean mass reference | kg |
  | `standardBMR` | Standard basal metabolic rate reference | kcal/day |

- **Metric Ratings**: `composition` provides `weightRating`, `bmiRating`, `bodyFatRating`, `fatMassRating`, `subcutaneousFatRating`, `muscleRating`, `muscleMassRating`, `skeletalMuscleRating`, `boneRating`, `proteinRating`, `proteinMassRating`, `waterRating`, `waterMassRating`, `visceralFatRating`, and `bodyAgeRating`. These properties can also be read directly from `scale.data`, where they are `nil` until body composition is available. `skeletalMuscleRating` is optional and is unavailable for minors. Ratings have type `ScaleRating`; the `rawValue` of `.low`, `.normal`, `.excellent`, `.high`, and `.veryHigh` is respectively `Low`, `Normal`, `Excellent`, `High`, and `Very High`. Lean mass, basal metabolic rate, and standard reference values have no rating.

- **Rating Details and Ranges**: Use `composition.ratingDetail(for: .boneMass)` or `scale.data.ratingDetail(for: .boneMass)` to read a metric's `ScaleRatingDetail?`; the latter returns `nil` when body composition is unavailable. The detail contains `metric`, the current `value`, current `rating`, and all `ranges`. Each range contains `rating`, `lowerBound`, and `upperBound`. Ranges are lower-inclusive and upper-exclusive, `[lowerBound, upperBound)`; a `nil` boundary means there is no lower or upper limit. `ScaleRating.rawValue` provides the English rating name, while `ScaleMetric.title` and `unit` provide the metric name and unit.

  `ScaleMetric` includes `.weight`, `.bmi`, `.bodyFat`, `.fatMass`, `.subcutaneousFat`, `.muscleRate`, `.muscleMass`, `.skeletalMuscleRate`, `.boneMass`, `.proteinRate`, `.proteinMass`, `.waterRate`, `.waterMass`, `.visceralFat`, and `.bodyAge`. Skeletal muscle rate details are `nil` for minors because the lookup table is incomplete. Lean mass, basal metabolic rate, and standard reference values have no rating ranges. Thresholds follow the current Case 11 implementation and are not medical diagnostic standards.

  Example of reading a bone mass rating and its ranges:

  ```swift
  if let composition = ble.iredDeviceData.scaleData.data.composition,
     let detail = composition.ratingDetail(for: .boneMass) {
      print("\(detail.metric.title): \(detail.value) \(detail.metric.unit)")
      print("Current rating: \(detail.rating.rawValue)")
      for range in detail.ranges {
          let lower = range.lowerBound.map { String($0) } ?? "No lower bound"
          let upper = range.upperBound.map { String($0) } ?? "No upper bound"
          print("\(range.rating.rawValue): [\(lower), \(upper))")
      }
  }
  ```

  On the Scale screen, tap a body composition item to view its current value, rating, and ranges in a bottom sheet and switch to other metrics with ratings.

**SwiftUI Example** (pair first, then start measurement and step on the scale; ratings are available once the profile and measurement data are valid. Each value and its rating appear on one line, with text scaled down when space is limited):

```swift
let scale = ble.iredDeviceData.scaleData

Text("Weight: \(String(format: "%.2f", scale.data.weight ?? 0.0)) kg")
Text("Status: \(scale.data.isFinalResult == true ? "Locked" : "Measuring..." )")
if let composition = scale.data.composition {
    Text("Rated Weight: \(String(format: "%.1f", composition.weight)) kg · \(composition.weightRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("BMI: \(String(format: "%.1f", composition.bmi)) · \(composition.bmiRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Body Fat: \(String(format: "%.1f", composition.bodyFat))% · \(composition.bodyFatRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Fat Mass: \(String(format: "%.1f", composition.fatMass)) kg · \(composition.fatMassRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Subcutaneous Fat: \(String(format: "%.1f", composition.subcutaneousFat))% · \(composition.subcutaneousFatRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Muscle Rate: \(String(format: "%.1f", composition.muscleRate))% · \(composition.muscleRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Muscle Mass: \(String(format: "%.1f", composition.muscleMass)) kg · \(composition.muscleMassRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Skeletal Muscle Rate: \(String(format: "%.1f", composition.skeletalMuscleRate))% · \(composition.skeletalMuscleRating?.rawValue ?? "—")").lineLimit(1).minimumScaleFactor(0.5)
    Text("Bone Mass: \(String(format: "%.1f", composition.boneMass)) kg · \(composition.boneRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Protein Rate: \(String(format: "%.1f", composition.proteinRate))% · \(composition.proteinRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Protein Mass: \(String(format: "%.1f", composition.proteinMass)) kg · \(composition.proteinMassRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Water Rate: \(String(format: "%.1f", composition.waterRate))% · \(composition.waterRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Water Mass: \(String(format: "%.1f", composition.waterMass)) kg · \(composition.waterMassRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Lean Mass: \(String(format: "%.1f", composition.leanMass)) kg").lineLimit(1).minimumScaleFactor(0.5)
    Text("Visceral Fat: \(String(format: "%.1f", composition.visceralFat)) · \(composition.visceralFatRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("BMR: \(composition.bmr) kcal/day").lineLimit(1).minimumScaleFactor(0.5)
    Text("Body Age: \(composition.bodyAge) · \(composition.bodyAgeRating.rawValue)").lineLimit(1).minimumScaleFactor(0.5)
    Text("Standard BMI: \(String(format: "%.1f", composition.standardBMI))").lineLimit(1).minimumScaleFactor(0.5)
    Text("Standard Weight: \(String(format: "%.1f", composition.standardWeight)) kg").lineLimit(1).minimumScaleFactor(0.5)
    Text("Standard Fat Mass: \(String(format: "%.1f", composition.standardFatMass)) kg").lineLimit(1).minimumScaleFactor(0.5)
    Text("Standard Lean Mass: \(String(format: "%.1f", composition.standardLeanMass)) kg").lineLimit(1).minimumScaleFactor(0.5)
    Text("Standard BMR: \(composition.standardBMR) kcal/day").lineLimit(1).minimumScaleFactor(0.5)
}
Button("Set profile") {
    ble.scaleProfile = ScaleProfile(height: 175, age: 25, sex: .male)
}
Button("Pair") { ble.startPairing(to: .scale) }
Button("Start measurement") {
    if !ble.startScaleMeasurement() {
        // Ask the user to turn on Bluetooth and complete pairing first.
    }
}
Button("Stop measurement") { ble.stopScaleMeasurement() }
Text(ble.isScaleMeasurementScanning ? "Scanning" : "Stopped")
```

---

### 3.5 🪢 Jump Rope (`.jumpRope`)

- **Access Path**: `ble.iredDeviceData.jumpRopeData`
- **Operating Modes (`SetJumpRopeMode`)**:
  - `.free`: Free jump
  - `.time(second: Int)`: Countdown jump (seconds)
  - `.count(count: Int)`: Target count jump (repetitions)
- **Control APIs**: `ble.startPairing(to: .jumpRope)`, `ble.connect(from: .jumpRope)`, `ble.disconnect(from: .jumpRope)`, `ble.setJumpRopeMode(mode)`, `ble.stopJumpRopeMode()`
- **Data Fields (`JumpRopeModel`)**:
  - `mode: Int?`: Mode code (`0` = Free, `1` = Time, `2` = Count)
  - `modeString() -> String`: Returns mode string (`"Free"`, `"Time"`, `"Count"`, default `"Free"`)
  - `status: Int?`: Current jumping status (e.g. active jump or customizable state)
  - `setting: Int?`: User-configured target parameter (target time or target count)
  - `count: Int?`: Current completed jump count
  - `time: Int?`: Current jumping elapsed time (in seconds)
  - `batteryLevel: Int?`: Battery level code (0 ~ 4):
    - `4`: Battery > 80%
    - `3`: Battery > 50%
    - `2`: Battery > 25%
    - `1`: Battery > 10%
    - `0`: Battery <= 10%
  - `batteryLevelDescription: String`: Battery level textual description
- **SwiftUI Example**:
```swift
let rope = ble.iredDeviceData.jumpRopeData.data
Text("Mode: \(rope.modeString()) | Count: \(rope.count ?? 0) | Time: \(rope.time ?? 0)s")
Text("Battery: \(rope.batteryLevelDescription)")
Button("Pair") { ble.startPairing(to: .jumpRope) }
Button("Connect") { ble.connect(from: .jumpRope) }
Button("Start Free Jump") { ble.setJumpRopeMode(.free) }
Button("Start 60s Jump") { ble.setJumpRopeMode(.time(second: 60)) }
Button("Start 100 Count Jump") { ble.setJumpRopeMode(.count(count: 100)) }
Button("Stop Jump") { ble.stopJumpRopeMode() }
```

---

### 3.6 💓 Heart Rate Belt (`.heartRateBelt`)

- **Access Path**: `ble.iredDeviceData.heartRateData`
- **Note**: All query and read APIs update `ble.iredDeviceData.heartRateData.data` asynchronously through BLE callbacks; the functions do not return the data directly.

> [!IMPORTANT]
> **Usage Tips:**
> 1. When initializing the Heart Rate Belt, it is strongly recommended to synchronize the current time first (by calling `ble.syncDeviceTime(datetime: Date.now)`) to ensure accurate timestamps for all subsequently generated historical records.
> 2. Every call to `requestHeartRateHistoryTimestamps()` creates a new section (time slice) on the device, which may cause a few seconds of heart-rate data to be missed during the split. It is recommended to call it after a workout session ends rather than polling during active recording.
> 3. Commands are sent asynchronously. When making consecutive configuration changes, wait for the device response before sending the next command to avoid dropped packets.

---

#### 1) Bluetooth Connection & Configuration

- **Connection Control APIs**:
  - `ble.startPairing(to: .heartRateBelt)` / `ble.stopPairing()`: Start or stop scanning and pairing
  - `ble.connect(from: .heartRateBelt)` / `ble.disconnect(from: .heartRateBelt)`: Connect to or disconnect from a paired Heart Rate Belt
- **Configuration & Read APIs**:
  - `ble.syncDeviceTime(datetime: Date.now)`: Sync device UTC time (recommended immediately after connection/initialization)
  - `ble.requestDeviceTime()`: Read current device UTC timestamp
  - `ble.setHeartRateGoal(goal: Int, max: Int, min: Int)`: Set target, maximum, and minimum alert heart rates (in BPM)
  - `ble.requestHeartRateGoal()`: Read the stored minimum, maximum, and target heart rates from the device (in BPM)
  - `ble.setHeartRateBeltUserInfo(info)` / `ble.requestHeartRateBeltUserInfo()`: Set or read user information. The setter returns `false` if parameters are invalid or the device is not ready; `true` only means sending has been scheduled. See `userInfoSetConfirmed` for device confirmation.
  - `ble.resetHeartRateBelt()`: Send the device reset command (`0xF3`). The reference protocol provides no reset-completion confirmation; confirm the reset is needed before calling it.
  - `ble.setHeartRateBeltAlertType(.ageBased)` / `ble.setHeartRateBeltAlertType(.customRange)`: Set age-based or custom heart-rate range alerts
  - `ble.requestHeartRateBeltAlertType()`: Read the alert type; this command also updates the device UTC time (like `requestDeviceTime()`)
  - `ble.setOffWristShutdownTime(minutes: UInt8)` / `ble.requestOffWristShutdownTime()`: Set or read the off-wrist shutdown time (minutes, 0–255); the meaning of specific values depends on device firmware
- **Configuration Data Fields (`HeartRateBeltModel`)**:
  - `peripheralName: String?`: Peripheral Bluetooth name
  - `deviceTimestamp: String?`: Device UTC Unix timestamp in seconds (decimal string)
  - `userInfo: HeartRateBeltUserInfo?`: Most recently read age, sex, weight (kg), and height (cm), all `UInt8`; sex `0` is female and `1` is male. A successful set does not automatically update this field; read it explicitly.
  - `userInfoSetConfirmed: Bool?`: `true` when a `0x04` confirmation is received; a new valid set request resets it to `nil`. Without confirmation, success or failure cannot be determined.
  - `alertType: HeartRateBeltAlertType?`: The alert type read from the device; `alertTypeRawValue` retains the device's raw value (1: age-based, 0: range-based; `alertType` is `nil` for unknown values)
  - `offWristShutdownMinutes: UInt8?`, `offWristShutdownWasSet: Bool?`: Time from the most recent response and whether it was a set response
  - `minAlertHeartRate: Int?`, `maxAlertHeartRate: Int?`, `goalHeartRate: Int?`: Minimum alert heart rate, maximum alert heart rate, and target heart rate (BPM)
- **SwiftUI Example**:
```swift
let hr = ble.iredDeviceData.heartRateData.data
Button("Pair") { ble.startPairing(to: .heartRateBelt) }
Button("Connect") { ble.connect(from: .heartRateBelt) }
Button("Disconnect") { ble.disconnect(from: .heartRateBelt) }

// Device Time Sync & Read
Button("Sync Time") { ble.syncDeviceTime(datetime: Date.now) }
Button("Read Time") { ble.requestDeviceTime() }
if let timestamp = hr.deviceTimestamp { Text("Device UTC: \(timestamp)") }

// User profile
let info = HeartRateBeltUserInfo(age: 26, sex: 0, weightKilograms: 108, heightCentimeters: 175)
Button("Set User") { _ = ble.setHeartRateBeltUserInfo(info) }
Button("Read User") { ble.requestHeartRateBeltUserInfo() }
Text("User set confirmed: \(hr.userInfoSetConfirmed == true ? "yes" : "pending")")

// Alert type and off-wrist shutdown time
Button("Use Age Alert") { ble.setHeartRateBeltAlertType(.ageBased) }
Button("Read Alert") { ble.requestHeartRateBeltAlertType() }
Button("Set Off-Wrist Time") { ble.setOffWristShutdownTime(minutes: 10) }
Button("Read Off-Wrist Time") { ble.requestOffWristShutdownTime() }
Text("Off-wrist: \(hr.offWristShutdownMinutes.map(String.init) ?? "—") minutes")

// Resetting the device is destructive; call only after explicit user confirmation
// ble.resetHeartRateBelt()

// Min / Max / Goal Heart Rate Set & Read
Button("Set HR Goal") { ble.setHeartRateGoal(goal: 120, max: 140, min: 100) }
Button("Read HR Goal") { ble.requestHeartRateGoal() }
Text("Min: \(hr.minAlertHeartRate ?? 0) | Max: \(hr.maxAlertHeartRate ?? 0) | Goal: \(hr.goalHeartRate ?? 0) BPM")
```

---

#### 2) Real-Time Data

Once connected, the Heart Rate Belt automatically pushes real-time heart rate, battery level, and live activity metrics without requiring manual query commands.

- **Real-Time Data Fields (`HeartRateBeltModel`)**:
  - `heartrate: Int?`: Current real-time heart rate (BPM)
  - `batteryPercentage: Int?`: Battery percentage (0 ~ 100)
  - `liveStepCount: Int?`: Real-time step count (steps)
  - `liveDistance: Float?`: Real-time distance (km, raw value divided by 100)
  - `liveCalories: Float?`: Real-time calories burned (kcal, raw value divided by 10)
- **SwiftUI Example**:
```swift
let hr = ble.iredDeviceData.heartRateData.data
Text("Heart Rate: \(hr.heartrate ?? 0) BPM")
Text("Battery: \(hr.batteryPercentage ?? 0)%")
Text("Steps: \(hr.liveStepCount ?? 0) steps")
Text("Distance: \(String(format: "%.2f", hr.liveDistance ?? 0)) km")
Text("Calories: \(String(format: "%.1f", hr.liveCalories ?? 0)) kcal")
```

---

#### 3) Offline Data

- **Offline History Query APIs**:
  - `ble.requestSevenDayActivityHistory()`: Read the last 7 days of activity history (steps and calories)
  - `ble.getFiveMinuteStepHistory()`: Read 5-minute interval step history records
  - `ble.requestButtonPressHistoryTimestamps()`: Read physical button-press workout history timestamps
  - `ble.requestHeartRateHistoryTimestamps()`: Read all historical heart-rate time slices (Note: each call splits and creates a new time slice section on the device, which may cause a few seconds of heart-rate data to be missed during the split)
  - `ble.requestHeartRateHistory(timestamp)`: Pass the selected time slice's UTC Unix seconds as a decimal string to read its per-second heart-rate records
- **Offline Data Fields (`HeartRateBeltModel`)**:
  - `sevenDayActivityHistory: [HeartRateSevenDayRecord]?`: 7-day activity history records; each item contains `timestamp: UInt32` (UTC seconds), `stepCount: Int` (steps), `calories: Float` (kcal, raw value divided by 10), and `caloriesRaw: Int` (raw calorie value)
  - `fiveMinuteStepHistory: [HeartRateFiveMinuteStepRecord]?`: 5-minute interval step history records; each item contains `timestamp: UInt32` (UTC seconds) and `stepCount: Int` (steps)
  - `buttonPressHistoryTimestamps: [String]?`: Physical button-press workout history timestamps (UTC Unix seconds as decimal strings)
  - `heartRateHistoryTimestamps: [String]?`: Historical heart-rate time slice list (UTC Unix seconds as decimal strings)
  - `heartRateHistoryByTimestamp: [String: String]?`: Per-second heart rates for a selected time slice, keyed by record time (`HH:mm:ss` UTC) with values in BPM
- **SwiftUI Example**:
```swift
let hr = ble.iredDeviceData.heartRateData.data

// 1. 7-Day Activity History
Button("7-Day History") { ble.requestSevenDayActivityHistory() }
ForEach(hr.sevenDayActivityHistory ?? []) { record in
    Text("UTC: \(record.timestamp) | Steps: \(record.stepCount) | Calories: \(String(format: "%.1f", record.calories)) kcal")
}

// 2. 5-Minute Interval Step History
Button("5-Minute Step History") { ble.getFiveMinuteStepHistory() }
ForEach(Array((hr.fiveMinuteStepHistory ?? []).enumerated()), id: \.offset) { item in
    Text("UTC: \(item.element.timestamp) | Steps: \(item.element.stepCount)")
}

// 3. Physical Button-Press History
Button("Button History") { ble.requestButtonPressHistoryTimestamps() }
ForEach(Array((hr.buttonPressHistoryTimestamps ?? []).enumerated()), id: \.offset) { item in
    Text(item.element)
}

// 4. Historical Heart-Rate Time Slices & Per-Second Details
Button("Heart Rate Time Slices") { ble.requestHeartRateHistoryTimestamps() }
ForEach(Array((hr.heartRateHistoryTimestamps ?? []).enumerated()), id: \.offset) { item in
    Button(item.element) { ble.requestHeartRateHistory(item.element) }
}
```
- **History Dictionary → Array**: After the selected time slice's result arrives, retain each timestamp/heart-rate pair in a naturally sorted array:
```swift
let history = ble.iredDeviceData.heartRateData.data.heartRateHistoryByTimestamp ?? [:]
let records = history.sorted { $0.key.localizedStandardCompare($1.key) == .orderedAscending }
    .map { (timestamp: $0.key, heartRate: $0.value) }
// records: [(timestamp: String, heartRate: String)]
```
