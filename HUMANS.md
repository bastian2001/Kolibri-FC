# Onboarding

## Intro

This is a flight controller project, based on the RP2350 (a.k.a. Raspberry Pi Pico 2). This is repo is made up of two parts: the firmware and the configurator. The firmware is running on the RP2350, written in C++. The configurator is a Tauri project with a Vue frontend, written in Vue/TS.

## Firmware

### Entry point

main.cpp serves as the entry point. It houses the `setup()` and `loop()` functions.

## Configurator
