Privacy Policy for Moto Helmet Mesh
Effective Date: June 15, 2026

1. Introduction
Welcome to Moto Helmet Mesh ("MHM", "we", "our", or "us"). We are committed to protecting your privacy. This Privacy Policy explains how our Android application collects, uses, and safeguards your information. Moto Helmet Mesh is a real-time, peer-to-peer (P2P) and cloud-routed intercom and navigation application designed for motorcycle riders.

To provide our core features—such as live voice transmission, squad GPS tracking, and SOS crash detection—our app requires specific device permissions. We believe in absolute transparency: we do not permanently store your voice, location, or personal identity on any central database. 

2. Information We Collect and How We Use It
Because MHM is fundamentally a real-time communication tool, most of the data processed by our app is ephemeral (temporary) and is only used during an active ride session.

Audio Data (Microphone): We require access to your device's microphone (RECORD_AUDIO) to transmit your voice to other riders in your active session via WebRTC. Your audio is processed in real-time and is NEVER recorded, saved, or stored by us. * Location Data (GPS): We require access to your precise location (ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION) to plot your position on the shared squad map and calculate route distances. Your live coordinates are shared only with the riders currently connected to your specific session room. We do not track your location in the background when the app is closed, and we do not store your location history.

Sensor Data (Crash Detection): If enabled, MHM uses your device's accelerometer and gyroscope to detect sudden G-force impacts. This data is processed locally on your device. It is never sent to our servers. If a crash is detected, the app automatically broadcasts a local SOS alert to your connected squad members.

Device & Network Information: To establish connections (Hotspot, Router, or Cloud Mode), the app reads your local IP address and Wi-Fi SSID state.

User Profile: The app asks for a "Display Name" and "Avatar." This is stored locally on your device using Android SharedPreferences and is only shared with active session members to identify you on the map.

3. Android Permissions Required
To function properly, MHM requests the following permissions, which you can revoke at any time in your device settings:

Microphone: For intercom voice routing.

Location: For the live squad map.

Ignore Battery Optimizations (WAKE_LOCK): To keep the mesh network and WebRTC audio alive when your screen turns off.

Notification Policy Access (Do Not Disturb Override): To allow the SOS Crash Alarm to sound at full volume, even if your phone is on silent.

Advertising ID Permission (AD_ID): Used strictly by our third-party advertising partners (Google AdMob) to serve banner and video ads to free-tier users.

4. Third-Party Services
While we do not collect or sell your personal data, we utilize secure third-party services that may collect data per their own privacy policies:

Google Play Billing: To securely process payments for ad-removal and premium subscriptions. We do not have access to your credit card information.

Google AdMob: To serve advertisements. AdMob may use your device's Advertising ID to provide personalized ads.

OpenStreetMap (OSMDroid) & Nominatim: To render the map tiles and provide location search functionality.

5. Data Retention
Since MHM does not require an account creation (no email, no password), there is no centralized user database to delete. Your ride data, IP address, and coordinates only exist in device memory and our routing server's temporary cache during a live session, disappearing the moment you hit "Disconnect."

6. Children’s Privacy
MHM is not intended for use by anyone under the age of 13. We do not knowingly collect personal information from children.

7. Contact Us
If you have any questions about this Privacy Policy, your data, or our practices, please contact the developer at: randysbondoc@gmail.com
