# Digital Guardian (by DigiForce)

## Build without installing anything
1. Create a private GitHub repository and upload everything in this folder, including `.github`.
2. Actions tab > Build Digital Guardian > Run workflow.
3. Download the `DigitalGuardian` artifact. With no signing secrets this is a debug APK, for testing only.

Or open the folder in Android Studio and press Run.

## Sign the release (do once, keep the file and passwords safe)
    keytool -genkeypair -v -keystore release.jks -alias guardian -keyalg RSA -keysize 4096 -validity 10000
    base64 -w0 release.jks        (macOS: base64 -i release.jks)
Add repository secrets KEYSTORE_B64, KEYSTORE_PASSWORD, KEY_ALIAS (guardian), KEY_PASSWORD.
Never commit release.jks.

## Test on real phones
- Scan finishes; sideloaded test app is listed; tapping it opens its settings page.
- Firewall: tick a browser, switch on, browser loses internet; switch off, it returns.
- VPN: connect with a real WireGuard config; an IP-check site shows the server's address.
- Switching between firewall and VPN turns the other one off.

## Website
Rename the release APK to DigitalGuardian.apk and upload it with store/download.html,
store/play-icon-512.png and store/privacy-policy.html. Fill in the bracketed text.
Register as a developer and register the package name for Android developer verification.

## Google Play
- Upload the .aab. Icon and feature graphic are in store/.
- Declare QUERY_ALL_PACKAGES (security scanning and firewall) and VpnService (device security, firewall, VPN),
  with the demo videos the form asks for. Complete Data safety and add the privacy policy URL.
- New personal accounts must run a closed test before production access.
- If you use Play App Signing with a different key from the website APK, users cannot update one with the other.

Short description: Check apps for risks, block their internet, and connect your own VPN.
Full description: Digital Guardian reviews your installed apps for risky permissions and possible phishing
look-alikes, lets you block internet access app by app, and connects to your WireGuard VPN server.
It is not a full antivirus engine and cannot detect every threat.

## Limits of version 1.0
- Detection is rule-based. `app/src/main/assets/bad_hashes.txt` is empty, so there is no malware signature matching yet.
- System apps and files outside installed apps are not scanned. No real-time protection.
- No VPN server is included.
