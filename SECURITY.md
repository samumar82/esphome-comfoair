# Security notes

The two-UART proxy sample requires native ESPHome API encryption and authenticated OTA. The standalone HTTP web server is intentionally removed; the password-protected fallback AP and captive portal remain available for Wi-Fi recovery.

## Credentials
Copy `secrets.example.yaml` to `secrets.yaml`, replace every example value, and generate a unique 32-byte Base64 API key (Python: `python -c "import secrets,base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"`). The all-zero example key is only a syntactically valid CI placeholder, never a deployment credential. Never publish secrets, firmware binaries (which may contain credentials), build directories or private logs.

## Network policy
Use a dedicated IoT network where possible. Permit Home Assistant to initiate TCP 6053 to the bridge, with stateful return traffic. Permit TCP 3232 from a designated administration host only during maintenance; disable that exception afterward. Allow necessary DHCP/DNS; deny unnecessary Internet and cross-segment traffic. Do not expose API, OTA or recovery AP to the Internet. Verify IPv4 and IPv6 policies separately. Use one intended SSID in the final firmware; a trusted-network fallback weakens segmentation.

## Existing installations
Preserve a known-good firmware and private configuration before updating. Keep node identity and UART settings unchanged. Verify the destination DHCP reservation, API route and temporary OTA route before changing Wi-Fi. Test recovery access before removing the old network. Wi-Fi fallback does not recover an associated device with broken routing. Retain physical USB recovery access. After enabling encryption, reconfigure the existing HA integration with the new key and host if needed; avoid deleting it. Verify the entity registry and bidirectional physical panel control before closing OTA access. The captive portal is not a substitute for testing the recovery procedure.

Use proper RS232 level conversion; ESP32 GPIO is not RS232 tolerant. Firmware interruptions can affect ventilation. Do not publish private telemetry or network captures in public issues.
