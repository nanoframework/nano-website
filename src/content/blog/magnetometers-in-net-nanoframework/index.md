---
title: "Magnetometers in .NET nanoFramework: from magnetic fields to C#"
description: "Learn how magnetometers measure magnetic fields, build a compass with .NET nanoFramework, and understand calibration, tilt and sensor choices."
author: laurent-ellerbach
date: 2027-01-15
tags: [hardware, engineering]
cover: ./cover.svg
coverAlt: "A compass pointing north beside the title Magnetometers in C#."
---

Last week, we explored [accelerometers](/accelerometers-in-net-nanoframework/): tiny sensors that tell us about motion and tilt. But an accelerometer alone cannot tell north from south. For that, we can add another tiny sensor: a **magnetometer**. 🧭

Your phone uses one for its compass. A robot can use one to maintain a direction, and a connected device can detect changes in a nearby magnetic field. In this article, we'll explore how magnetometers work, the sensors supported by .NET nanoFramework, and how to read and calibrate them in C#.

The article has three reading levels. Stop where you have what you need:

- 🌶️ **[Level 1](#level-1), the 2-minute version**: magnetic fields and what you can measure.
- 🌶️🌶️ **[Level 2](#level-2), the practical version**: units, range, heading and calibration.
- 🌶️🌶️🌶️ **[Level 3](#level-3), the deep dive**: sensor physics, tilt and interference.

Then we'll put the theory to work with [supported sensors](#supported-sensors), code and a small compass project.

<a id="level-1"></a>

## 🌶️ Level 1: what is a magnetometer?

A magnetometer measures a **magnetic field**. A three-axis sensor reports its strength and direction along the sensor's X, Y and Z axes. Together, those three numbers form a vector.

Earth has a magnetic field, so a magnetometer can act as an electronic compass. But it measures the **total field at the sensor**: Earth, nearby magnets, steel, motors and electric currents all contribute. It does not magically know which part comes from Earth.

| You want to... | You use... |
| --- | --- |
| Point a level robot toward magnetic north | The horizontal magnetic-field direction |
| Detect a magnet approaching a device | A change in the measured field |
| Measure orientation while a device tilts | Magnetometer plus accelerometer, often with a gyroscope |
| Investigate interference from motors or wiring | Measurements with equipment on and off |

A magnetometer is not a GPS: it can help estimate **heading**, but it does not tell you where you are. An accelerometer gives a gravity reference for tilt; a gyroscope measures angular velocity. Combining all three gives a nine-axis IMU more information than any sensor alone.

<a id="level-2"></a>

## 🌶️🌶️ Level 2: the numbers that matter

### Units and Earth's field

Magnetic flux density is often expressed in **microtesla** (µT), **gauss** (G), or **milligauss** (mG). Here, G means gauss, not the acceleration unit g!

**1 G = 100 µT = 1,000 mG**, so **1 µT = 10 mG**. Earth's total field is roughly 25–65 µT, varying by location. Its vertical and horizontal components also vary. Nearby objects can make your reading quite different.

Driver APIs do not all use the same units. Check the binding and convert before sharing thresholds or calibration data between sensors.

### Range, resolution and rate

The **range** is the field a sensor can measure before saturating. For a fixed output resolution, increasing the range generally makes each digital step larger. Choose enough headroom for your environment without giving away unnecessary sensitivity. A strong magnet close to the sensor can saturate it even when the expected Earth field is small.

**Output data rate** is the number of measurements produced per second. A slow compass can use a modest rate; a fast-changing field needs a higher one, a suitable sensor bandwidth and a fast enough application loop. Reading faster than the sensor updates can repeat a sample. Averaging reduces some noise but adds latency.

### Magnetic north is not true north

A magnetic compass points toward **magnetic north**, not geographic north. The angle between them, **declination**, depends on location and changes over time. With east-positive declination, true heading is magnetic heading plus declination, wrapped to 0–360°. Use a current local value, for example from [NOAA's magnetic field calculators](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml). Do not use a fixed value for devices deployed around the world.

### Calibration and the environment

Sensors have offsets, and nearby materials change the field. Calibrate with the sensor mounted in its **final assembly**: screws, battery, enclosure and wiring matter. Rotate the device slowly in many orientations, away from moving metal and magnets. A figure eight can help, but make sure all three axes see a wide range of orientations.

Repeat or validate calibration if the assembly or its magnetic environment changes. Calibration cannot reliably remove a field that changes with motor current or a moving piece of steel.

<a id="level-3"></a>

## 🌶️🌶️🌶️ Level 3: inside the chip

### How does it sense a field?

There are several magnetic-sensing technologies, including Hall-effect and magnetoresistive sensors. In a Hall sensor, a magnetic field changes the voltage across a conductor carrying current. In a magnetoresistive sensor, a field changes the electrical resistance of a sensitive structure. Electronics measure these changes and turn them into digital axis values. The exact design, compensation and noise characteristics depend on the chip.

### Hard iron and soft iron

Imagine plotting readings while rotating a sensor through a constant field. In an ideal two-dimensional slice they form a circle centred on zero:

![Three illustrative magnetic-field plots: a centred circle, an offset circle from hard iron, and an offset ellipse from soft iron.](./calibration.svg)

- **Hard-iron effects** add an approximately fixed field, shifting the centre. Permanent magnets and magnetized parts are common sources. Subtracting an estimated offset can correct this component.
- **Soft-iron effects** distort the field, producing an ellipse in a two-dimensional plot or an ellipsoid in three dimensions. A full correction may need a scale and cross-axis matrix, not just a bias vector.

For a simple hard-iron estimate, collect a representative 3D set and take `(max + min) / 2` for each axis. That estimate is only as good as the orientation coverage and stable environment. A rotated 2D circle alone is not enough for full 3D calibration; neither is an offset-only correction a complete soft-iron calibration. Validate the corrected measurements and compare heading against a known reference.

### Tilt and heading

Earth's field generally has a vertical component. When a board tilts, that component moves into its X and Y measurements, so a flat-board compass becomes inaccurate. Tilt compensation uses a gravity estimate to project the field onto the horizontal plane. During rapid acceleration, gravity is harder to isolate, so orientation fusion with a gyroscope can help. A magnetically disturbed field can still corrupt the result.

For a **level** board, after calibration and axis remapping, the magnetic field's horizontal components are enough for a simple heading. This illustration and the example below use **+X forward, +Y right**:

![A level board facing magnetic north has a positive X field; when facing east, magnetic north is to its left and Y is negative.](./field-heading.svg)

The sign and axis order in a compass formula depend on the chip and how you mount it. Verify north, east, south and west against a trusted reference before relying on the result.

### Pitfalls to know about

- **Axes and mounting.** Sensor axes may not match your product's forward and right. Remap signs and axes before computing heading.
- **Declination and inclination.** Declination corrects magnetic to true north. Inclination describes the field's downward or upward tilt; it is not the same correction.
- **Interference.** Current-carrying wires, speakers and steel can overwhelm the weak Earth field. Keep the sensor away from them and compare readings with motors on and off.
- **Bad geometry.** Near a magnetic pole the horizontal component is weak, making heading noise much worse.
- **Re-reading properties.** Store a complete vector before using its components; some properties trigger a new bus read each time.

<a id="supported-sensors"></a>

## The magnetometers supported by .NET nanoFramework

The [nanoFramework.IoT.Device repository](https://github.com/nanoframework/nanoFramework.IoT.Device) provides these bindings. Interfaces below describe the **binding**, not necessarily every interface the chip supports. Magnetometers may be standalone, part of an IMU, or connected behind another sensor.

| Sensor | Interface | What to know | Package |
| --- | --- | --- | --- |
| [AK8963][ak] | I2C | Standalone or behind the MPU9250; calibration and µT readings | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Ak8963/) |
| [BMM150][bmm] | I2C | Standalone or via the BMI270 auxiliary bus on M5Stack CoreS3; calibration | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bmm150/) |
| [HMC5883L][hmc] | I2C | Raw direction vector and a simple heading property | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Hmc5883l/) |
| [LIS2MDL][lis2] | I2C | Three-axis magnetic sensor and temperature | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lis2Mdl/) |
| [LIS3MDL][lis3] | I2C | Selectable range and rate; also on the B-L475E-IOT01A | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lis3Mdl/) |
| [LSM9DS1][lsm9] | I2C | Nine-axis IMU; magnetometer has its own class and I2C address | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Lsm9Ds1/) |
| [MPU9250][mpu] | I2C | Nine-axis IMU using an AK8963; MPU6050 and MPU6500 do **not** contain a magnetometer | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Mpu9250/) |
| [BNO055][bno] | I2C | Nine-axis IMU with sensor fusion, orientation and calibration status | [NuGet](https://www.nuget.org/packages/nanoFramework.Iot.Device.Bno055/) |

The [BMI270][bmi] itself has an accelerometer and gyroscope, **not** a magnetometer; its binding can bridge to a separate BMM150 on supported boards. Check each binding's README and your board schematic for wiring, address selection, power and supported features.

Here's an [HMC5883L][hmc] magnetometer breakout, with the sensor mounted on the small blue board:

![An HMC5883L magnetometer breakout board with its sensor chip and connection pins.](./hmc5883l-sensor.jpg)

## Using one: the basic recipe

1. Install the sensor's NuGet package.
2. Connect power, ground, SDA and SCL according to your breakout and board documentation; check logic voltage and I2C pull-ups. On ESP32, configure the pins using [`nanoFramework.Hardware.Esp32`](https://docs.nanoframework.net/api/nanoFramework.Hardware.Esp32.html). Other targets typically use the firmware's preset I2C pins.
3. Create an [`I2cDevice`](https://docs.nanoframework.net/api/System.Device.I2c.I2cDevice.html), create the driver, and choose a suitable range and rate.
4. Read a complete vector, calibrate it for your assembly, and interpret it in the right coordinate frame.

Here is an example with the [LIS3MDL][lis3] on the B-L475E-IOT01A. The board uses address `0x1E` and the sample uses bus 2; verify your firmware's bus mapping. A separate breakout may instead use `DefaultI2cAddress` (`0x1C`).

```csharp
using System.Device.I2c;
using System.Diagnostics;
using System.Numerics;
using System.Threading;
using Iot.Device.Lis3Mdl;

I2cConnectionSettings settings = new(2, Lis3Mdl.SecondaryI2cAddress);
using Lis3Mdl sensor = new(I2cDevice.Create(settings));
sensor.MagneticInductionScale = MagneticInductionScale.Scale04G;
sensor.DataRate = DataRate.Rate10Hz;

while (true)
{
    Vector3 field = sensor.MagneticField;
    Debug.WriteLine($"X: {field.X:F1} mG, Y: {field.Y:F1} mG, Z: {field.Z:F1} mG");
    Thread.Sleep(1000);
}
```

The values are in **milligauss**. Turn the board and watch the components change; the total magnitude should be approximately stable in a stable environment, although uncorrected offsets and distortion affect it. Don't expect one fixed vector: location, orientation and nearby objects all matter.

For an external module on ESP32, configure the pins **before** creating the device, as shown in the [binding documentation][lis3]. Check the actual pin, supply and address requirements of your module. `Vector3` comes from [`System.Numerics`](https://docs.nanoframework.net/api/System.Numerics.html).

## Changing sensor: similar ideas, different details

Many bindings give you a three-axis reading, but they do **not** share one universal API or unit. For example:

```csharp
// LIS3MDL: milligauss
Vector3 fieldMg = lis3mdl.MagneticField;
Vector3 fieldMicrotesla = fieldMg / 10.0;

// LSM9DS1 magnetometer: gauss
Vector3 fieldGauss = lsm9ds1.MagneticInduction;
Vector3 fieldMicrotesla2 = fieldGauss * 100.0;
```

The [AK8963][ak] exposes `ReadMagnetometer()` in µT; the [MPU9250][mpu] binding exposes its magnetometer through the same-named method. The [BNO055][bno] exposes `Magnetometer` in µT. The [HMC5883L][hmc] `DirectionVector` contains **raw counts**, not µT; its `Heading` is computed from X and Y without tilt or application-specific calibration.

The [LIS2MDL][lis2] README describes `MagneticField` in milligauss, but the current implementation returns the raw register values without applying the datasheet sensitivity. Verify the driver version and scaling before treating that vector as a physical field. Likewise, inspect the [BMM150][bmm] driver's compensation and validate its readings before assuming they are interchangeable with another driver.

You can keep your application independent of the sensor by defining your own interface:

```csharp
public interface IMagneticFieldReader
{
    // Calibrated, remapped field in microtesla.
    Vector3 ReadMicrotesla();
}
```

An adapter for each driver should convert units, apply the appropriate calibration and remap axes into the **same product frame**. Construct and dispose each driver at the application boundary. Swapping the adapter is then straightforward, but the wiring, range, timing and calibration still need checking.

## Calibration and other useful features

### Built-in calibration: AK8963 and BMM150

The [AK8963][ak] and [BMM150][bmm] drivers provide `CalibrateMagnetometer()`. While it runs, rotate the assembled device in all directions in a stable environment. These methods estimate offsets; they are not a general soft-iron matrix calibration.

```csharp
// bmm150 is an initialized Bmm150; move it throughout calibration.
bmm150.CalibrateMagnetometer();
Vector3 compensation = bmm150.CalibrationCompensation;
Vector3 field = bmm150.ReadMagnetometer();
```

The BMM150 implementation can skip failed calibration reads, so a completed call alone is not proof of good calibration. Inspect the readings and validate coverage and heading afterwards. Its compensation vector is driver-specific: do not copy it to a different driver as if it were a calibrated µT vector.

For the [MPU9250][mpu], the magnetometer is an AK8963. Its README says to run magnetometer calibration **before** other calibrations and before using the other sensor functions. Calibration state may need to be restored after restarting; see the relevant driver source and sample for its properties and units.

### A fused orientation: BNO055

The [BNO055][bno] combines accelerometer, gyroscope and magnetometer measurements. It exposes a calibration status and fused orientation, as well as the individual field vector:

```csharp
var status = bno055Sensor.GetCalibrationStatus();
bool magnetometerReady =
    (status & CalibrationStatus.MagnetometerSuccess) == CalibrationStatus.MagnetometerSuccess;
Vector3 magneticField = bno055Sensor.Magnetometer;
Vector3 orientation = bno055Sensor.Orientation;
```

The orientation includes heading, roll and pitch; the binding documents heading as `orientation.X`. Use a suitable fusion mode and check calibration status. Move the sensor as instructed by its documentation, and allow for failure or timeout rather than waiting forever. Fusion does not make magnetic interference or local declination disappear.

### Range, rate and data-ready

The [LIS3MDL][lis3] driver exposes `MagneticInductionScale`, `DataRate`, operating modes and `IsDataReady`. Select a range that avoids saturation and a rate appropriate to the application. [`Thread.Sleep`](https://docs.nanoframework.net/api/System.Threading.Thread.html) in a loop controls how often your application reads; it does not itself configure the sensor's sampling rate.

The [BMM150][bmm] and [AK8963][ak] can wait for fresh data with a timeout. The [AK8963][ak] starts in power-down mode, so configure an appropriate measurement mode before waiting for readings. The [BMI270][bmi] auxiliary-bus example requires board-specific power initialization on the M5Stack CoreS3; use the complete sample rather than assuming a directly accessible I2C device.

## A small project: a level digital compass

Here is a reusable heading function. It assumes `field` is **calibrated**, the board is **level**, +X points forward, and +Y points right. The coordinates must be remapped first if your sensor is mounted differently.

```csharp
using System;
using System.Numerics;

public static double MagneticHeadingDegrees(Vector3 field)
{
    // Reject an undefined direction rather than reporting north.
    double horizontalSquared = field.X * field.X + field.Y * field.Y;
    if (horizontalSquared < 1e-12)
    {
        throw new ArgumentException("Horizontal magnetic field is too small.", nameof(field));
    }

    double heading = Math.Atan2(-field.Y, field.X) * 180.0 / Math.PI;
    return heading < 0 ? heading + 360.0 : heading;
}
```

For example, `(X, Y) = (1, 0)` gives 0°; `(0, -1)` gives 90°. These are **magnetic** headings. To obtain true heading, add your east-positive local declination and wrap the result to 0–360°. The tiny numerical guard only prevents an undefined calculation; choose a larger, unit-aware minimum for your application because a weak or disturbed horizontal field can still produce an unreliable heading.

Connect this function to the `IMagneticFieldReader` adapter above. Test all four cardinal directions, then tilt the device: you should see why a level-only formula is not a tilt-compensated compass. For a device that can tilt, use a validated orientation-fusion implementation or an appropriate fused sensor.

## Choosing your sensor

| If you need... | Look at... |
| --- | --- |
| A simple digital compass | [HMC5883L][hmc], with attention to raw values, mounting and calibration |
| A separate low-power magnetic sensor | [LIS3MDL][lis3] or [LIS2MDL][lis2], after checking driver scaling |
| A magnetometer already in an IMU | [MPU9250][mpu], [LSM9DS1][lsm9] or [BNO055][bno] |
| Fused orientation from the device | [BNO055][bno] |
| A supported M5Stack CoreS3 setup | [BMM150][bmm] through the [BMI270][bmi] auxiliary bus |

## Wrap up

Magnetometers measure a field vector, not north in isolation. Turn that vector into a useful compass by understanding your axes, units, calibration, tilt and declination. .NET nanoFramework gives you several bindings to start with; a small adapter can keep the rest of your application independent of a particular sensor.

Explore the [device repository](https://github.com/nanoframework/nanoFramework.IoT.Device), try a sensor alongside the [accelerometer examples](/accelerometers-in-net-nanoframework/), and share what you build on [Discord](https://discord.gg/gCyBu8T)! 🚀

[ak]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Ak8963
[bmm]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmm150
[hmc]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Hmc5883l
[lis2]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis2Mdl
[lis3]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lis3Mdl
[lsm9]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Lsm9Ds1
[mpu]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Mpu9250
[bno]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bno055
[bmi]: https://github.com/nanoframework/nanoFramework.IoT.Device/tree/main/devices/Bmi270
