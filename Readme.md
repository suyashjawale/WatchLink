# ⌚ WatchLink

**Control your smartwatch directly from your browser using Bluetooth Low Energy (BLE).**

WatchLink is a lightweight, browser-based smartwatch control application. It connects to compatible Noise / MoYoung smartwatches using Bluetooth and allows you to access watch features directly from your phone or computer without depending on the manufacturer's mobile application.

The application communicates directly with the smartwatch using its Bluetooth services and commands.

## ✨ Features

### 1. Bluetooth Connection
- **Connect:** Connect your smartwatch directly to the browser using Bluetooth.
- **Disconnect:** Disconnect the watch whenever you want.
- **Automatic Reconnection:** Automatically tries to reconnect when the Bluetooth connection is lost.
- **Connection Status:** Shows whether your watch is connected or disconnected.
- **Device Detection:** Searches for compatible Noise watches nearby.

### 2. Watch Controls
- **Sync Time:** Synchronizes the smartwatch time with your device.
- **Find My Watch:** Sends a command to make your watch easier to locate.
- **Ring Control:** Supports sound and vibration alerts when the watch sends a ring command.

### 3. Health Monitoring
- **Heart Rate:** Read and display your heart rate in BPM (beats per minute).
- **Manual Heart Rate Measurement:** Request a new heart rate measurement directly from the browser.
- **Blood Oxygen (SpO2):** Request and display your blood oxygen level.
- **Live Updates:** Receive health measurement results through Bluetooth notifications.

### 4. Daily Activity Tracking
- **Step Counter:** View your daily step count.
- **Refresh Steps:** Manually request the latest activity information from your watch.
- **Distance Tracking:** Calculate an estimated walking distance based on your step count.
- **Calories Burned:** Display the calorie value received from your smartwatch.
- **Battery Level:** View your smartwatch battery percentage.

### 5. Sleep Tracking
- **Sleep Data:** Retrieve sleep information from your smartwatch.
- **Total Sleep:** View the total recorded sleeping time.
- **Light Sleep:** See how much time you spent in light sleep.
- **Deep Sleep:** See how much time you spent in deep sleep.
- **REM Sleep:** View recorded REM sleep duration.
- **Awake Time:** See the time recorded as awake during the sleep session.
- **Sleep Percentages:** View the percentage of each sleep stage.
- **Interactive Sleep Chart:** View your sleep stages in a graphical timeline.
- **Sleep Chart Inspection:** Move your pointer or touch the chart to see the time and corresponding sleep stage.
- **Keyboard Navigation:** Use the left and right arrow keys to explore sleep records.

### 6. Daily Step Goal
- Set your own daily step target.
- Send the selected step goal directly to your smartwatch.
- Supports step goals from 1 to 100,000 steps.

### 7. Send Messages to Watch
- Send custom text messages from the browser to your smartwatch.
- Provide a message title and message content.
- Send messages directly through Bluetooth.

### 8. Custom Watch Face Upload
- Upload custom MoYoung-compatible `.bin` watch-face files.
- Select a watch-face file directly from your device.
- Validate the selected file before uploading.
- Transfer the watch-face data in smaller Bluetooth packets.
- Display upload progress.
- Wait for the smartwatch confirmation after transferring the file.
- Activate the uploaded watch face in slot 6.

### 9. Camera Remote
- Open your phone's camera directly from the browser when the watch sends a camera command.
- Use the rear camera by default.
- Capture photos through the browser.
- Preview and download captured photos as PNG images.

### 10. Activity Log
- View Bluetooth communication events.
- Monitor commands sent to the smartwatch.
- View data received from the smartwatch.
- Track connection, reconnection and upload activities.
- Clear the activity log whenever required.

## 🛠️ Technologies Used

- **HTML5:** Application structure.
- **CSS3:** Responsive user interface and styling.
- **JavaScript:** Application logic and Bluetooth communication.
- **Web Bluetooth API:** Connects the browser directly to the smartwatch.
- **Bluetooth Low Energy (BLE):** Wireless communication with the watch.
- **Web Audio API:** Generates sound alerts.
- **MediaDevices API:** Accesses the phone or computer camera.
- **Canvas API:** Draws interactive sleep charts and captures photos.

## 📱 How It Works

1. Open WatchLink in a supported web browser.
2. Turn on Bluetooth on your phone or computer.
3. Click **Connect**.
4. Select your compatible smartwatch from the Bluetooth device list.
5. Once connected, WatchLink communicates directly with the watch.
6. Use the available controls to read health information, track activities, synchronize time, send messages and upload watch faces.

No separate mobile application is required for these browser-based operations.

## 📋 Requirements

- A compatible Noise / MoYoung smartwatch.
- A device with Bluetooth Low Energy support.
- A browser that supports the Web Bluetooth API.
- Camera access permission for the camera remote feature.
- HTTPS connection or localhost for browser APIs that require a secure context.

**Note:** Device discovery currently uses the `Noise` device-name prefix. Compatibility with other watch brands or differently named devices is not guaranteed.

Some features depend on smartwatch firmware support.

## 📚 Reference and Acknowledgements

This project references the MoYoung smartwatch Bluetooth communication protocol and watch-face format.

Special thanks to:

- [MoYoung Watch – GitHub](https://github.com/jphein/moyoung-watch) for the Bluetooth protocol and watch-face format reference.
- [Gadgetbridge](https://gadgetbridge.org/) for its open-source smartwatch communication research.

## ⚠️ Disclaimer

WatchLink is an independent, community-developed project. It is not an official Noise, MoYoung or Da Fit application.

Compatibility and available functionality depend on the smartwatch model and firmware.

---

**WatchLink – Your smartwatch, connected directly to your browser.**