<html>
<body>
<!--StartFragment--><html><head></head><body><h1>F. API Documentation</h1><h2>Purpose</h2><p>This document details all Web APIs and Cloud Functions used by the application, including endpoints, request methods, data formats, and authentication mechanisms.</p><hr><h2>API Endpoints</h2>
API | Endpoint | Method | Purpose | Authentication
-- | -- | -- | -- | --
OpenWeatherMap Current Weather | /data/2.5/weather | GET | Fetch current weather data for a specific location | API Key
OpenWeatherMap 5 Day Forecast | /data/2.5/forecast | GET | Fetch 5-day weather forecast | API Key
Firebase Authentication | Custom | Various | User authentication and management | Firebase Token
Firebase Firestore | Custom | CRUD | User data and task storage | Firebase Token
Custom Weather Tasks Function | Custom (TBD) | POST | Generate wellness tasks based on weather | Firebase Token

<hr><h3>Email Verification Flow</h3><h4>Verification Email Template</h4><ul><li><p><strong>Sender:</strong> Not provided (needs configuration)</p></li><li><p><strong>Reply-to:</strong> To be configured</p></li><li><p><strong>Subject:</strong> <code inline="">Verify your email for %APP_NAME%</code></p></li></ul><h4>Message Body</h4><pre><code class="language-text">Hello %DISPLAY_NAME%

Follow this link to verify your email address.

https://nurtured-by-nature.firebaseapp.com/__/auth/action?mode=verifyEmail&amp;oobCode=code

If you didn't ask to verify this address, you can ignore this email.

Thanks,
Your App Team
</code></pre><hr><h3>Multi-Factor Authentication (MFA)</h3><ul><li><p><strong>Status:</strong> ❌ Not enabled (requires Identity Platform upgrade)</p></li><li><p><strong>Available Option:</strong> SMS-based MFA</p></li><li><p><strong>Current Plan Limitation:</strong> MFA is only available with a Firebase Identity Platform upgrade on Spark or Blaze plans</p></li></ul><hr><h3>User Management Features</h3><ul><li><p><strong>Password Reset:</strong> Enabled with customizable email templates</p></li><li><p><strong>Email Address Change:</strong> Requires re-verification</p></li><li><p><strong>Account Recovery:</strong> Standard Firebase recovery flows</p></li><li><p><strong>Session Management:</strong> Automatic ID token refresh</p></li></ul></body></html><!--EndFragment-->
</body>
</html>