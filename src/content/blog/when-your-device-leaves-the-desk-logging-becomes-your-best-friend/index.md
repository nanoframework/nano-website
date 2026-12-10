---
title: "When your device leaves the desk, logging becomes your best friend"
description: "Familiar logging APIs, flexible outputs and useful diagnostics for .NET nanoFramework devices. Part 7 of an 8-post series on engineering fundamentals."
author: laurent-ellerbach
date: 2026-12-11
tags: [tooling, engineering]
cover: ./logging-evidence.png
coverAlt: "A deployed C# device sends informational, warning and error events through a shared logging API to debug, serial, stream or Syslog outputs. Useful context, bounded resources and no secrets guide the design."
---

So far, we've explored [code quality](/small-devices-serious-engineering-code-quality-in-nanoframework/), [developer experience](/embedded-development-shouldn-t-mean-starting-from-scratch/), [repeatable builds and releases](/ci-cd-and-dependency-management/), [security foundations](/security-is-foundation-not-last-minute-feature/), [testing](/test-the-logic-then-test-the-device/), and [documentation](/documentation-is-part-of-the-platform/). In this seventh article, we're following the device into deployment: how do you understand its behavior when the debugger is no longer attached?

On your bench, the debugger is one click away. Once deployed, your device might be in an enclosure, on another site, behind a flaky network. And when it misbehaves, "it stopped working" is not a lot to go on. 🕵️

Observability starts with a simple idea: make useful evidence available. .NET nanoFramework offers a logging ecosystem so you don't have to invent your own approach in every project.

## Familiar API, small hardware

The [nanoFramework.Logging repository](https://github.com/nanoframework/nanoFramework.Logging) documents APIs based on the Microsoft.Extensions.Logging concepts: loggers, factories and severity levels. If you're a .NET developer, it should feel like home.

An informational event, a warning and an error mean different things, and your code benefits from saying so consistently. But a microcontroller isn't a server. Logging still has to fit the memory, processing, storage and communication budget of the device. Familiar model, embedded reality.

## Pick the output that fits

The ecosystem comes with several packages:

- [nanoFramework.Logging](https://www.nuget.org/packages/nanoFramework.Logging/): debug output
- [nanoFramework.Logging.Serial](https://www.nuget.org/packages/nanoFramework.Logging.Serial/): serial output
- [nanoFramework.Logging.Stream](https://www.nuget.org/packages/nanoFramework.Logging.Stream/): any stream
- [nanoFramework.Logging.Syslog](https://www.nuget.org/packages/nanoFramework.Logging.Syslog/): Syslog

Each fits a different moment in a device's life. Debug output while you develop. Serial when a technician is plugged in locally. A stream when logs go to suitable storage or another destination. Syslog when you want central collection and your deployment supports it. And if none of those match, the repository documents how to build a custom logger from the same interfaces. Your logging calls stay the same.

Want to write a morse code logging using a LED with the same API? It's obviously possible as well!

## Good logs are a design decision

A logger can't know what you'll need during an incident. That part is on you.

Say a device keeps reconnecting to a service. Useful logs record the attempt, the kind of failure, the retry delay and the recovery. A hundred lines saying "error" help nobody. Boundaries matter too. Never write credentials, tokens, private keys or needless personal data into diagnostics. Don't let a noisy retry loop eat your resources. Cap persistent storage, and plan for the network being down. 📉

These are application decisions, not reasons to skip logging.

## A foundation, not the whole building

Real observability may also need metrics like restart counts, free memory, connection health and business-level success rates, plus collection, retention and alerting. The logging packages don't deliver that whole operational stack, and they don't pretend to. Those are metrics you can collect and send using the API.

What you get is a consistent starting point. Compared with scattered debug lines and one-off serial messages, shared concepts make device behavior easier to describe and diagnostics easier to evolve. That's a big deal when a prototype becomes a product and somebody other than the original author has to figure out what went wrong.

**Good logging isn't about producing more text. It's about keeping the evidence you'll need.**
