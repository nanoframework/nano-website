---
title: "Gyroscopes in .NET nanoFramework: from rotation to C#"
description: "Learn how gyroscopes measure rotation, explore supported .NET nanoFramework sensors, and use calibration and C# to work with angular rates."
author: laurent-ellerbach
date: 2027-01-22
tags: [hardware, engineering]
cover: ./cover.svg
coverAlt: "A circuit board surrounded by rings and a curved arrow, beside the title Gyroscopes in C#."
---

Over the last two weeks, we explored [accelerometers](/accelerometers-in-net-nanoframework/) and [magnetometers](/magnetometers-in-net-nanoframework/). One measures acceleration, the other measures magnetic fields. Now let's complete the trio with a sensor that tells us **how quickly something turns**: the gyroscope. 🔄

A phone uses one to track rotation. A robot can detect a turn, and a camera can compensate for small movements. In this article, we'll look at how gyroscopes work, which ones .NET nanoFramework supports, and how to read and calibrate them in C#.

The article has three reading levels. Stop where you have what you need:

- 🌶️ **[Level 1](#level-1), the 2-minute version**: what a gyroscope measures.
- 🌶️🌶️ **[Level 2](#level-2), the practical version**: units, range, sample rate and drift.
- 🌶️🌶️🌶️ **[Level 3](#level-3), the deep dive**: MEMS sensors, integration and sensor fusion.

Then we'll put the theory to work with [supported sensors](#supported-sensors), code and a small rotation detector.

<a id="level-1"></a>

## 🌶️ Level 1: what is a gyroscope?

A gyroscope measures **angular velocity**, also called **angular rate**: how fast something rotates. A three-axis gyroscope reports the rate around its X, Y and Z axes as a vector. The sign indicates the direction of rotation according to the sensor's axis convention.

For example, rotate around one axis at 90 degrees per second for half a second and you've turned approximately 45 degrees. Stop turning and the rate goes back near zero, even though your board is now facing a different direction.

![A board rotates around the Z axis. A rate of 90 degrees per second sustained for half a second produces a 45-degree turn; when rotation stops, the rate returns near zero.](./rotation-rate.svg)

| You want to... | You use... |
| --- | --- |
| Detect that a device is turning | Angular rate above a threshold |
| Estimate a short turn | Angular rate integrated over time |
| Stabilize a platform | Fast rotation feedback, combined with a suitable control system |
| Estimate orientation | Gyroscope plus an accelerometer and, when needed, a magnetometer |

A gyroscope alone is **not an absolute compass** and doesn't directly report a permanent angle. An IMU combines sensors: the gyroscope sees rotation, the accelerometer helps estimate gravity and tilt, and the magnetometer can provide a magnetic heading reference.

<a id="level-2"></a>

## 🌶️🌶️ Level 2: the numbers that matter

### Degrees per second and radians per second

Angular rate is commonly expressed in **degrees per second** (°/s, also written dps) or **radians per second** (rad/s). A full turn is 360° or 2π radians, so multiply °/s by π/180 to get rad/s. These are rates, not angles.

Drivers can use different units and coordinate conventions. Check the binding and convert once at the edge of your application. If a board is mounted sideways, remap axes and signs before interpreting its readings as roll, pitch or yaw.

### Range and resolution

The full-scale range is the fastest rotation a sensor can report, such as ±250 or ±2,000 °/s. Faster motion can **clip** the reading, losing information. With the same output resolution, a larger range usually gives coarser steps. Choose enough headroom for the fastest expected motion while retaining useful sensitivity.

The [QMI8658][qmi], for example, has different range steps from many other IMUs: its binding supports up to ±2,048 °/s. Check the actual sensor and driver rather than assuming every enum has the same values.

### Output data rate and bandwidth

The **output data rate** (ODR) is the number of readings a sensor produces per second; bandwidth describes the frequency content that gets through its measurement path. A higher ODR does not automatically mean a wider useful bandwidth. Choose both for your motion and use appropriate filtering before sampling to reduce aliasing.

Polling at 10 Hz cannot capture all the detail from a sensor producing hundreds of samples per second. A data-ready signal or a FIFO can help, when the particular binding exposes one. A FIFO still has finite capacity: read it fast enough to avoid overflow.

### Bias, noise and temperature

An ideal stationary gyroscope reads zero. A real one may report a small nonzero rate: **bias**. Noise causes readings to jitter, and both the bias and other characteristics can change with temperature. A stationary calibration can estimate the offset, but it does not eliminate all noise or temperature drift.

Why does a tiny bias matter? When a rate is integrated into an angle, the error accumulates. A constant 0.5 °/s offset produces **30° of angle error in one minute**.

![A graph comparing a flat ideal angle with angle drifting upward because of a constant gyroscope bias.](./bias-drift.svg)

<a id="level-3"></a>

## 🌶️🌶️🌶️ Level 3: inside the chip

### How does a MEMS gyroscope work?

Many modern gyroscopes are **MEMS** (Micro-Electro-Mechanical Systems). Tiny structures etched into silicon vibrate in a controlled way. When the sensor rotates, the moving structures experience a Coriolis effect in the rotating frame. This produces a small secondary motion that the electronics measure and convert into a digital angular-rate reading.

Think of it as sensing how rotation changes a vibrating structure's motion, not as a miniature spinning toy gyroscope. The details vary between sensor designs, but all still have to contend with noise, bias and real-world mounting effects.

### From rate to angle

For a single fixed axis, a simple approximation is:

```text
change in angle ≈ angular rate × elapsed time
```

In a stream of samples, add up the changes using the **actual elapsed time** between samples. If the rate changes rapidly, sampling too slowly misses motion. A delay, repeated sample, clipped reading or missed FIFO data also makes the estimate less accurate.

Even with good timing, integration accumulates errors. An initial angle is required, and a constant offset produces a steadily growing error. For arbitrary three-dimensional motion, treating the integrated X, Y and Z rates as independent Euler angles is not generally correct: rotations interact. Use a suitable orientation algorithm, often based on quaternions, and validate it for your application.

### Why sensor fusion?

Gyroscopes respond well to rapid rotation but integrated angle drifts. An accelerometer gives a gravity reference for roll and pitch when motion permits, but linear acceleration can confuse it. A magnetometer can help constrain heading, but nearby magnetic fields can disturb it. A fusion algorithm combines their strengths and must still handle bad or unavailable measurements.

The [BNO055][bno] offers fused orientation in supported operating modes. Other sensors give you the measurements, leaving fusion to your application. A six-axis accelerometer/gyroscope combination has no independent absolute yaw reference; a magnetometer or another heading reference is needed to constrain long-term yaw.

### Pitfalls to know about

- **Motion during calibration.** Averaging while the device is rotating mistakes motion for bias. Keep the assembled device stationary.
- **Changing temperature.** A bias measured cold may not be valid after warm-up. Validate across the operating range.
- **Mounting and sign.** A chip's native X, Y and Z might not match your product axes. Test the direction of each axis.
- **Timing and clipping.** `Thread.Sleep` is a delay, not a precision sample clock. Check the rate, data-ready behavior and range.
- **Vibration.** Mechanical vibration and filtering can affect measurements; verify performance on the actual device.
- **Reading components separately.** Read a complete vector once before using X, Y and Z: separate property accesses can trigger different measurements.

<a id="supported-sensors"></a>

## The gyroscopes supported by .NET nanoFramework

The [nanoFramework.IoT.Device repository](https://github.com/nanoframework/nanoFramework.IoT.Device) provides these gyroscope-containing bindings. The interface column describes the **binding**, not necessarily every bus supported by the silicon.

| Sensor | Interface | What to know | Package |
| --- | --- | --- | --- |
| [LSM6DSL][lsm6] | I2C | Accelerometer and gyroscope; on the B-L475E-IOT01A | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lsm6Dsl/) |
| [LSM9DS1][lsm9] | I2C | Accelerometer and gyroscope, with a separate magnetometer class | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lsm9Ds1/) |
| [MPU6050 / MPU6500 / MPU9250][mpu] | I2C | Accelerometer and gyroscope; only the MPU9250 adds a magnetometer | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Mpu9250/) |
| [MPU6886][mpu6886] | I2C | Accelerometer and gyroscope; used on the M5StickC Plus | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Mpu6886/) |
| [BMI270][bmi] | I2C | Accelerometer and gyroscope, FIFO, interrupts and step counting; used on M5Stack CoreS3 | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bmi270/) |
| [QMI8658][qmi] | I2C | Accelerometer and gyroscope with configurable rates and ranges; used on Waveshare ESP32-S3 boards | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Qmi8658/) |
| [BNO055][bno] | I2C | Accelerometer, gyroscope and magnetometer, with sensor fusion | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bno055/) |

Check each binding's README and your board schematic for wiring, address, power and supported driver features. A sensor's capabilities do not imply that every feature is exposed in its binding.

Here's an example of an [MPU9250][mpu] breakout, which includes a gyroscope, connected to an ESP32 over I2C:

![Wiring diagram of an MPU9250 IMU breakout connected to an ESP32 over I2C.](./mpu9250-wiring.png)

## Using one: the basic recipe

1. Install the sensor's NuGet package.
2. Connect power, ground, SDA and SCL according to your board and breakout documentation. Check voltage compatibility and I2C pull-ups. On ESP32, configure the pins with [`nanoFramework.Hardware.Esp32`](https://docs.nanoframework.net/api/nanoFramework.Hardware.Esp32.html) before creating the bus device; other targets typically use firmware-preset pins.
3. Create an [`I2cDevice`](https://docs.nanoframework.net/api/System.Device.I2c.I2cDevice.html), create the driver and select an appropriate range and rate.
4. Read a complete angular-rate vector. Check its units, axes and stationary bias.

Here's an example with the [LSM6DSL][lsm6] on the B-L475E-IOT01A. The sensor is on the board's I2C bus at `0x6A`; the binding sample uses bus 2. Verify your firmware's mapping.

```csharp
using System.Device.I2c;
using System.Diagnostics;
using System.Numerics;
using System.Threading;
using Iot.Device.Lsm6Dsl;

I2cConnectionSettings settings = new(2, Lsm6Dsl.DefaultI2cAddress);
using Lsm6Dsl sensor = new(I2cDevice.Create(settings));
sensor.AngularRateScale = AngularRateScale.Scale0250Dps;

while (true)
{
    Vector3 rate = sensor.AngularRate;
    Debug.WriteLine($"X: {rate.X:F2} °/s, Y: {rate.Y:F2} °/s, Z: {rate.Z:F2} °/s");
    Thread.Sleep(100);
}
```

Keep the board still: the rates should be near zero, not necessarily exactly zero. Turn it slowly around one axis, stop, and turn the other way. Observe which component changes and its sign. The delay makes this a simple display loop, not a guarantee of capturing every sensor sample.

The vector comes from [`System.Numerics`](https://docs.nanoframework.net/api/System.Numerics.html). For an external module on ESP32, configure the actual pins and address for your hardware before creating the device.

## Changing sensor: similar ideas, different details

Several drivers return a three-axis `Vector3`, but the method names, ranges and configurations differ:

```csharp
// LSM6DSL: degrees per second
Vector3 rate1 = lsm6dsl.AngularRate;

// QMI8658: degrees per second
Vector3 rate2 = qmi8658.GetGyroscope();
```

The [LSM9DS1][lsm9] also exposes `AngularRate`; the [BMI270][bmi] and [MPU6886][mpu6886] expose `GetGyroscope()`. The [BNO055][bno] exposes `Gyroscope`, with degrees per second by default and a configurable unit setting. Read each vector once, check your configured units and map sensor axes to your application frame.

Two important source-level details:

- The current [MPU6886][mpu6886] binding configures ±2,000 °/s by default, but `GetGyroscope()` uses a fixed ±2,000 °/s conversion even if `GyroscopeScale` changes. Keep the default for this driver version unless you independently correct and verify the scaling.
- The [MPU6050 / MPU6500 / MPU9250][mpu] README shows `GetGyroscope()`, but the current source exposes `GetGyroscopeReading()`. Its scale also depends on `SampleRateDivider` for some bandwidth modes. Check the implementation and validate your settings against known motion before relying on its reported rate.

For application portability, define your own small interface:

```csharp
public interface IAngularRateReader
{
    // Product-frame angular rate in degrees per second.
    Vector3 ReadDegreesPerSecond();
}
```

An adapter per binding can handle units, mounting and appropriate bias correction. Construct and dispose the driver at the application boundary. Changing adapters then leaves the application logic familiar, but it doesn't remove the need to verify wiring, timing, range and calibration.

## Calibration and other useful features

### Calibrate while stationary

The [MPU6886][mpu6886] and [BMI270][bmi] bindings expose `Calibrate(iterations)` for the **gyroscope**. Keep the device still for the entire procedure, ideally after it has warmed up under representative conditions. The methods write gyroscope compensation registers; they don't calibrate the accelerometer.

```csharp
// imu is an initialized MPU6886 or BMI270.
Debug.WriteLine("Keep the device still for gyroscope calibration.");
Vector3 offset = imu.Calibrate(1000);
Debug.WriteLine($"Gyro offset: {offset.X}, {offset.Y}, {offset.Z}");
```

The bindings document that their offset registers are cleared on reboot. If you persist an offset and restore it after initialization, use the API for the **same driver and device**:

```csharp
// savedOffset is the Vector3 previously returned by that driver's Calibrate.
mpu6886.GyroscopeOffset = savedOffset;
// Or for a BMI270:
bmi270.SetGyroscopeOffset(savedOffset);
```

These are driver-specific raw compensation values, not interchangeable °/s offsets. Confirm stationary output and behavior after restoration on your hardware; calibration reduces some error but does not guarantee drift-free operation.

The [MPU9250 family][mpu] also exposes `CalibrateGyroscopeAccelerometer()`. Its README instructs users of the MPU9250 magnetometer to calibrate the magnetometer before other sensor calibrations and use. The [QMI8658][qmi] binding does not implement gyroscope calibration, so bias handling belongs in the application.

### Range, rate and fresh data

The [LSM6DSL][lsm6] exposes `AngularRateScale`, `AngularRateOutputDataRate` and `IsAngularRateDataReady`. The [QMI8658][qmi] can configure ranges and rates together:

```csharp
imu.Configure(
    AccelerometerRange.Range8G,
    GyroscopeRange.Range1024Dps,
    OutputDataRate.Odr125Hz,
    OutputDataRate.Odr125Hz);
```

For this binding, configuration stops and restarts the sensors and includes settling delays, so it isn't intended to run for every sample. `ReadAccelerationAndGyroscope` performs a single bus burst, but its sensor updates are asynchronous: it does not promise simultaneous sample timestamps. `IsDataReady` checks readiness for both sensors.

The [BMI270][bmi] binding has a FIFO and interrupt support for collecting batches. Follow its README for frame layout, buffering and interrupt wiring, and make sure your reader keeps up.

### Fused orientation: BNO055

In a suitable fusion mode, the [BNO055][bno] provides orientation as well as a gyroscope vector:

```csharp
Vector3 angularRate = bno055Sensor.Gyroscope;
Vector3 orientation = bno055Sensor.Orientation;
var status = bno055Sensor.GetCalibrationStatus();
```

The binding documents `orientation` as heading, roll and pitch in X, Y and Z. Check the operation mode, units and calibration status, and validate the result in your environment. The raw gyro vector and fused orientation answer different questions: **rate now** versus an **orientation estimate**.

## A small project: detect a rotation

Let's use the [LSM6DSL][lsm6] from the basic example to detect turns around its Z axis. Place this loop after creating and configuring `sensor` as above:

```csharp
const double thresholdDps = 30.0;

while (true)
{
    Vector3 rate = sensor.AngularRate;
    if (rate.Z > thresholdDps)
    {
        Debug.WriteLine($"Positive Z rotation: {rate.Z:F1} °/s");
    }
    else if (rate.Z < -thresholdDps)
    {
        Debug.WriteLine($"Negative Z rotation: {rate.Z:F1} °/s");
    }

    Thread.Sleep(100);
}
```

The threshold is an example, not a universal setting. Measure stationary noise and bias, check the Z-axis direction on your board, and tune the range, sample rate and threshold for your motion. The example reports repeatedly while rotating and can miss brief turns between reads; it does not estimate an angle or detect linear movement. For short events, use a faster sampling strategy and hardware features supported by your binding.

## Choosing your sensor

| If you need... | Look at... |
| --- | --- |
| An accelerometer and gyroscope on a Discovery kit | [LSM6DSL][lsm6] |
| A common six-axis IMU on an existing board | [MPU6886][mpu6886], [BMI270][bmi] or [QMI8658][qmi], depending on the board |
| FIFO and interrupt features in the binding | [BMI270][bmi] |
| A nine-axis IMU with a separate magnetometer | [LSM9DS1][lsm9] or [MPU9250][mpu] |
| Fused orientation from the device | [BNO055][bno] |

## Wrap up

A gyroscope measures **rotation rate**, not an absolute angle. Choose an appropriate range and rate, check your units and axes, and calibrate while still. Integration is useful over short intervals, but bias accumulates; for longer-term orientation, combine sensors and validate the result.

Explore the [device repository](https://github.com/nanoframework/nanoFramework.IoT.Device), revisit the [accelerometer](/accelerometers-in-net-nanoframework/) and [magnetometer](/magnetometers-in-net-nanoframework/) articles, and share what you build on [Discord](https://discord.gg/gCyBu8T)! 🚀

[lsm6]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm6Dsl
[lsm9]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm9Ds1
[mpu]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250
[mpu6886]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu6886
[bmi]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270
[qmi]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Qmi8658
[bno]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055
