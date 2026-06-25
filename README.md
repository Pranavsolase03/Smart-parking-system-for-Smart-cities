# Smart Parking System for Smart Cities

A comprehensive IoT-based parking management solution that integrates a robust web application, Python sensor simulation, MQTT communication, IBM Watson IoT Platform concepts, and Node-RED dashboard visualization. This system is designed to streamline parking operations, provide real-time slot availability, and facilitate advanced bookings.

---

## 🌟 Key Features

### 1. Web Application (User & Admin Portals)
- **Real-Time Dashboard**: View live parking slot status (Available, Reserved, Occupied) updating dynamically via API polling.
- **User Authentication**: Secure user registration, login, and session management using hashed passwords.
- **Slot Booking**: Users can book slots in advance, specify expected duration, and view estimated costs.
- **Vehicle Entry/Exit Simulation**: Dedicated interfaces to simulate a vehicle arriving at the gate (allocating a slot) and exiting (calculating parking fees based on duration).
- **Admin Panel & Reports**: Administrators can view registered users, all active/past bookings, system logs, and revenue generation metrics.

### 2. IoT Integration & Simulation
- **Sensor Simulation (`sensor_simulation.py`)**: A standalone script that simulates physical parking sensors detecting vehicle movements.
- **MQTT Communication**: The Flask app and simulation scripts publish real-time parking payload data to an MQTT broker.
- **IBM Watson IoT Platform**: Capable of securely connecting to IBM Watson to forward telemetry data (credentials configurable).

### 3. Real-Time Visualization
- **Node-RED Dashboard**: Import the included `node-red-flow.json` to monitor MQTT feeds visually through gauges, charts, and status indicators in Node-RED.

---

## 🛠️ Technology Stack

- **Backend Framework**: Python 3.8+, Flask, Flask-SQLAlchemy
- **Database**: SQLite (local fallback configuration)
- **Frontend**: HTML5, custom minimalist CSS, Bootstrap 5.3, vanilla JavaScript, Chart.js
- **IoT & Messaging**: Paho-MQTT, IBM Watson IoT SDK
- **Dashboard**: Node-RED

---

## 📂 Project Structure

```text
Smart-Parking-System/
│
├── app.py                   # Main Flask application entry point
├── config.py                # Configuration variables (Secret Keys, DB URI, MQTT Settings)
├── models.py                # SQLAlchemy Database Models (User, ParkingSlot, Booking, etc.)
├── iot_client.py            # MQTT client handler for publishing real-time updates
├── utils.py                 # Utility functions (password hashing, fee calculation, payloads)
├── sensor_simulation.py     # Python script for local hardware/sensor simulation
├── database_schema.sql      # Raw SQL schema reference
├── node-red-flow.json       # Node-RED flow export for IoT dashboards
├── requirements.txt         # Python dependency list
│
├── static/                  # Static assets
│   ├── css/style.css        # Minimalist, modern SaaS-inspired UI styling
│   └── js/app.js            # Live grid updates, toast notifications, and Chart.js logic
│
├── templates/               # Jinja2 HTML templates
│   ├── base.html            # Master layout
│   ├── home.html            # Landing page with live parking grid
│   ├── dashboard.html       # Analytics dashboard
│   ├── book_parking.html    # Slot reservation interface
│   ├── vehicle_entry.html   # Entry simulation
│   └── ...                  # Other UI templates
│
└── docs/                    # Documentation, Test Cases, and Viva Questions
```

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher installed on your system.
- (Optional) Node-RED installed locally or on a cloud instance for the IoT dashboard.

### 1. Clone the Repository
```powershell
git clone <repository_url>
cd Smart-Parking-System-main
```

### 2. Create a Virtual Environment
It is highly recommended to use a virtual environment to manage dependencies:
```powershell
# Create virtual environment
python -m venv venv

# Activate (Windows)
.\venv\Scripts\Activate.ps1

# Activate (macOS/Linux)
source venv/bin/activate
```

### 3. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 4. Run the Web Application
The Flask app will automatically initialize the SQLite database, seed 50 default parking slots, and start the local development server.
```powershell
python app.py
```
> **Access the App:** Open your browser and navigate to `http://127.0.0.1:5000`

---

## 📖 Usage Guide

### Using the Web Application
1. **Register/Login**: Create a new account via the UI.
2. **Book a Slot**: Navigate to "Book Slot", choose an available space, input your vehicle number, and set an estimated duration.
3. **Simulate Gate Operations**:
   - Go to `/vehicle-entry` to simulate a car arriving at the barrier.
   - Go to `/vehicle-exit` to simulate a car leaving and view the calculated fee.
4. **Live Grid**: Watch the `Home` page parking grid update in real-time as you book slots or simulate entries.

### Running the Sensor Simulation
If you wish to test the MQTT telemetry without using the web UI:
1. Open `sensor_simulation.py` and configure the IBM Watson or local MQTT credentials.
2. Run the script:
   ```powershell
   python sensor_simulation.py
   ```
3. Follow the console prompts to simulate entries, exits, and bookings.

### Setting up Node-RED
1. Launch your Node-RED instance.
2. Go to **Menu > Import** and select the `node-red-flow.json` file.
3. Deploy the flow.
4. Ensure your MQTT Input node is pointing to the same broker (e.g., test.mosquitto.org) used by the Flask app/Simulation script.

---

## 🔒 Security Notes
- Passwords are hashed using `werkzeug.security`.
- The included secret keys and test MQTT brokers (like `test.mosquitto.org`) are for demonstration purposes only. Do not use them in a production environment.

## 📝 Future Enhancements
- **Payment Gateway Integration**: Integrating real APIs like Stripe or Razorpay for online booking payments.
- **License Plate Recognition (ANPR)**: Integrating OpenCV/Tesseract to automatically read vehicle plates at entry/exit gates.
- **Mobile Application**: A dedicated React Native or Flutter app communicating via REST APIs.
