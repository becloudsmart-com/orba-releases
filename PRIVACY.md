# Orba Privacy Policy

**Effective Date:** 2026-12-01  
**Publisher:** Becloudsmart Pty Ltd  
**Contact:** developer@becloudsmart.com  
**Package ID:** `io.orba.app` (Android) / `io.orba.ios` (iOS)

Orba is built on a local-first privacy architecture. Your prompts, local AI inference, encrypted vault records, security audit results, and network filtering rules stay on your device under your control.

## 1. Information We Do Not Collect
- Orba contains **no advertisements**, **no advertising SDKs**, and **no third-party analytics or crash-tracking SDKs**.
- Becloudsmart Pty Ltd does **not** operate accounts, telemetry servers, or cloud databases that store your conversations, vault entries, files, browsing activity, or personal data.

## 2. On-Device Storage & Encryption
- **Conversations & Local Library:** Stored locally in app-private storage on your device.
- **Encrypted Vault & Backups:** Protected locally using device-backed cryptography and optional biometric gating. We cannot access or recover your vault keys or contents.

## 3. Optional User-Initiated Network Features
All core offline AI and privacy tools run locally on your device. Network connections are made **only** when you explicitly configure or trigger an external feature, such as:
- Downloading open-weight AI models or checking for optional updates;
- Running an explicit web search, link-unshortening check, or breach lookup;
- Connecting to an external AI provider or MCP server that you explicitly configure.

Requests go directly from your device to the destination service you selected and are governed by that destination's privacy policy.

## 4. Permissions (Google Play Build)
Permissions are optional and requested only for the features you enable:
- **Microphone:** Used strictly while recording optional voice input or transcription on your device.
- **Notifications:** Used for status updates, alerts, and local firewall controls.
- **Local VPN Service (User-Initiated):** Used solely for on-device firewall, DNS filtering, or user-configured WireGuard tunnels. Traffic is processed on-device or routed strictly through the tunnel you configure.
- **Biometrics:** Used locally via Android BiometricPrompt to unlock your vault.
- **Optional Privacy Audit Permissions (e.g., Contacts, Calendar, Usage Access, Bluetooth, Wi-Fi state):** Used locally on-device only if you run the corresponding privacy/hardening check.

*(The Google Play build of Orba does not request SMS, Call Log, or Package Installation permissions.)*

## 5. Data Retention & Deletion
Because Orba stores your data locally on your device, you remain in complete control at all times. You can delete individual items inside the app or remove all local app data at any time via **Android Settings → Apps → Orba → Clear storage** or by uninstalling the app.

## 6. Children's Privacy
Orba is intended for adults and general utility users (18+) and is not directed to children.

## 7. Contact
If you have questions about this Privacy Policy or Orba's privacy practices, contact:  
**Becloudsmart Pty Ltd** — developer@becloudsmart.com
