# Agents Guide

## Code Style Preferences

- Prefer smaller, modular files over large monolithic files
- Keep components loosely coupled
- Extract reusable views into their own files
- One primary view per file when possible

## TestFlight

Run `./testflight.sh` on the Mac mini. It uses fastlane and needs no prompts. Read "Building on this Mac instead" in `docs/testflight-ci.md` first.

## Device testing (MobAI)

MobAI is the only tool for driving simulators, emulators and phones in this project. Do not use agent-device, Cloud Sim, or direct `simctl` and `adb` input commands.

- Read the MCP resource `mobai://reference/device-automation` before driving a device, and `mobai://reference/testing` before editing a `.mob` file.
- Use `list_devices` to pick a device, then `execute_dsl` for actions. Read the screen with the UI tree before using screenshots.
- App ID: `Josh-Birdwell.Gather-Bible`.
- Build and install: build the `Gather Bible` scheme for an iOS simulator with `xcodebuild`, then install the `.app` with MobAI `install_app`.
- Smoke tests are in `tests/mobai/`. After changing the app, run `smoke.mob` with `test_run` on a simulator and report the result.
- When you add or change a main screen, update the smoke test in the same pull request.
