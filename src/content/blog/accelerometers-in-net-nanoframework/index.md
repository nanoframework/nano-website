---
title: "Accelerometers in .NET nanoFramework: from physics to C#"
description: "How accelerometers work, which ones .NET nanoFramework supports, why swapping one for another is easy, and how to calibrate and use them in practice."
author: laurent-ellerbach
date: 2027-01-08
tags: [hardware, engineering]
cover: ./cover.svg
coverAlt: "A small circuit board with the X, Y and Z axes drawn as arrows, next to the title Accelerometers in C#."
---

Your phone knows when you rotate it. A fitness band counts your steps. A drone stays level. A package tracker tells you it was dropped. Behind all of these sits the same tiny component: an **accelerometer**.

In this article, you'll learn how they work, which ones .NET nanoFramework supports out of the box, and how to use one in a few lines of C#. The good news: the drivers share the same shape, so changing sensor is usually a one-line change and few configuration related to the sensor. 🎯

The article is built in three reading levels. Stop where you have what you need:

- 🌶️ **[Level 1](#level-1), the 2-minute version**: what an accelerometer is and what you can do with it.
- 🌶️🌶️ **[Level 2](#level-2), the practical version**: the numbers that matter when choosing and configuring one.
- 🌶️🌶️🌶️ **[Level 3](#level-3), the deep dive**: what happens inside the chip, and the mistakes that bite in real projects.

Then we go to the [nanoFramework part](#the-accelerometers-supported-by-net-nanoframework): the supported sensors, code, calibration and swapping sensors.

<a id="level-1"></a>

## 🌶️ Level 1: what is an accelerometer?

An accelerometer measures **acceleration**: how fast your speed changes. It reports it on three axes, X, Y and Z, so you get a 3D vector.

There's a twist that surprises everyone the first time: **it also measures gravity**. A board lying flat on your desk isn't moving, yet the Z axis reads about **1 g** (about 9.81 m/s²). That's not a bug. That's what makes tilt detection possible.

![A board flat on a desk reads about 1 g on Z, on its edge it reads about 1 g on X, and in free fall it reads about 0 g everywhere.](./axes-gravity.svg)

What can you do with it?

| You want to... | You use... |
| --- | --- |
| Know if something is tilted or level | The direction of gravity |
| Detect a tap, a shock, a fall | A sudden peak in acceleration |
| Detect motion and wake up a device | A threshold on acceleration |
| Count steps, detect activity | Patterns in acceleration over time |
| Monitor a machine's health | Vibration level and frequency |

One more word you'll hear: **IMU** (Inertial Measurement Unit). It's a sensor that adds a **gyroscope** (rotation speed) and sometimes a **magnetometer** (compass) to the accelerometer. The more axes, the better you can track orientation: 3 axes (accelerometer only), 6 axes (plus gyroscope), 9 axes (plus magnetometer).

<a id="level-2"></a>

## 🌶️🌶️ Level 2: the numbers that matter

When you read a datasheet, you'll mostly care about these five things.

### Range

The **full-scale range** is the largest acceleration the sensor can report, like ±2 g, ±4 g, ±8 g or ±16 g. Beyond that, the value saturates and you lose information.

- ±2 g: tilt, orientation, gentle motion.
- ±8 g to ±16 g: sports, hits, vehicles.
- ±40 g and more: shocks and industrial vibration (the [ADXL357](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl357) goes to ±40 g).

### Resolution and the range trade-off

A digital sensor outputs a fixed number of bits (for example 16). The same number of steps is spread across the range, so **a larger range means coarser steps**.

![The same number of bits spread over a ±2 g, ±8 g and ±16 g range gives progressively coarser steps.](./range-resolution.svg)

Rule of thumb: choose the smallest range that never clips in your use case.

### Output data rate (ODR) and bandwidth

How many measurements per second the sensor produces, from a few Hz to several kHz. Higher rates cost more power and more bus traffic. If you want to catch a vibration at 200 Hz, you need to sample at more than 400 Hz (Nyquist law). If you only care about the tilt of a door, 10 Hz is plenty.

### Offset (bias) and noise

A perfect sensor reads exactly 0 g, 0 g, 1 g when flat. A real one reads something like 0.04 g, -0.01 g, 1.06 g. The constant error is the **offset** (or bias), and it can be removed by **calibration**. The random jitter is **noise**, and it can be reduced by averaging or filtering. Both depend on the temperature.

### Interface

Almost all of them speak **I2C** (two wires, addresses, easy to share) or **SPI** (faster, one chip select per device). Some support both. The nanoFramework drivers use [`System.Device.I2c`](https://docs.nanoframework.net/api/System.Device.I2c.html) and [`System.Device.Spi`](https://docs.nanoframework.net/api/System.Device.Spi.html).

<a id="level-3"></a>

## 🌶️🌶️🌶️ Level 3: inside the chip

### How a MEMS accelerometer works

Most modern sensors are **MEMS** (Micro-Electro-Mechanical Systems): a microscopic mechanical structure etched into silicon. Picture a tiny mass hanging on springs, between fixed plates. When the package accelerates, the mass lags behind because of inertia. That changes the gap to the plates, so it changes the **capacitance**. The electronics convert that small change into a voltage, then an ADC converts it into a number.

![A proof mass suspended on springs between fixed plates: at rest the gaps are equal, when the frame accelerates the mass lags behind and the capacitance changes.](./mems-principle.svg)

This explains the gravity thing: the mass can't tell the difference between "the frame is accelerating up" and "gravity pulls the mass down". Both push it the same way. And it explains free fall: if everything falls together, the mass doesn't move relative to the frame, so you read 0 g.

### Static versus dynamic acceleration

What you read is the sum of two things:

- the **static** part: gravity, which tells you the orientation,
- the **dynamic** part: your movement, which tells you what happens.

A simple low-pass filter isolates gravity (tilt), and subtracting it gives you the motion (linear acceleration). The [BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055) does this for you in hardware (more on that below).

### Computing tilt

With the board still, you can compute the pitch and roll from the three axes:

```csharp
// acc is a Vector3, in g, with the board not moving
double roll = Math.Atan2(acc.Y, acc.Z) * 180.0 / Math.PI;
double pitch = Math.Atan2(-acc.X, Math.Sqrt(acc.Y * acc.Y + acc.Z * acc.Z)) * 180.0 / Math.PI;
```

An accelerometer alone **cannot** give you the heading (yaw), because rotating around the gravity axis doesn't change anything it can feel. That's what the magnetometer is for, and why 9-axis sensors exist. It also can't separate movement from tilt during a fast motion, which is why a gyroscope is added to "fuse" the data.

### Pitfalls to know about

- **Mounting orientation.** The axes are the ones of the chip. If your board is rotated, X and Y won't be where you think.
- **Vibrations and noise.** Motors and fans pollute the measurements. Filter or average.
- **Temperature drift.** The offset moves with temperature. Recalibrate if the temperature range is wide.
- **Reading values one by one.** If the driver reads the sensor every time you access `.X`, `.Y` or `.Z`, you mix samples from different moments. Read the vector once, then use it.
- **Sample rate in your loop.** [`Thread.Sleep(100)`](https://docs.nanoframework.net/api/System.Threading.Thread.html) gives you 10 Hz at best, whatever the sensor can do.

## The accelerometers supported by .NET nanoFramework

The [nanoFramework.IoT.Device](https://github.com/nanoframework/nanoFramework.IoT.Device) repository hosts bindings for lots of sensors, each published as a NuGet package. Here are the ones containing an accelerometer. Some share a single binding because they belong to the same family, for example the [MPU6050](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250), [MPU6500](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) and [MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250).

| Sensor | Type | Interface | Highlights | Package |
| --- | --- | --- | --- | --- |
| [ADXL343](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl343) | 3-axis | I2C | ±16 g, 13-bit | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Adxl343/) |
| [ADXL345](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl345) | 3-axis | SPI | ±16 g, 13-bit | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Adxl345/) |
| [ADXL357](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl357) | 3-axis | I2C | ±10/20/40 g, 20-bit, temperature, calibration | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Adxl357/) |
| [LIS3DH](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis3Dh) | 3-axis | I2C | ±2/4/8/16 g, ultra low power | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lis3Dh/) |
| [LSM6DSL](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm6Dsl) | 6-axis | I2C | Accelerometer + gyroscope, on the B-L475E-IOT01A | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lsm6Dsl/) |
| [LSM9DS1](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm9Ds1) | 9-axis | I2C | Accelerometer, gyroscope and magnetometer as separate classes | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lsm9Ds1/) |
| [MPU6050 / MPU6500 / MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) | 6 or 9-axis | I2C | Calibration, self-test, FIFO, wake on motion | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Mpu9250/) |
| [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) | 6-axis | I2C | Calibration, sleep mode, M5StickC Plus | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Mpu6886/) |
| [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) | 6-axis | I2C | Calibration, FIFO, interrupts, step counter, M5Stack CoreS3 | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bmi270/) |
| [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658) | 6-axis | I2C | Configurable range and rate, Waveshare ESP32-S3 boards | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Qmi8658/) |
| [BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055) | 9-axis with fusion | I2C | Orientation, quaternion, linear acceleration, gravity | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bno055/) |

Don't hesitate to check each README, they list wiring, units and options. And if your sensor isn't there, contributions are welcome! 😉

Here is what you'll find on your desk, and how little wiring it takes. First the ADXL345 breakout board, then the ADXL345 wired to an ESP32 over SPI, and an MPU9250 breakout wired to an ESP32 over I2C:

![The ADXL345 breakout board.](./adxl345-sensor.jpg)

![Wiring diagram of an ADXL345 connected to an ESP32 over SPI.](./adxl345-wiring.png)

![Wiring diagram of an MPU9250 breakout connected to an ESP32 over I2C.](./mpu9250-wiring.png)

Images from [nanoFramework.IoT.Device](https://github.com/nanoframework/nanoFramework.IoT.Device), © .NET Foundation and contributors, [MIT license](/iot-device-images-license.txt).

## Using one: the basic recipe

Every driver follows the same steps:

1. Install the NuGet package of the sensor.
2. On an ESP32, set the I2C (or SPI) pin functions with [`nanoFramework.Hardware.Esp32`](https://docs.nanoframework.net/api/nanoFramework.Hardware.Esp32.html). On other targets, the pins are preset by the firmware.
3. Create the [`I2cDevice`](https://docs.nanoframework.net/api/System.Device.I2c.I2cDevice.html) (or [`SpiDevice`](https://docs.nanoframework.net/api/System.Device.Spi.SpiDevice.html)) and pass it to the driver.
4. Optionally choose the range and the data rate.
5. Read.

Here is a complete example with the **[LIS3DH](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis3Dh)**:

```csharp
using Iot.Device.Lis3DhAccelerometer;
using nanoFramework.Hardware.Esp32;
using System.Device.I2c;
using System.Diagnostics;
using System.Numerics;
using System.Threading;

// ESP32 only: tell the firmware which pins carry I2C
Configuration.SetPinFunction(Gpio.IO21, DeviceFunction.I2C1_DATA);
Configuration.SetPinFunction(Gpio.IO22, DeviceFunction.I2C1_CLOCK);

I2cConnectionSettings settings = new(1, Lis3Dh.DefaultI2cAddress);
using I2cDevice i2cDevice = I2cDevice.Create(settings);
using Lis3Dh accelerometer = Lis3Dh.Create(
    i2cDevice,
    DataRate.DataRate10Hz,
    OperatingMode.HighResolutionMode,
    AccelerationScale.Scale04G);

while (true)
{
    Vector3 acceleration = accelerometer.Acceleration;
    Debug.WriteLine($"X: {acceleration.X:F4} g, Y: {acceleration.Y:F4} g, Z: {acceleration.Z:F4} g");
    Thread.Sleep(100);
}
```

Put the board flat and you should see something close to `X: 0, Y: 0, Z: 1`. Tilt it, and the 1 g moves from axis to axis.

Note that `Vector3` is `Vector3` from [`System.Numerics`](https://docs.nanoframework.net/api/System.Numerics.html) and the components are `double` in nanoFramework. Note: even if the values are `double`, depending on the resolution and the native support, they maybe less precise.

## Changing sensor: the APIs are aligned

This is the part that makes your life easy. The drivers come from different authors and chips, yet they follow the same logic. You pass the bus device in, set a range and a rate, then read a `Vector3`.

![Different sensor drivers all return a Vector3 and follow the same create, configure, read and dispose pattern.](./api-family.svg)

There are two flavors of property naming, depending on the family:

- **`Acceleration` property**: [ADXL345](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl345), [ADXL357](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl357), [LIS3DH](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis3Dh), [LSM6DSL](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm6Dsl) and [LSM9DS1](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm9Ds1).
- **`GetAccelerometer()` method**: [MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250), [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886), [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) and [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658). The [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658) driver was explicitly built to follow the same `GetAccelerometer()`, `GetGyroscope()` and `GetInternalTemperature()` conventions as the [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) and [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270).

Let's move from an [LSM6DSL](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm6Dsl) to an [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) for the accelerometer part. Before:

```csharp
I2cConnectionSettings settings = new(1, Lsm6Dsl.DefaultI2cAddress);
using Lsm6Dsl sensor = new(I2cDevice.Create(settings));
sensor.AccelerationScale = AccelerationScale.Scale02G;

Vector3 acc = sensor.Acceleration;
```

After:

```csharp
I2cConnectionSettings settings = new(1, Mpu6886AccelerometerGyroscope.DefaultI2cAddress);
using Mpu6886AccelerometerGyroscope sensor = new(I2cDevice.Create(settings));

Vector3 acc = sensor.GetAccelerometer();
```

Same bus, same unit (g), same `Vector3`, same disposal. The rest of your application, the filtering, the tilt maths, the thresholds, doesn't change. The ranges differ: the LSM6DSL example uses ±2 g, while the MPU6886 uses its default ±8 g. In the current MPU6886 driver, the conversion factor remains fixed at ±8 g even if the configured scale changes, so keep that default for correct readings.

### Make it truly a one-line change

If you want the swap to really touch one place, hide the sensor behind your own small interface:

```csharp
public interface IAccelerometer
{
    Vector3 Read();
}

public class Mpu6886Reader : IAccelerometer
{
    private readonly Mpu6886AccelerometerGyroscope _sensor;

    public Mpu6886Reader(I2cDevice device) => _sensor = new Mpu6886AccelerometerGyroscope(device);

    public Vector3 Read() => _sensor.GetAccelerometer();
}

public class Lis3DhReader : IAccelerometer
{
    private readonly Lis3Dh _sensor;

    public Lis3DhReader(I2cDevice device) => _sensor = Lis3Dh.Create(device);

    public Vector3 Read() => _sensor.Acceleration;
}
```

Your application only knows `IAccelerometer`. Going from a prototype on a cheap breakout to the sensor soldered on the final board becomes a change in one line, where the reader is created. It also makes your logic easy to [unit test](/test-the-logic-then-test-the-device/) with a fake reader.

A word of caution: units differ in a few places. Most drivers return **g**, but the **[BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055)** returns m/s² by default (switchable to mg through its `Units` property). Despite its README saying g, the current [MPU9250 family](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) implementation applies a 9.807 m/s² gravity factor to `GetAccelerometer()`; when `SampleRateDivider` is zero, divide by 9.807 to obtain g. Its implementation also divides the result by `1 + SampleRateDivider`, so verify scaling if changing that setting. The [ADXL343](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl343) sample prints raw values. Always check the driver documentation and implementation, and convert once at the edge of your code.

## Calibration and the other useful features

Aligned APIs don't mean identical features. Each driver exposes what its chip does best. Here are the ones worth knowing.

### Calibrating the offset

**[MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) and [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270)**: `Calibrate(iterations)` averages gyroscope readings while the board stays still and flat, and writes gyroscope offsets into the chip registers. The values are applied automatically afterwards; this does not calibrate accelerometer bias.

```csharp
Debug.WriteLine("Keep the sensor still...");
var offset = imu.Calibrate(1000);
Debug.WriteLine($"Offsets X:{offset.X} Y:{offset.Y} Z:{offset.Z}");
```

⚠ The offset registers are cleared on reboot. Persist the returned offsets (a file, for example), and restore them after initialization if you don't want to recalibrate every time:

```csharp
// savedOffset is the Vector3 previously returned by Calibrate.
mpu6886.GyroscopeOffset = savedOffset;
// Or, for a BMI270:
bmi270.SetGyroscopeOffset(savedOffset);
```

**[MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) family**: `CalibrateGyroscopeAccelerometer()` calibrates both at once and exposes `AccelerometerBias` and `GyroscopeBias`. The magnetometer has its own `CalibrateMagnetometer()` where you move the sensor in all directions. It also has a **self-test** (`RunGyroscopeAccelerometerSelfTest()`) to check the chip is healthy.

```csharp
mpu9250.CalibrateGyroscopeAccelerometer();
Debug.WriteLine($"Acc X bias = {mpu9250.AccelerometerBias.X}");
Debug.WriteLine($"Acc Y bias = {mpu9250.AccelerometerBias.Y}");
Debug.WriteLine($"Acc Z bias = {mpu9250.AccelerometerBias.Z}");
```

**[ADXL357](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl357)**: calibrate the acceleration by averaging a number of samples taken at a given interval.

```csharp
int calibrationBufferLength = 10;
int calibrationInterval = 100; // ms
await sensor.CalibrateAccelerationSensor(calibrationBufferLength, calibrationInterval).ConfigureAwait(false);
```

**[BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055)**: it calibrates itself continuously. You check the status, and only the magnetometer really needs your help (wave the sensor in the air, like with your phone). You can also read and write the calibration data of each sensor to restore it later.

```csharp
var status = bno055Sensor.GetCalibrationStatus();
while ((status & CalibrationStatus.MagnetometerSuccess) != CalibrationStatus.MagnetometerSuccess)
{
    Thread.Sleep(200);
    status = bno055Sensor.GetCalibrationStatus();
}

Vector4 calib = bno055Sensor.GetAccelerometerCalibrationData();
bno055Sensor.SetAccelerometerCalibrationData(calib);
```

**[QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658)**: no built-in calibration. Its README states clearly that mounting correction and bias calibration belong in the application. A tiny helper does the job:

```csharp
Vector3 sum = Vector3.Zero;
const int samples = 200;
for (int i = 0; i < samples; i++)
{
    sum += imu.GetAccelerometer();
    Thread.Sleep(10);
}

// Board flat and still: expected reading is (0, 0, 1) g
Vector3 offset = sum / samples - new Vector3(0, 0, 1);
// Later: Vector3 corrected = imu.GetAccelerometer() - offset;
```

### Changing range and rate

Drivers expose range and data-rate options, but verify the conversion for your driver. For example, use the MPU6886's default ±8 g as explained above; the other examples configure the BMI270 and QMI8658:

```csharp
// BMI270
imu.AccelerometerOdr = AccelerometerOutputDataRate.Odr50Hz;

// QMI8658: configure everything in one go
imu.Configure(
    AccelerometerRange.Range8G,
    GyroscopeRange.Range1024Dps,
    OutputDataRate.Odr125Hz,
    OutputDataRate.Odr125Hz);
```

### Wake on motion and low power

For battery projects, polling at full speed is wasteful. The [MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) offers a wake-on-motion mode: the chip sleeps at a very low rate and raises its INT pin when it sees movement. Connect that pin to a GPIO and let your device sleep.

```csharp
mpu9250.SetWakeOnMotion(300, AccelerometerLowPowerFrequency.Frequency0Dot24Hz);
```

The [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) and [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) also have `Sleep()` and `WakeUp()`.

### FIFO and interrupts

When you need a lot of samples without missing any, let the sensor buffer them. The [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) has a 6 KB FIFO and two interrupt pins, and the [MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250) has a FIFO too. You read a batch at once, which reduces the bus traffic and the pressure on your loop timing.

```csharp
imu.EnableFifo(enableAccelerometer: true, enableGyroscope: true, watermarkBytes: 512);
int available = imu.GetFifoByteCount();
SpanByte buffer = new byte[available];
int bytesRead = imu.ReadFifo(buffer);
```

### Step counting and activity recognition

The [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) can count steps and classify the activity (still, walking, running) in hardware:

```csharp
imu.EnableStepCounter(enableActivityRecognition: true);
Debug.WriteLine($"Steps: {imu.GetStepCount()}, activity: {imu.GetActivity()}");
```

### Sensor fusion with the BNO055

The [BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055) runs the fusion algorithm itself. Instead of raw values, you can ask for orientation, quaternion, **linear acceleration** (gravity removed) or **gravity** alone, which saves you from the filtering we discussed in level 3.

```csharp
var orientation = bno055Sensor.Orientation;      // heading, roll, pitch
var linear = bno055Sensor.LinearAcceleration;    // acceleration minus gravity
var gravity = bno055Sensor.Gravity;              // gravity only
var quaternion = bno055Sensor.Quaternion;
```

It also lets you remap the axes if your board is mounted differently, with `GetAxisMap()` and `SetAxisMap()`.

A tip from its documentation: read a vector into a variable first, then use its components. Reading `bno055Sensor.Magnetometer.X`, then `.Y`, then `.Z` triggers three measurements.

## A small project: detect a shake

Let's finish with something useful and sensor independent. Using the `IAccelerometer` idea from above, here's a shake detector:

```csharp
public static void WatchForShake(IAccelerometer accelerometer)
{
    const double threshold = 1.5; // g above or below 1 g

    while (true)
    {
        Vector3 a = accelerometer.Read();
        double magnitude = Math.Sqrt(a.X * a.X + a.Y * a.Y + a.Z * a.Z);

        if (Math.Abs(magnitude - 1.0) > threshold)
        {
            Debug.WriteLine($"Shake detected! ({magnitude:F2} g)");
            Thread.Sleep(500); // simple debounce
        }

        Thread.Sleep(20);
    }
}
```

The vector magnitude is independent of the orientation: at rest it's about 1 g in any position, and it spikes when you shake. It works the same with an [ADXL345](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl345), an [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886) or a [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270). Remember that the ±2 g range will clip a hard shake, so pick ±8 g or ±16 g for this one.

## Choosing your sensor

| If you need... | Look at... |
| --- | --- |
| Simple tilt or motion, low power | [LIS3DH](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis3Dh), [ADXL343](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl343)/[345](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl345) |
| High-g shocks and precise vibration | [ADXL357](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Adxl357) |
| Accelerometer + gyroscope, popular on ESP32 kits | [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886), [MPU6050/6500](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250), [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658), [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) |
| Wearables, steps, gestures, FIFO | [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270) |
| A board you already have (M5Stack, Discovery kit, Waveshare) | The one soldered on it: [MPU6886](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886), [BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270), [LSM6DSL](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm6Dsl), [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658) |
| Orientation without writing fusion code | [BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055) |
| A full 9-axis with a compass | [MPU9250](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250), [LSM9DS1](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm9Ds1), [BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055) |

## Wrap up

You now know what an accelerometer measures, why gravity shows up in your readings, how range, rate, bias and noise affect your data, and how to use all the supported sensors in .NET nanoFramework. Same pattern everywhere: a bus device, a range, a `Vector3`. Add calibration when precision matters, and use the chip features (FIFO, wake on motion, fusion) when your product needs them.

Ready to try? Grab a sensor, install its NuGet package, and read the code in the [nanoFramework.IoT.Device](https://github.com/nanoframework/nanoFramework.IoT.Device) repository. Questions or a sensor to add? Come and say hello on [Discord](https://discord.gg/gCyBu8T), and tell us what you built with it! 🚀
