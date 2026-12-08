# IOT Smart Store

A Raspberry Pi-based IoT Smart Store application built using PHP, Slim MVC, Python, MQTT, and MariaDB. The project combines RFID self-checkout, barcode scanning, customer accounts, loyalty points, purchase history, and refrigerator monitoring into one web-based platform.

## 1. Project Overview

The IOT Smart Store is designed to simplify the shopping experience through RFID technology and connected IoT devices.

The Raspberry Pi acts as the central server, hosting the web application, database, MQTT broker, and Python scripts responsible for communicating with physical hardware.

The application includes:

- **RFID Self-Checkout:** Scan multiple RFID-tagged products and automatically add them to a shopping cart.
- **Barcode Scanning:** Scan products using a USB barcode reader and UPC codes.
- **Shopping Cart:** View scanned products, quantities, prices, and automatically updated totals. Customers can remove items.
- **Simulated Payment:** Review the shopping cart, confirm purchases, and simulate payment.
- **Customer Registration:** Create customer accounts and securely log in using passwords.
- **Membership System:** Assign membership numbers and accumulate loyalty points.
- **Customer Purchase Portal:** View previous purchases, filter receipts by date, search purchased items, review individual purchase prices, and compare prices over time.
- **Refrigerator Monitoring:** Monitor refrigerator temperatures and humidity through the existing IoT dashboard.

**Features not included in this project:** Product management, inventory management interface, notification module, and language translation. These features are assigned separately.

## 2. Hardware Requirements

| Hardware | Purpose |
|---|---|
| Raspberry Pi | Hosts the web application, database, MQTT broker, and Python controllers. |
| ESP32 | Collects refrigerator sensor readings and communicates with the MQTT broker. |
| DHT11 Sensors (2) | Measure temperature and humidity in both refrigerators. |
| Minew MSP01 Bluetooth Sensor | Measures additional refrigerator temperature and humidity data through BLE. |
| Chafon CF600 UHF RFID Reader | Reads RFID tags attached to products during checkout and product registration. |
| Passive RFID Tags | Store unique EPC identifiers used to identify individual products. |
| USB Barcode Scanner | Reads product UPC barcodes. |
| Cooling Fan | Provides refrigerator cooling assistance through Raspberry Pi GPIO control. |

### Hardware Connections

**ESP32 – Refrigerator Monitoring**

| Component | ESP32 GPIO |
|---|---|
| Refrigerator 1 DHT11 | GPIO 14 |
| Refrigerator 2 DHT11 | GPIO 27 |

One ESP32 handles both refrigerators and publishes their sensor readings independently.

**Minew MSP01 – Bluetooth Refrigerator Monitoring**

The Minew MSP01 sends temperature and humidity readings over Bluetooth Low Energy (BLE). Pareto Anywhere acts as the BLE gateway and publishes the sensor information to Mosquitto using MQTT. No wired GPIO connection is required.

The project stores the parsed Bluetooth readings separately from the two DHT11 readings and displays the latest Bluetooth temperature and humidity on the refrigerator dashboard.

**Raspberry Pi – Cooling Fan**

| Component | Raspberry Pi GPIO |
|---|---|
| Motor Enable | GPIO 22 |
| Motor IN1 | GPIO 27 |
| Motor IN2 | GPIO 17 |

The fan is controlled by the Raspberry Pi through the motor driver.

**RFID Reader**

The Chafon CF600 connects to the Raspberry Pi through USB serial communication. The Python scanner communicates with the reader through its serial port (commonly `/dev/ttyUSB0`).

Actual port assignments may vary depending on connected USB devices.

## 3. Software and Technologies

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend application logic. |
| Slim PHP 4 | Lightweight web framework and routing. |
| MVC Architecture | Separates controllers, models, and views. |
| HTML5 | Webpage structure. |
| Bootstrap | Responsive user interface and styling. |
| JavaScript | Asynchronous requests and automatic checkout updates. |
| Python 3 | RFID communication and refrigerator monitoring. |
| MariaDB / MySQL | Database management and storage. |
| Mosquitto | MQTT message broker. |
| Paho MQTT | Python MQTT communication. |
| Pareto Anywhere | Receives BLE advertisements and publishes Minew MSP01 data to MQTT. |
| Arduino IDE | Uploading the ESP32 firmware. |
| Composer | PHP dependency management. |
| Git | Source code version control. |

### Python Libraries

The refrigerator monitoring controller uses the following dependencies:

- `paho-mqtt` – Connects the Python controller to Mosquitto.
- `mysql-connector-python` – Communicates with the MariaDB database.
- `python-dotenv` – Loads environment variables from the refrigerator configuration file.

The RFID scanner also uses Python serial communication and HTTP requests to communicate with the Chafon reader and PHP backend.

## 4. System Architecture

The project follows a client-server architecture with several connected IoT components.

1. **Physical Devices:** ESP32, DHT11 sensors, Minew MSP01 Bluetooth sensor, RFID reader, RFID tags, barcode scanner, and cooling fan.
2. **Data Collection:** Python scripts extract RFID EPCs, the ESP32 collects temperature and humidity readings, and the Minew MSP01 provides additional Bluetooth sensor readings through Pareto Anywhere.
3. **Communication:** MQTT, Wi-Fi, BLE, USB serial communication, and HTTP requests transfer information between devices.
4. **Processing and Storage:** The Raspberry Pi processes incoming information and stores relevant records in MariaDB.
5. **Application:** The PHP Slim MVC application provides the checkout interface, customer portal, and refrigerator dashboard.

### Main Communication Flows

**Refrigerator Monitoring:**

ESP32 → Wi-Fi → Mosquitto MQTT → Python Controller → MariaDB → PHP Dashboard

**Bluetooth Refrigerator Monitoring:**

Minew MSP01 → BLE → Pareto Anywhere → Mosquitto MQTT → Python BLE Bridge → MariaDB → PHP Dashboard

**RFID Self-Checkout:**

Chafon RFID Reader → Python Scanner → HTTP API → PHP Controller → MariaDB → JavaScript Checkout Interface

**Barcode Checkout:**

USB Barcode Scanner → Checkout Interface → PHP Backend → MariaDB → Shopping Cart

**Cooling Fan:**

PHP Dashboard / Temperature Logic → Python Controller → Raspberry Pi GPIO → Motor Driver → Cooling Fan

## 5. Installation and Setup

The following instructions assume a Raspberry Pi running Raspberry Pi OS or another compatible Debian-based Linux distribution.

### 5.1. Clone the Repository

Clone the project repository:

    git clone [https://github.com/TegranTamrazyan/iot-project.git]
    cd [iot-project]

Replace the repository URL and folder name with the actual project information.

Install PHP dependencies:

    composer install

This installs the packages listed in `composer.json` and generates the `vendor/` directory.

### 5.2. Install Required Software

Update the Raspberry Pi:

    sudo apt update
    sudo apt upgrade -y

Install the required packages:

    sudo apt install -y php php-cli php-mysql php-xml php-mbstring php-curl php-zip unzip git mariadb-server mosquitto mosquitto-clients python3 python3-venv python3-pip

Make sure Composer is installed:

    composer --version

Check the installed software versions:

    php -v
    python3 --version
    mysql --version
    mosquitto -h

### 5.3. Configure the Database

Start MariaDB:

    sudo systemctl enable mariadb
    sudo systemctl start mariadb

Open the MariaDB console:

    sudo mariadb

Create the project database if it does not already exist:

    CREATE DATABASE iot;

The project uses the existing `iot` database for refrigerator monitoring and related application data.

Configure your database credentials in:

    config/env.php

Follow the instructions provided in:

    config/env.example.php

Make sure the database name, username, password, hostname, and port match your MariaDB configuration.

**Refrigerator database schema**

The refrigerator monitoring tables are defined in:

    data/fridge_iot_schema.sql

Import the schema into the existing database:

    mariadb -u YOUR_DB_USER -p iot < data/fridge_iot_schema.sql

The refrigerator monitoring schema includes:

- `sensor_readings` – Stores temperature and humidity measurements.
- `bluetooth_sensor_readings` – Stores temperature and humidity measurements received from the Minew MSP01 through Pareto Anywhere.
- `thresholds` – Stores temperature thresholds for Frig1 and Frig2.
- `fan_state` – Stores the current fan state.

The application also uses existing customer data and checkout-related tables. Follow `PHASE3_SETUP_README.md` for the complete checkout database setup and any required SQL migrations.

**Important:** Do not overwrite existing customer records when applying database changes.

### 5.4. Configure Mosquitto MQTT

Mosquitto acts as the MQTT broker between the ESP32 and the Raspberry Pi Python controller.

Enable and start the service:

    sudo systemctl enable mosquitto
    sudo systemctl start mosquitto

Check its status:

    sudo systemctl status mosquitto

The default MQTT port is:

    1883

The ESP32 and Raspberry Pi must be connected to the same local network.

Configure Mosquitto to accept connections from the local network if required. For a production deployment, configure MQTT authentication and appropriate network access restrictions.

**Test MQTT communication**

Open two terminal windows.

Terminal 1 – Subscribe to a test topic:

    mosquitto_sub -h localhost -t test/fridge

Terminal 2 – Publish a test message:

    mosquitto_pub -h localhost -t test/fridge -m "Hello from Raspberry Pi"

If the first terminal displays the message, the broker is successfully communicating.

### 5.5. Configure the ESP32

Open the ESP32 sketch using Arduino IDE:

    scripts/fridge_iot/esp32/fridge_sensor.ino

Configure the following values in the sketch:

- Wi-Fi SSID and password.
- Raspberry Pi IP address.
- MQTT broker port (`1883`).
- DHT11 GPIO connections.

The ESP32 must connect to the same local network as the Raspberry Pi.

The firmware publishes sensor information to the following MQTT topics:

    Frig1
    Frig2

Each message contains the corresponding refrigerator sensor readings in JSON format.

Example:

    {
        "temperature": 4.5,
        "humidity": 65
    }

Upload the sketch to the ESP32 using Arduino IDE.

### 5.6. Configure the Refrigerator Python Controller

Navigate to the refrigerator monitoring directory:

    cd scripts/fridge_iot

Create a Python virtual environment:

    python3 -m venv .venv

Activate it:

    source .venv/bin/activate

Install the dependencies:

    python -m pip install -r requirements.txt

The `requirements.txt` file contains:

    paho-mqtt>=2.0,<3.0
    mysql-connector-python>=8.0
    python-dotenv>=1.0

Configure the private environment file:

    scripts/fridge_iot/.env

The file must contain the database connection details and other settings required by the controller. Use the same database credentials configured in `config/env.php`.

Do not commit this file to Git.

Start the controller:

    python controller.py

The controller connects to Mosquitto, receives sensor readings, processes the measurements, stores readings in MariaDB, and manages the fan-control logic.

### 5.7. Configure the Minew MSP01 Bluetooth Sensor

Install and start Pareto Anywhere on the Raspberry Pi or on a system that can receive BLE advertisements from the Minew MSP01.

Configure Pareto Anywhere to publish Minew MSP01 device information to the Mosquitto broker. The Python bridge listens for Pareto Anywhere device messages on:

    paretoanywhere/devices/#

Start the Bluetooth sensor bridge from the refrigerator scripts directory:

    python bluetooth_sensor.py

If the physical Minew MSP01 has a different device ID, set
`BLE_SENSOR_DEVICE_ID` in `scripts/fridge_iot/.env` to the sensor's Pareto
Anywhere `deviceId`. Also set `BLE_SENSOR_DEVICE_ID_TYPE` if Pareto reports a
different device ID type.

The bridge filters MQTT messages for the configured Minew MSP01 device ID and device ID type. Matching messages must contain `temperature` and `relativeHumidity` values. Valid readings are stored in the `bluetooth_sensor_readings` table and can then be retrieved by the PHP refrigerator dashboard.

The sensor ID, MQTT topic, database, and save interval may vary with the physical setup. Update the private refrigerator Python configuration before deployment.

### 5.8. Configure the RFID Scanner

The Chafon CF600 reader communicates with the Raspberry Pi through USB serial communication.

Connect the reader and check its assigned serial port:

    ls /dev/ttyUSB*

The scanner normally uses:

    /dev/ttyUSB0

The RFID Python scripts are located in:

    scripts/self_checkout/

Install the Python dependencies required by the RFID scanner in its virtual environment. These include the serial communication and HTTP client libraries used by the scanner.

The scanner requires a shared secret key to authenticate requests sent to the PHP application.

Configure the same `CHECKOUT_SCAN_KEY` value for both the PHP application and Python scanner.

For example, generate a random key:

    python3 -c "import secrets; print(secrets.token_urlsafe(32))"

Configure the key in your private application environment and in the scanner's environment.

Start the PHP server with the configured key available to the PHP process:

    export CHECKOUT_SCAN_KEY='YOUR_LONG_RANDOM_SCANNER_SECRET'

The scanner sends detected EPCs to:

    POST /rfid/scan

The PHP backend determines whether the active scanner mode is checkout or product registration.

**Scanner modes:**

- `checkout` – Adds registered RFID products to the shopping cart.
- `product` – Associates scanned EPCs with the selected product.
- `idle` – No active scanning operation.

The active mode is managed by the PHP application. The Python scanner continuously sends detected EPCs to the same API endpoint.

See `PHASE3_SETUP_README.md` for the complete scanner configuration and authentication instructions.

### 5.9. Configure the Barcode Scanner

Connect the USB barcode scanner to the checkout computer.

Most USB barcode scanners operate as keyboard-emulation devices, meaning scanned UPC values are entered into the active input field.

Make sure the checkout page's barcode input is focused before scanning.

The backend uses the scanned UPC to identify the corresponding product.

## 6. Running the Web Application

Navigate to the project root:

    cd YOUR_PROJECT_FOLDER

Make sure the database is running:

    sudo systemctl start mariadb

Make sure Mosquitto is running:

    sudo systemctl start mosquitto

Configure the scanner authentication key in the terminal:

    export CHECKOUT_SCAN_KEY='YOUR_LONG_RANDOM_SCANNER_SECRET'

Start the PHP development server:

    php -S 0.0.0.0:8080 -t public

The application is now accessible locally at:

    http://localhost:8080

To access it from another device on the same network, use:

    http://YOUR_RASPBERRY_PI_IP:8080

### Available Application Routes

| Route | Description |
|---|---|
| `/checkout` | Self-checkout cart and RFID/barcode scanning. |
| `/checkout/confirm` | Purchase review, membership, and simulated payment. |
| `/adding` | Customer registration. |
| `/login` | Customer login. |
| `/account` | Customer membership, loyalty points, receipts, spending totals, and item price history. |
| `/fridge-dashboard` | Existing refrigerator monitoring dashboard. |

## 7. Project Structure

The project follows an MVC architecture and separates the web application, IoT scripts, configuration, and database files.

    iot-project/
    │
    ├── app/
    │   ├── Controllers/
    │   │   └── FridgeDashboard/
    │   ├── Domain/
    │   │   ├── Models/
    │   │   └── Services/
    │   ├── Helpers/
    │   ├── Middleware/
    │   ├── Routes/
    │   └── Views/
    │       ├── checkout/
    │       ├── customer/
    │       └── fridge_dashboard/
    │
    ├── config/
    │   ├── env.example.php
    │   └── env.php
    │
    ├── data/
    │   └── fridge_iot_schema.sql
    │
    ├── docs/
    │   └── fridge_iot_setup.md
    │
    ├── public/
    │   ├── assets/
    │   │   ├── css/
    │   │   └── js/
    │   └── index.php
    │
    ├── scripts/
    │   ├── fridge_iot/
    │   │   ├── controller.py
    │   │   ├── config.py
    │   │   ├── database.py
    │   │   ├── bluetooth_sensor.py
    │   │   ├── email_handler.py
    │   │   ├── fan_control.py
    │   │   ├── requirements.txt
    │   │   ├── .env
    │   │   └── esp32/
    │   │       └── fridge_sensor.ino
    │   │
    │   └── self_checkout/
    │       ├── chafon_reader.py
    │       └── scan_client.py
    │
    ├── var/
    │   └── logs/
    │
    ├── vendor/
    │
    ├── composer.json
    ├── composer.lock
    └── README.md

*Note: Some directories and files may vary depending on the latest project version.*

## 8. Important Configuration Files

| File | Purpose |
|---|---|
| `config/env.php` | Main PHP application and database configuration. |
| `config/env.example.php` | Example application configuration. |
| `scripts/fridge_iot/.env` | Private refrigerator controller configuration. |
| `scripts/fridge_iot/requirements.txt` | Python refrigerator dependencies. |
| `scripts/fridge_iot/esp32/fridge_sensor.ino` | ESP32 firmware. |
| `data/fridge_iot_schema.sql` | Refrigerator database schema. |
| `PHASE3_SETUP_README.md` | Detailed checkout installation and RFID configuration instructions. |
| `docs/fridge_iot_setup.md` | Refrigerator monitoring setup instructions. |

Private configuration files must not be committed to the repository.

## 9. Troubleshooting

### Mosquitto is not running

Check the service:

    sudo systemctl status mosquitto

Restart it:

    sudo systemctl restart mosquitto

### ESP32 is not sending sensor readings

- Verify the Wi-Fi credentials.
- Verify the Raspberry Pi IP address in the ESP32 sketch.
- Make sure Mosquitto is running.
- Verify that the ESP32 and Raspberry Pi are on the same network.
- Check that the MQTT topics match the Python controller subscriptions.

### Minew MSP01 readings are not appearing

- Verify that the Minew MSP01 is powered and within BLE range.
- Verify that Pareto Anywhere is receiving the MSP01 advertisements.
- Make sure Pareto Anywhere is publishing device messages to the Mosquitto broker.
- Verify that the `paretoanywhere/devices/#` topic is subscribed by `bluetooth_sensor.py`.
- Verify that the configured Minew MSP01 device ID matches the sensor's MQTT `deviceId`.
- Make sure `bluetooth_sensor_readings` exists in the `iot` database.

### Python dependencies cannot be installed

Make sure the virtual environment is activated:

    source .venv/bin/activate

Check internet connectivity:

    ping -c 4 1.1.1.1

Then retry:

    python -m pip install -r requirements.txt

### RFID reader is not detected

Check the USB serial connection:

    ls /dev/ttyUSB*

Verify the port configured in the Python scanner and check the Raspberry Pi permissions.

### RFID scans are not appearing in checkout

- Verify that the Python RFID scanner is running.
- Verify that `CHECKOUT_SCAN_KEY` matches between Python and PHP.
- Make sure the checkout page has activated checkout mode.
- Verify that the RFID EPC is registered in the database.
- Check the PHP server output for errors.

### Database connection problems

- Make sure MariaDB is running.
- Verify database credentials in `config/env.php`.
- Verify the refrigerator controller credentials in `scripts/fridge_iot/.env`.
- Make sure the required database tables exist.

## 10. Security and Deployment Notes

- Never commit database passwords, API keys, or scanner authentication keys.
- Keep `config/env.php` and `scripts/fridge_iot/.env` private.
- Use a strong random `CHECKOUT_SCAN_KEY`.
- Use authenticated MQTT communication when deploying outside a trusted local network.
- Do not expose the MariaDB service directly to the public internet.
- Use HTTPS and a properly configured web server for production deployments.
- The PHP built-in development server is intended for testing, not production hosting.

## 11. Additional Documentation

For more detailed instructions, consult:

- `PHASE3_SETUP_README.md` – Self-checkout, database changes, RFID configuration, and installation.
- `docs/fridge_iot_setup.md` – Refrigerator monitoring, ESP32, MQTT, and Python controller setup.
- [Slim Framework Documentation](https://www.slimframework.com/docs/v4/)
- [Mosquitto Documentation](https://mosquitto.org/documentation/)
- [Arduino Documentation](https://docs.arduino.cc/)
- [Bootstrap Documentation](https://getbootstrap.com/docs/)

---

## License

This project uses the MIT-licensed Slim MVC starter template as its foundation. Refer to the repository's `LICENSE` file for licensing information and attribution.
