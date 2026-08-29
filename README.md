# AI Training Simulation (`mod_aitrainingsim`)

## Summary

An activity module for Moodle that creates immersive, AI-generated workplace scenario simulations.

## Description

An activity module for Moodle that creates immersive, AI-generated workplace scenario simulations.

## Features

- AI-generated branching scenarios (GPT-4o) from a single teacher prompt
- DALL-E 3 scene painting for every decision step
- Split-screen simulation player with free-text response evaluation
- Skill radar debrief after completion
- Moodle gradebook integration — simulation scores pushed automatically
- Standard Moodle activity completion conditions
- Full GDPR Privacy API provider

## Requirements

- Moodle 4.4 – 5.3
- PHP 7.4+
- localaiconfig — provides OpenAI API key and LMS Labs credit metering
- LMS Labs AI credits (consumed per simulation generation)
- Outbound HTTPS to OpenAI API endpoints

## Installation

- Download the ZIP from lms-labs.com → Plugins → AI Training Simulation
- Moodle → Site administration → Plugins → Install plugins → upload ZIP
- Ensure localaiconfig is installed and OpenAI API key is configured
- Add the activity to any course, configure the scenario settings, save

## Current Release

Version 1.1.5 republishes the reviewed authoritative source under a new immutable tag because the historical tag contained a different source tree. There are no functional changes in this release.

## Licence

GNU GPL v3 or later.
