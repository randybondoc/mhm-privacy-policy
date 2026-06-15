<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Privacy Policy - Moto Helmet Mesh</title>
    <style>
        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            line-height: 1.6;
            color: #333333;
            background-color: #f4f7f6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: #ffffff;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }
        h1 {
            color: #2e7d32; /* Android/Mesh Green */
            text-align: center;
            margin-bottom: 5px;
        }
        .effective-date {
            text-align: center;
            font-style: italic;
            color: #666666;
            margin-bottom: 40px;
        }
        h2 {
            color: #1b5e20;
            border-bottom: 2px solid #eeeeee;
            padding-bottom: 8px;
            margin-top: 35px;
        }
        p {
            margin-bottom: 15px;
        }
        ul {
            margin-bottom: 20px;
            padding-left: 20px;
        }
        li {
            margin-bottom: 10px;
        }
        strong {
            color: #000000;
        }
        a {
            color: #2e7d32;
            text-decoration: none;
            font-weight: bold;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Privacy Policy for Moto Helmet Mesh</h1>
        <div class="effective-date">Effective Date: June 15, 2026</div>

        <h2>1. Introduction</h2>
        <p>Welcome to <strong>Moto Helmet Mesh</strong> (“MHM”, “we”, “our”, or “us”). We are committed to protecting your privacy. This Privacy Policy explains how our Android application collects, uses, and safeguards your information. Moto Helmet Mesh is a real-time, peer-to-peer (P2P) and cloud-routed intercom and navigation application designed for motorcycle riders.</p>
        <p>To provide our core features—such as live voice transmission, squad GPS tracking, and SOS crash detection—our app requires specific device permissions. <strong>We believe in absolute transparency: we do not permanently store your voice, location, or personal identity on any central database.</strong></p>

        <h2>2. Information We Collect and How We Use It</h2>
        <p>Because MHM is fundamentally a real-time communication tool, most of the data processed by our app is ephemeral (temporary) and is only used during an active ride session.</p>
        <ul>
            <li><strong>Audio Data (Microphone):</strong> We require access to your device’s microphone (<code>RECORD_AUDIO</code>) to transmit your voice to other riders in your active session via WebRTC. <strong>Your audio is processed in real-time and is NEVER recorded, saved, or stored by us.</strong></li>
            <li><strong>Location Data (GPS):</strong> We require access to your precise location (<code>ACCESS_FINE_LOCATION</code> and <code>ACCESS_COARSE_LOCATION</code>) to plot your position on the shared squad map and calculate route distances. Your live coordinates are shared only with the riders currently connected to your specific session room. We do not track your location in the background when the app is closed, and we do not store your location history.</li>
            <li><strong>Sensor Data (Crash Detection):</strong> If enabled, MHM uses your device’s accelerometer and gyroscope to detect sudden G-force impacts. This data is processed locally on your device. It is never sent to our servers. If a crash is detected, the app automatically broadcasts a local SOS alert to your connected squad members.</li>
            <li><strong>Device & Network Information:</strong> To establish connections (Hotspot, Router, or Cloud Mode), the app reads your local IP address and Wi-Fi SSID state.</li>
            <li><strong>User Profile:</strong> The app asks for a “Display Name” and “Avatar.” This is stored locally on your device using Android SharedPreferences and is only shared with active session members to identify you on the map.</li>
        </ul>

        <h2>3. Android Permissions Required</h2>
        <p>To function properly, MHM requests the following permissions, which you can revoke at any time in your device settings:</p>
        <ul>
            <li><strong>Microphone:</strong> For intercom voice routing.</li>
            <li><strong>Location:</strong> For the live squad map.</li>
            <li><strong>Ignore Battery Optimizations (WAKE_LOCK):</strong> To keep the mesh network and WebRTC audio alive when your screen turns off.</li>
            <li><strong>Notification Policy Access (Do Not Disturb Override):</strong> To allow the SOS Crash Alarm to sound at full volume, even if your phone is on silent.</li>
            <li><strong>Advertising ID Permission (AD_ID):</strong> Used strictly by our third-party advertising partners (Google AdMob) to serve banner and video ads to free-tier users.</li>
        </ul>

        <h2>4. Third-Party Services</h2>
        <p>While we do not collect or sell your personal data, we utilize secure third-party services that may collect data per their own privacy policies:</p>
        <ul>
            <li><strong>Google Play Billing:</strong> To securely process payments for ad-removal and premium subscriptions. We do not have access to your credit card information.</li>
            <li><strong>Google AdMob:</strong> To serve advertisements. AdMob may use your device’s Advertising ID to provide personalized ads.</li>
            <li><strong>OpenStreetMap (OSMDroid) & Nominatim:</strong> To render the map tiles and provide location search functionality.</li>
        </ul>

        <h2>5. Data Retention</h2>
        <p>Since MHM does not require an account creation (no email, no password), there is no centralized user database to delete. Your ride data, IP address, and coordinates only exist in device memory and our routing server’s temporary cache during a live session, disappearing the moment you hit “Disconnect.”</p>

        <h2>6. Children’s Privacy</h2>
        <p>MHM is not intended for use by anyone under the age of 13. We do not knowingly collect personal information from children.</p>

        <h2>7. Contact Us</h2>
        <p>If you have any questions about this Privacy Policy, your data, or our practices, please contact the developer at: <a href="mailto:randysbondoc@gmail.com">randysbondoc@gmail.com</a></p>
    </div>

</body>
</html>
