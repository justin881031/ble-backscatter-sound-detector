# **BeagleBone PRU Backscatter - BLE Advertisements with UART Input**

This project enables **Bluetooth Low Energy (BLE) advertisement backscatter** using the **BeagleBone’s Programmable Real-time Units (PRUs)**. Incoming data from a **UART-connected device**, such as a microcontroller with a sound level detector, is received, formatted into BLE packets, and broadcasted via backscatter. The BLE payload reflects real-time serial input (e.g., sound levels or alerts).

---

## 📌 Features

- ✅ PRU-based **BLE backscatter** transmission  
- ✅ Reads and parses **UART input** (e.g., from sound sensor)  
- ✅ Generates compliant **BLE advertisement packets**  
- ✅ Supports **repetitive broadcasting** for stronger reception  
- ✅ Fully configurable MAC address and UART settings  

---

## 🧠 Project Architecture

```
[Microphone + MCU] 
     │ UART TX
     ▼
[BeagleBone UART RX (/dev/ttyS1)]
     ▼
[BLE Payload Builder (CRC, Whitening, Bit Swap)]
     ▼
[PRU FSK Modulator (fsk.bin)]
     ▼
[Backscatter via GPIO to Antenna]
```

> The BeagleBone does not detect sound directly. An external microcontroller (e.g., Arduino or STM32) listens to a microphone and sends alerts via UART when sound thresholds are exceeded.

---

## 📂 Code Components Overview

| Role                          | File Name                                       | Description                                                                 |
|-------------------------------|-------------------------------------------------|-----------------------------------------------------------------------------|
| UART Receiver Logger          | `uart_receive.c`                                | Logs incoming UART data with timestamps to a CSV file.                     |
| BLE Backscatter Transmitter   | `blebackscatter.c`, `blebacscatter_uart_working_multipledata.c` | Converts UART messages to BLE advertisements via backscatter.              |
| BLE Payload Formatter         | `ble.c`                                         | Builds BLE PDU: CRC calculation, data whitening, bit-swapping, etc.        |
| PRU Setup and Teardown        | `pru.c`                                         | Initializes and releases BeagleBone PRUs; loads FSK modulation firmware.   |
| 🔲 Sound Detection & UART TX  | *(External microcontroller)*                    | Detects sound via microphone, formats message, sends via UART to BeagleBone.|

---

## 🔧 Setup Instructions

### 1. **Hardware Requirements**
- BeagleBone Black/Green  
- External microcontroller (Arduino, STM32, MSP430, etc.)  
- Microphone module (e.g., MAX9814, analog mic with op-amp)  
- FSK carrier source (for backscatter)  
- Backscatter switch (e.g., HMC190BMS8E)  
- Antenna (for BLE signal reflection)  

### 2. **PRU and Toolchain Setup**
Install PRU support on BeagleBone:
```bash
sudo apt install prussdrv-dev
```

Ensure you have:
- PRU firmware: `fsk.bin` (FSK-modulating PRU binary)  
- Root privileges to access PRU and UART  

### 3. **Compile the Source**
Example using `gcc`:
```bash
gcc blebackscatter.c ble.c pru.c -o blebackscatter -lprussdrv
gcc uart_receive.c -o uart_logger
```

### 4. **Run the Program**
Make sure your UART device is connected (e.g., `/dev/ttyS1`):
```bash
sudo ./blebackscatter
```

To log UART data instead of transmitting BLE:
```bash
./uart_logger
```

---

## 🧪 Sample UART Message Flow

The external microcontroller sends:
```
"LOUD\n"
```

The BeagleBone:
1. Receives `"LOUD"` from UART  
2. Constructs a BLE packet with that payload  
3. Modulates and emits via PRU and GPIO backscatter  

---

## 🛠 Example Arduino Code (for testing)

```cpp
void setup() {
  Serial.begin(9600);
}

void loop() {
  int soundLevel = analogRead(A0);
  if (soundLevel > 800) {
    Serial.println("LOUD");
  }
  delay(200);
}
```

---

## 📡 BLE Scanning

Use a BLE scanner app on your phone or run `hcitool` or `bluetoothctl` on Linux to scan for advertisements containing your payload.

---