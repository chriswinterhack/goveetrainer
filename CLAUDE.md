# GoveeTrainer - Claude Code Context

## Project Overview
iOS app that connects to cycling trainers via Bluetooth, reads power data, and changes Govee smart light colors based on power zones.

## Tech Stack
- **Language**: Swift 5.9+
- **UI**: SwiftUI
- **Minimum iOS**: 16.0
- **Architecture**: MVVM with Combine
- **BLE**: Core Bluetooth
- **Networking**: URLSession with async/await
- **Storage**: UserDefaults + Keychain

## Key Services

### BLEManager
- Wraps Core Bluetooth
- Scans for Cycling Power Service (UUID: 0x1818)
- Subscribes to Power Measurement characteristic (UUID: 0x2A63)
- Publishes power values via Combine Publisher

### GoveeAPIClient  
- REST client for Govee Cloud API v1
- Base URL: https://developer-api.govee.com/v1
- Endpoints: GET /devices, PUT /devices/control
- API key stored in Keychain

### ZoneCalculator
- Converts watts + FTP to zone (1-7)
- Default zones match Zwift percentages
- PowerSmoother provides rolling average

## BLE UUIDs (Bluetooth SIG Standard)
- Cycling Power Service: 0x1818
- Cycling Power Measurement: 0x2A63
- Heart Rate Service: 0x180D  
- Heart Rate Measurement: 0x2A37

## Govee API
- Docs: https://developer.govee.com/
- Rate limit: 100 requests/minute
- Color format: RGB as single int (r << 16 | g << 8 | b)

## Zwift Zone Colors (defaults)
- Z1 (0-55%): Gray #808080
- Z2 (55-75%): Blue #3B82F6
- Z3 (75-90%): Green #22C55E
- Z4 (90-105%): Yellow #F59E0B
- Z5 (105-120%): Orange #F97316
- Z6 (120-150%): Red #EF4444
- Z7 (150%+): Dark Red #DC2626
