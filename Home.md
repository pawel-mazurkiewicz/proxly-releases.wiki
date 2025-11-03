<img width="512" height="768" alt="proxly_market2_smaller" src="https://github.com/user-attachments/assets/c612ef71-8ed0-43c1-9323-c664161b8e1b" />

# Welcome to Proxly!

Proxly is a macOS application designed to intercept and process URLs based on user-defined rules. It integrates with the system menu bar and is aware of macOS Focus Modes to offer a seamless user experience.

# Proxly Features

## URL Redirection
- Intercepts URLs (HTTP/HTTPS) and processes them according to customizable rules.

## Advanced Rule Engine
- **Domain-based**: Route URLs based on flexible domain patterns (exact matches, wildcards, and regex) with support for multiple domains per rule.  
- **Focus Mode-based**: Adapt behavior based on the current macOS Focus Mode (e.g., block distracting sites during "Work" focus) with domain constraints.  
- **Time-based**: Activate rules only during specific times of the day with domain constraints.  

All the Rule types support **Opener Constraint (Source App Routing)**: Route URLs differently based on which application opened the link (e.g., different browser for links from Slack vs. email) as well as multiple domains for further customization of your rules.

## Enhanced Browser Management
- Automatically detects installed browsers on your system including **Comet browser support**.  
- Browser profiles support for **Chrome, Edge, Firefox, Brave, and Comet**.  
- Custom launch arguments for advanced browser configuration.  
- **"Show Browser Chooser"** as a rule action for manual selection.

## Browser Extension Support
- Compatible with browser extensions via **proxly://** URL scheme for seamless integration.

## iCloud Sync
- CloudKit synchronization to keep rules in sync across your Apple devices with conflict detection.

## Trial & Licensing System
- 7 day free trial

## Menu Bar Integration
- Provides quick access to enable/disable Proxly and open settings.

## Rule Prioritization
- Set priority for rules to handle overlapping conditions.

## Import/Export
- Rule import and export functionality for backup and sharing.

## Localization
- Available in **English, German, Spanish, French, Italian, Dutch and Polish**.

## Modern UI
- Built with **SwiftUI**, supporting both Light and Dark modes with enhanced accessibility features.

## Accessibility
- Built with accessibility in mind from the start, supporting localized **VoiceOver** and **High Contrast mode**.

## Handoff/AirDrop Support
- Open links from your other Apple devices on your computer while utilizing rules you have created.