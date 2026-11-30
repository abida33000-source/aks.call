#!/bin/bash
set -e

mkdir -p AKS-Caller/app/src/main/java/com/aks/caller
mkdir -p AKS-Caller/server
mkdir -p AKS-Caller/.github/workflows

cd AKS-Caller

# Android project settings
cat > settings.gradle <<'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "AKSCaller"
include ':app'
EOF

cat > build.gradle <<'EOF'
plugins {
    id 'com.android.application' version '8.7.3' apply false
}
EOF

cat > app/build.gradle <<'EOF'
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.aks.caller'
    compileSdk 35

    defaultConfig {
        applicationId 'com.aks.caller'
        minSdk 23
        targetSdk 35
        versionCode 1
        versionName '1.0'
    }
}
EOF

cat > app/src/main/AndroidManifest.xml <<'EOF'
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET"/>
    <application
        android:theme="@android:style/Theme.Material.Light.NoActionBar"
        android:label="AKS Auto Caller"
        android:usesCleartextTraffic="false">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
EOF

cat > app/src/main/java/com/aks/caller/MainActivity.java <<'EOF'
package com.aks.caller;

import android.app.Activity;
import android.os.Bundle;
import android.graphics.Color;
import android.view.View;
import android.widget.*;
import org.json.JSONObject;
import java.net.HttpURLConnection;
import java.net.URL;
import java.io.OutputStream;
import java.io.BufferedReader;
import java.io.InputStreamReader;

public class MainActivity extends Activity {
    EditText server, key, numbers, audio;
    TextView status;

    void request(String path, JSONObject data) {
        new Thread(() -> {
            try {
                URL url = new URL(server.getText().toString().trim() + path);
                HttpURLConnection c = (HttpURLConnection) url.openConnection();
                c.setRequestMethod("POST");
                c.setRequestProperty("Content-Type", "application/json");
                c.setRequestProperty("x-api-key", key.getText().toString());
                c.setDoOutput(true);
                OutputStream os = c.getOutputStream();
                os.write(data.toString().getBytes("UTF-8"));
                os.close();
                BufferedReader br = new BufferedReader(
                    new InputStreamReader(c.getInputStream()));
                String response = br.readLine();
                br.close();
                runOnUiThread(() -> status.setText(response));
                c.disconnect();
            } catch (Exception e) {
                runOnUiThread(() -> status.setText("Error: " + e.getMessage()));
            }
        }).start();
    }

    JSONObject campaignData() throws Exception {
        JSONObject j = new JSONObject();
        j.put("numbers", numbers.getText().toString());
        j.put("audioUrl", audio.getText().toString());
        return j;
    }

    Button makeButton(String title, LinearLayout layout, Runnable action) {
        Button b = new Button(this);
        b.setText(title);
        layout.addView(b);
        b.setOnClickListener(v -> action.run());
        return b;
    }

    @Override
    public void onCreate(Bundle b) {
        super.onCreate(b);

        ScrollView scroll = new ScrollView(this);
        LinearLayout layout = new LinearLayout(this);
        layout.setOrientation(LinearLayout.VERTICAL);
        layout.setPadding(24, 24, 24, 24);
        scroll.addView(layout);
        scroll.setBackgroundColor(Color.WHITE);
        setContentView(scroll);

        TextView heading = new TextView(this);
        heading.setText("AKS AUTO CALL CENTER");
        heading.setTextSize(25);
        heading.setTextColor(Color.BLACK);
        layout.addView(heading);

        server = new EditText(this);
        server.setHint("Server URL (https://your-server.com)");
        layout.addView(server);

        key = new EditText(this);
        key.setHint("API Key");
        layout.addView(key);

        numbers = new EditText(this);
        numbers.setHint("Numbers: +923001234567, +923001234568");
        numbers.setMinLines(4);
        layout.addView(numbers);

        audio = new EditText(this);
        audio.setHint("Public HTTPS MP3 recording URL");
        layout.addView(audio);

        status = new TextView(this);
        status.setText("Ready");
        status.setTextSize(16);
        layout.addView(status);

        makeButton("START CALLS", layout, () -> {
            try { request("/start", campaignData()); }
            catch (Exception e) { status.setText(e.getMessage()); }
        });

        makeButton("PAUSE", layout, () -> request("/pause", new JSONObject()));
        makeButton("RESUME", layout, () -> request("/resume", new JSONObject()));
        makeButton("STOP", layout, () -> request("/stop", new JSONObject()));
        makeButton("STATUS", layout, () -> request("/status", new JSONObject()));
    }
}
EOF

# Node.js / Twilio server
cat > server/package.json <<'EOF'
{
  "name": "aks-auto-caller",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.21.2",
    "twilio": "^5.4.0",
    "dotenv": "^16.4.7"
  }
}
EOF

cat > server/.env.example <<'EOF'
PORT=3000
API_KEY=CHANGE_THIS_TO_A_LONG_RANDOM_SECRET
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=YOUR_TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER=+1XXXXXXXXXX
PUBLIC_BASE_URL=https://your-public-server.example
EOF

cat > server/server.js <<'EOF'
require("dotenv").config();
const express = require("express");
const twilio = require("twilio");

const app = express();
app.use(express.urlencoded({ extended: false }));
app.use(express.json());

const {
  PORT = 3000,
  API_KEY,
  TWILIO_ACCOUNT_SID,
  TWILIO_AUTH_TOKEN,
  TWILIO_PHONE_NUMBER,
  PUBLIC_BASE_URL
} = process.env;

if (!API_KEY || !TWILIO_ACCOUNT_SID || !TWILIO_AUTH_TOKEN ||
    !TWILIO_PHONE_NUMBER || !PUBLIC_BASE_URL) {
  throw new Error("Please configure all required environment variables.");
}

const client = twilio(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN);

let campaign = {
  numbers: [],
  audioUrl: "",
  index: 0,
  running: false,
  paused: false,
  activeCallSid: null,
  history: []
};

function authenticate(req, res, next) {
  if (req.get("x-api-key") !== API_KEY) {
    return res.status(401).json({ error: "Unauthorized" });
  }
  next();
}

function validPhone(n) {
  return /^\+[1-9]\d{7,14}$/.test(n);
}

async function dialNext() {
  if (!campaign.running || campaign.paused || campaign.activeCallSid) return;

  if (campaign.index >= campaign.numbers.length) {
    campaign.running = false;
    return;
  }

  const number = campaign.numbers[campaign.index];

  try {
    const call = await client.calls.create({
      to: number,
      from: TWILIO_PHONE_NUMBER,
      url: `${PUBLIC_BASE_URL}/ivr`,
      method: "POST",
      statusCallback: `${PUBLIC_BASE_URL}/status-callback`,
      statusCallbackMethod: "POST",
      statusCallbackEvent: ["completed"]
    });

    campaign.activeCallSid = call.sid;
    campaign.history.push({
      number,
      sid: call.sid,
      status: "initiated"
    });
  } catch (error) {
    campaign.history.push({
      number,
      status: "failed",
      error: error.message
    });
    campaign.index++;
    setTimeout(dialNext, 1000);
  }
}

app.post("/start", authenticate, (req, res) => {
  const numbers = String(req.body.numbers || "")
    .split(/[\s,;]+/)
    .map(x => x.trim())
    .filter(Boolean);

  const unique = [...new Set(numbers)];

  if (!unique.length || unique.some(n => !validPhone(n))) {
    return res.status(400).json({
      error: "Enter valid international phone numbers, e.g. +923001234567"
    });
  }

  if (!req.body.audioUrl ||
      !/^https:\/\//i.test(req.body.audioUrl)) {
    return res.status(400).json({
      error: "A public HTTPS recording URL is required"
    });
  }

  if (campaign.activeCallSid) {
    return res.status(409).json({ error: "A call is already active" });
  }

  campaign = {
    numbers: unique,
    audioUrl: req.body.audioUrl,
    index: 0,
    running: true,
    paused: false,
    activeCallSid: null,
    history: []
  };

  res.json({ message: "Campaign started", total: unique.length });
  dialNext();
});

app.post("/ivr", (req, res) => {
  const twiml = new twilio.twiml.VoiceResponse();

  if (campaign.audioUrl) {
    twiml.play(campaign.audioUrl);
  } else {
    twiml.say("Thank you. Goodbye.");
  }

  res.type("text/xml").send(twiml.toString());
});

app.post("/status-callback", async (req, res) => {
  const sid = req.body.CallSid;
  const callStatus = req.body.CallStatus;

  const item = campaign.history.find(x => x.sid === sid);
  if (item) item.status = callStatus || "completed";

  if (campaign.activeCallSid === sid) {
    campaign.activeCallSid = null;
    campaign.index++;
    if (campaign.running && !campaign.paused) {
      setTimeout(dialNext, 1500);
    }
  }

  res.sendStatus(200);
});

app.post("/pause", authenticate, (req, res) => {
  campaign.paused = true;
  res.json({ message: "Paused. Current call may continue." });
});

app.post("/resume", authenticate, (req, res) => {
  campaign.paused = false;
  if (campaign.index < campaign.numbers.length) campaign.running = true;
  res.json({ message: "Resumed" });
  dialNext();
});

app.post("/stop", authenticate, async (req, res) => {
  campaign.running = false;
  campaign.paused = false;

  if (campaign.activeCallSid) {
    try {
      await client.calls(campaign.activeCallSid).update({ status: "completed" });
    } catch (e) {
      console.error(e.message);
    }
  }

  res.json({ message: "Stop requested" });
});

app.post("/status", authenticate, (req, res) => {
  res.json({
    running: campaign.running,
    paused: campaign.paused,
    total: campaign.numbers.length,
    completedOrAttempted: campaign.index,
    activeCallSid: campaign.activeCallSid,
    history: campaign.history
  });
});

app.listen(PORT, () => {
  console.log(`AKS Caller server running on port ${PORT}`);
});
EOF

# GitHub Actions APK build
cat > .github/workflows/build.yml <<'EOF'
name: Build AKS Caller APK

on:
  workflow_dispatch:
  push:
    branches: [ main, master ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4

      - name: Build APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: AKS-Auto-Caller-APK
          path: app/build/outputs/apk/debug/app-debug.apk
EOF

cat > .gitignore <<'EOF'
.env
.gradle/
build/
app/build/
EOF

cat > README.md <<'EOF'
# AKS Auto Call Center

## Server
1. Open server folder.
2. Run: npm install
3. Copy .env.example to .env and fill in your Twilio credentials.
4. Set PUBLIC_BASE_URL to your public HTTPS server address.
5. Run: npm start
6. Configure Twilio voice webhooks to reach this server's /ivr and /status-callback endpoints.

## Android
Build the APK through GitHub Actions.
Enter your server URL, API key, authorized numbers and public HTTPS MP3 URL.

Use only with recipients' consent and comply with local calling and telemarketing laws.
EOF

echo "AKS project created successfully."
echo "Next: cd server && npm install"
