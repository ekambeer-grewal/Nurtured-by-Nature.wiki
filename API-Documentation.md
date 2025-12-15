<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1><h2>Purpose</h2><p>This document details all Web APIs and Cloud Functions used by the application, including endpoints, request methods, data formats, and authentication mechanisms.</p><hr><h2>API Endpoints</h2>
API | Endpoint | Method | Purpose | Authentication
-- | -- | -- | -- | --
OpenWeatherMap Current Weather | /data/2.5/weather | GET | Fetch current weather data for a specific location | API Key
OpenWeatherMap 5 Day Forecast | /data/2.5/forecast | GET | Fetch 5-day weather forecast | API Key
Firebase Authentication | Custom | Various | User authentication and management | Firebase Token
Firebase Firestore | Custom | CRUD | User data and task storage | Firebase Token
Custom Weather Tasks Function | Custom (TBD) | POST | Generate wellness tasks based on weather | Firebase Token

<hr><h2>Firebase Authentication API</h2><h3>User Sign-Up Request</h3><pre><code class="language-json">{
  "email": "user@example.com",
  "password": "securePassword123",
  "returnSecureToken": true
}
</code></pre><h3>User Sign-Up Response</h3><pre><code class="language-json">{
  "kind": "identitytoolkit#SignupNewUserResponse",
  "idToken": "REDACTED",
  "email": "user@example.com",
  "refreshToken": "REDACTED",
  "expiresIn": "3600",
  "localId": "XqL3pR9sT2uV7wZ"
}
</code></pre><hr><h2>Custom Cloud Function: Weather-Based Task Generator</h2><h3>Request Format</h3><pre><code class="language-json">{
  "userId": "XqL3pR9sT2uV7wZ",
  "city": "providence",
  "weatherData": {
    "condition": "Rain",
    "temperature": 45,
    "windSpeed": 20,
    "isSevere": true
  }
}
</code></pre><h3>Response Format</h3><pre><code class="language-json">{
  "success": true,
  "tasks": [
    {
      "type": "weather",
      "task": "Stay indoors due to heavy rain",
      "priority": "high",
      "category": "safety"
    },
    {
      "type": "wellness",
      "task": "Practice indoor meditation for 15 minutes",
      "priority": "medium",
      "category": "mental_health"
    }
  ]
}
</code></pre><hr><h2>Authentication</h2><h3>OpenWeatherMap Authentication</h3><ul><li><p><strong>Method:</strong> API Key via query parameter</p></li><li><p><strong>Key Storage:</strong> Stored securely (not client-exposed)</p></li></ul><h4>Security Notes</h4><ul><li><p>Proxy API calls through Firebase Cloud Functions</p></li><li><p>Store keys in Firebase environment config</p></li><li><p>Free-tier rate limit: <strong>60 calls/minute</strong></p></li></ul><hr><h3>Firebase Authentication Example (Flutter)</h3><pre><code class="language-dart">import 'package:firebase_auth/firebase_auth.dart';

Future&lt;UserCredential&gt; signIn(String email, String password) async {
  return FirebaseAuth.instance.signInWithEmailAndPassword(
    email: email,
    password: password,
  );
}
</code></pre><h4>Token Flow</h4><ol><li><p>User signs in</p></li><li><p>Firebase issues ID token</p></li><li><p>Token auto-attached to Firestore requests</p></li><li><p>Server validates token</p></li></ol><hr><h2>Secure API Key Proxy (Recommended)</h2><pre><code class="language-js">exports.getWeather = functions.https.onCall(async (data, context) =&gt; {
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated');
  }

  const city = data.city || 'providence';
  const apiKey = functions.config().openweathermap.key;

  const response = await axios.get(
    'https://api.openweathermap.org/data/2.5/weather',
    { params: { appid: apiKey, units: 'imperial', q: city } }
  );

  return {
    ...response.data,
    isSevere: response.data.wind.speed &gt; 30
  };
});
</code></pre><hr><h2>Error Handling</h2><h3>OpenWeatherMap Error Example</h3><pre><code class="language-json">{
  "cod": "404",
  "message": "city not found"
}
</code></pre><h3>Common Status Codes</h3><ul><li><p><strong>200</strong> – Success</p></li><li><p><strong>400</strong> – Bad request</p></li><li><p><strong>401</strong> – Unauthorized</p></li><li><p><strong>404</strong> – City not found</p></li><li><p><strong>429</strong> – Rate limit exceeded</p></li><li><p><strong>500</strong> – Server error</p></li></ul><hr><h2>FlutterFlow Integration Example</h2><pre><code class="language-dart">Future&lt;Map&lt;String, dynamic&gt;&gt; fetchWeather(String city) async {
  final response = await http.get(
    Uri.parse(
      'https://api.openweathermap.org/data/2.5/weather?appid={API_KEY}&amp;units=imperial&amp;q=$city'
    ),
  );

  final data = jsonDecode(response.body);

  return {
    'Condition': data['weather'][0]['main'],
    'temperature': data['main']['temp'],
    'windSpeed': data['wind']['speed'],
    'isSevere': data['wind']['speed'] &gt; 20
  };
}
</code></pre><hr><h2>API Usage Guidelines</h2><ul><li><p><strong>Rate Limiting:</strong> 60 requests/minute</p></li><li><p><strong>Caching:</strong> Cache results for 5–10 minutes</p></li><li><p><strong>Fallback:</strong> Use last known weather data</p></li><li><p><strong>Preferences:</strong> Respect <code inline="">isWeatherSevere</code></p></li><li><p><strong>Sync:</strong> Update <code inline="">lastLogin</code> and <code inline="">logInCount</code></p></li></ul></body></html><!--EndFragment-->
</body>
</html>