This is a structured **GitHub Wiki** layout. In GitHub, Wikis are separate pages. I have organized this into five logical sections you can create.

---

### Page 1: Home (The Overview)
**Title:** `Home`

# Welcome to the PanthEnv Logger Wiki! 🌡️

Welcome to the official documentation for the **EnvUnoSimple-Logger**. This project is a robust, lightweight, and open-source environment monitoring system built for the Arduino platform.

### What makes this project different?
Most Arduino weather stations just show data. This system **remembers it**. 

### Key Features:
*   **Time-Series Logging:** Uses a circular buffer to store 60 samples (1 hour of data) without an SD card.
*   **JSON Integration:** First-class support for JSON data structures, making it ready for modern web apps.
*   **Smart UI:** A single-button interface that uses click-counting logic to navigate through complex menus.
*   **Pro Visualizer:** A dedicated HTML5/JS dashboard to turn raw numbers into beautiful, actionable graphs.

### Navigation:
1.  [[Hardware Setup]] - Learn how to wire your sensors.
2.  [[Software Installation]] - Library requirements and flashing instructions.
3.  [[User Interface Guide]] - How to use the multi-click button.
4.  [[Data Export & Graphing]] - How to move data from Arduino to your Browser.

---

### Page 2: Hardware Setup
**Title:** `Hardware Setup`

# 🛠️ Hardware Requirements & Wiring

To build the PanthEnv Logger, you need to connect the components according to the following pinout.

### 📋 Bill of Materials (BOM)
*   **Microcontroller:** Arduino Uno, Nano, or Mega.
*   **Sensor:** DHT11 (Blue) or DHT22 (White).
*   **Display:** 16x2 LCD with I2C Interface (PCF8574).
*   **Input:** 1x Tactile Push Button.
*   **Indication:** 1x 5mm LED (Optional).

### 🔌 Wiring Table

| Component | Arduino Pin | Description |
| :--- | :--- | :--- |
| **DHT11/22 VCC** | 5V | Power |
| **DHT11/22 GND** | GND | Ground |
| **DHT11/22 DATA**| D2 | Digital Data Out |
| **Button Pin A**  | 5V | Input Power |
| **Button Pin B**  | D3 | Signal (Input) |
| **LCD SDA**       | A4 | I2C Data |
| **LCD SCL**       | A5 | I2C Clock |
| **LED (+)**       | D13 | Status Indicator |

> **Note:** Ensure your button has a 10kΩ pull-down resistor connected to Ground on Pin D3 to prevent "floating" signals.

---

### Page 3: Software Installation
**Title:** `Software Installation`

# 💻 Software Setup

### 1. Prerequisite Libraries
Before uploading the code, install these libraries via the **Arduino Library Manager**:
1.  `DHT sensor library` by Adafruit.
2.  `Adafruit Unified Sensor` by Adafruit.
3.  `LiquidCrystal I2C` by Frank de Brabander.

### 2. Configuration
If you are using a **DHT22** (the white sensor), change this line in the code:
```cpp
#define DHTTYPE DHT11 // Change to DHT22 if needed
```

### 3. Uploading
1.  Connect your Arduino via USB.
2.  Select your board under `Tools > Board`.
3.  Click the **Upload** arrow.
4.  Open the **Serial Monitor** and set the baud rate to `9600`.

---

### Page 4: User Interface Guide
**Title:** `User Interface Guide`

# 🕹️ Operating the System

The system features a **Multi-Click Engine**. Instead of having 4 different buttons, a single button on **Pin 3** controls everything.

| Action | Result |
| :--- | :--- |
| **Single Click** | **Change View:** Switches between Dashboard, Temp Focus, and Humidity Focus. |
| **Double Click** | **Backlight:** Toggles the LCD light ON or OFF (useful for night mode). |
| **Triple Click** | **Credits:** Displays the system version and developer info. |
| **Quad Click (4)** | **Export:** Packages the last 60 minutes of data into JSON and sends it to your laptop. |
| **Long Press** | **Reset Stats:** Clears the Max/Min records for the current session. |

---

### Page 5: Data Export & Graphing
**Title:** `Data Export and Graphing`

# 📈 Visualizing Your Data

The PanthEnv Logger is designed to bridge the gap between "Hardware" and "Web."

### Step 1: Capture the Data
When you perform a **4-click** action on the Arduino button, the system streams a JSON packet to the Serial port. 
1. Open the Arduino Serial Monitor.
2. Copy the text starting from `--- DATA START ---` to `--- DATA END ---`.

### Step 2: Using the Web Visualizer
1. Locate the `panth-dashboard.html` file in the repository.
2. Open it in any modern web browser (Chrome/Edge/Firefox).
3. Paste your copied text into the input field.
4. Click **Analyze Data**.

### Step 3: Understanding the Results
*   **The Graph:** Shows the trend of the last 60 minutes.
*   **Average Stat:** Automatically calculates the mean temperature of the logged period.
*   **Max/Min:** Identifies the exact peaks and drops in your environment.

---
<img width="1230" height="1025" alt="image" src="https://github.com/user-attachments/assets/acbbf316-9eff-4ea1-99d3-a038327fd626" />
<img width="1184" height="969" alt="image" src="https://github.com/user-attachments/assets/380fa8cf-c2ea-44a0-8db7-ecf4eb7d5538" />
