# SAKO Solar Inverter Modbus Addresses - Comprehensive Guide

## Overview

SAKO solar inverters support **Modbus-RTU** protocol over RS485 communication interface. This guide provides detailed Modbus register addresses for monitoring and controlling SAKO inverters.

---

## Communication Settings

### Basic Configuration (FD Group Parameters)

| Parameter | Address | Description | Default | Range |
|-----------|---------|-------------|---------|-------|
| **Baud Rate** | Fd-00 | Communication speed | 9600 BPS | 300-115200 BPS |
| **Data Format** | Fd-01 | Parity and stop bits | 0 (8,N,2) | 0-3 |
| **Local Address** | Fd-02 | Slave device address | 1 | 1-247 (0=broadcast) |
| **Response Delay** | Fd-03 | Delay before response | 2 ms | 0-20 ms |
| **Timeout** | Fd-04 | Communication timeout | 0.0s (disabled) | 0.0-60.0s |
| **Protocol Selection** | Fd-05 | Standard/Non-standard | 0 | 0-1 |

**Supported Baud Rates:**
- 0: 300 BPS
- 1: 600 BPS
- 2: 1200 BPS
- 3: 2400 BPS
- 4: 4800 BPS
- 5: 9600 BPS *(common)*
- 6: 19200 BPS *(common)*
- 7: 38400 BPS
- 8: 57600 BPS
- 9: 115200 BPS

**Data Formats:**
- 0: No parity, 8 data bits, 2 stop bits (8,N,2)
- 1: Even parity, 8 data bits, 1 stop bit (8,E,1)
- 2: Odd parity, 8 data bits, 1 stop bit (8,O,1)
- 3: No parity, 8 data bits, 1 stop bit (8,N,1)

---

## Function Codes

SAKO inverters support the following Modbus function codes:

| Function Code | Operation | Description |
|---------------|-----------|-------------|
| **0x02** | Read Discrete Inputs | Read single or multiple input status |
| **0x03** | Read Holding Registers | Read parameter values |
| **0x04** | Read Input Registers | Read operating information |
| **0x05** | Write Single Coil | ON/OFF control |
| **0x06** | Write Single Register | Write single parameter |
| **0x10** | Write Multiple Registers | Write multiple parameters |

---

## Modbus Register Addresses

### 1. Control Commands (Write Only - Function Code 0x06)

| Address | Function | Command Values |
|---------|----------|----------------|
| **0x2000** | Start/Stop Control | 1: Forward run<br>2: Reverse run<br>3: Forward jog<br>4: Reverse jog<br>5: Free stop<br>6: Deceleration stop<br>7: Fault reset |
| **0x2001** | Digital Output Control | BIT0: DO1<br>BIT1: DO2<br>BIT2: Relay1<br>BIT3: Relay2<br>BIT4: FMR<br>BIT5-9: VD01-VD05 |
| **0x2002** | Analog Output AO1 | 0-0x7FFF (0-100%) |
| **0x2003** | Analog Output AO2 | 0-0x7FFF (0-100%) |
| **0x2004** | Pulse Output Control | 0-0x7FFF (0-100%) |

### 2. Status Reading (Read Only - Function Code 0x04)

| Address | Function | Return Values |
|---------|----------|---------------|
| **0x3000** | Inverter Status | 1: Forward running<br>2: Reverse running<br>3: Stopped |
| **0x8000** | Fault Description | See Fault Codes table below |

### 3. Operating Parameters (Read/Write - Function Code 0x03/0x04)

| Address | Parameter | Unit | Data Format |
|---------|-----------|------|-------------|
| **0x1000** | Communication Set Value | - | -10000 to +10000 (-100.00% to +100.00%) |
| **0x1001** | Running Frequency | Hz | 0.01 Hz resolution |
| **0x1002** | Bus Voltage | V | 0.1 V resolution |
| **0x1003** | Output Voltage | V | 1 V resolution |
| **0x1004** | Output Current | A | 0.01A or 0.1A (see Fd-06) |
| **0x1005** | Output Power | kW | 0.1 kW resolution |
| **0x1006** | Output Torque | % | 0.1% resolution |
| **0x1007** | Running Speed | RPM | 1 RPM resolution |
| **0x1008** | DI Input Status | - | Bit field |
| **0x1009** | DO Output Status | - | Bit field |
| **0x100A** | AI1 Voltage | V | 0.01 V resolution |
| **0x100B** | AI2 Voltage | V | 0.01 V resolution |
| **0x100C** | AI3 Voltage | V | 0.01 V resolution |
| **0x100D** | Count Value | - | Integer |
| **0x100E** | Length Value | - | Integer |
| **0x100F** | Loading Speed | % | 0.1% resolution |
| **0x1010** | PID Setpoint | - | Integer |
| **0x1011** | PID Feedback | - | Integer |
| **0x1012** | PLC Process | - | Integer |
| **0x1013** | Pulse Input Frequency | kHz | 0.01 kHz resolution |
| **0x1014** | Feedback Speed | Hz | 0.1 Hz resolution |
| **0x1015** | Remaining Runtime | - | Integer |
| **0x1016** | AI1 Pre-correction | V | 0.01 V resolution |
| **0x1017** | AI2 Pre-correction | V | 0.01 V resolution |
| **0x1018** | AI3 Pre-correction | V | 0.01 V resolution |
| **0x1019** | Linear Speed | m/min | Integer |
| **0x101A** | Current Power-on Time | - | Integer |
| **0x101B** | Current Running Time | - | Integer |
| **0x101C** | Pulse Input (1Hz) | Hz | 1 Hz resolution |
| **0x101D** | Communication Set Value | - | Integer |
| **0x101E** | Actual Feedback Speed | - | Integer |
| **0x101F** | Main Frequency X | Hz | 0.01 Hz resolution |
| **0x1020** | Auxiliary Frequency Y | Hz | 0.01 Hz resolution |

### 4. Hybrid Inverter Specific Addresses (Function Code 0x04)

#### Solar & Battery Information

| Address | Parameter | Unit | Description |
|---------|-----------|------|-------------|
| **33000-33049** | PV & Battery Data | Various | PV voltage, current, power, battery SOC, voltage, current |
| **33050-33099** | Grid Information | Various | Grid voltage, current, frequency, power |
| **33100-33149** | Load & Backup Data | Various | Load power, backup voltage/current |
| **33150-33199** | System Status | - | Operating mode, fault status |
| **33200-33249** | Energy Statistics | kWh | Daily/total energy data |
| **33250-33324** | Meter Information | Various | External meter readings |
| **35000** | Protocol & Model | - | Device identification |

#### Battery Management (Function Code 0x04)

| Address | Parameter | Description |
|---------|-----------|-------------|
| **33132** | BMS Communication Status | Battery communication status |
| **33142** | BMS Current | Resolution: 0.1A |
| **33153-33156** | 3-Phase Backup Data | Voltage and current for backup |
| **33160** | Battery Model/Type | Battery type identifier |

### 5. Configuration Parameters (Function Code 0x06/0x10)

#### Battery Settings

| Address | Parameter | Range | Description |
|---------|-----------|-------|-------------|
| **43009** | Battery Type | - | Battery model selection |
| **43010-43017** | User-Defined Battery | Various | Custom battery parameters |
| **43018** | Force Charge SOC | % | SOC level for forced charging |
| **43019** | Rated Capacity | Ah | Battery capacity |
| **43020** | Over-discharge Voltage | V | Minimum discharge voltage |
| **43021** | Force Charge Voltage | V | Voltage for forced charging |

#### System Control

| Address | Parameter | Values | Description |
|---------|-----------|--------|-------------|
| **43008** | System Control | Bit field | Various system controls |
| **43055** | Italy Standard | 0/1 | ON/OFF |
| **43069** | Active/Reactive Power | - | Power control settings |
| **43073-43075** | EPM Settings | - | Energy management |
| **43077-43079** | Advanced Settings | - | Additional configuration |
| **43092** | Special Function | - | Reserved function |
| **43110** | Custom Setting 1 | - | User-configurable |
| **43124** | Custom Setting 2 | - | User-configurable |
| **43138-43140** | EPS Configuration | - | EPS DoD, switching time, meter type |

#### Storage Control (Address 43008 - Bit Field)

| Bit | Function | Values |
|-----|----------|--------|
| BIT0 | Max Self-Consumption Mode | 0: OFF, 1: ON |
| BIT1 | Time-Charging Mode | 0: OFF, 1: ON |
| BIT2 | Off-Grid Mode | 0: OFF, 1: ON |
| BIT3 | Battery Wakeup | 0: Disabled, 1: Enabled |
| BIT4 | Reserve Battery Mode | 0: OFF, 1: ON |
| BIT5 | Allow Grid Charging | 0: Allow, 1: Not Allow |

### 6. Password & Initialization

| Address | Function | Description |
|---------|----------|-------------|
| **0x1F00** | Password Verification | Write password to unlock (returns 0x8888 if successful) |
| **0x1F01** | Parameter Initialization | 1: Factory reset<br>2: Clear records<br>4: Restore user backup<br>5: Backup current parameters |

---

## Fault Codes (Address 0x8000)

| Code | Fault Description | Code | Fault Description |
|------|-------------------|------|-------------------|
| 0000 | No fault | 0015 | Parameter R/W error |
| 0001 | Reserved | 0016 | Hardware fault |
| 0002 | Overcurrent (acceleration) | 0017 | Motor ground short |
| 0003 | Overcurrent (deceleration) | 0018 | Reserved |
| 0004 | Overcurrent (constant speed) | 0019 | Reserved |
| 0005 | Overvoltage (acceleration) | 001A | Runtime expired |
| 0006 | Overvoltage (deceleration) | 001B | User fault 1 |
| 0007 | Overvoltage (constant speed) | 001C | User fault 2 |
| 0008 | Brake resistor overload | 001D | Power-on time up |
| 0009 | Undervoltage | 001E | Off-load |
| 000A | Inverter overload | 001F | PID feedback loss |
| 000B | Motor overload | 0028 | Fast current limit timeout |
| 000C | Input phase loss | 0029 | Motor switching fault |
| 000D | Output phase loss | 002A | Speed deviation too large |
| 000E | Module overheating | 002B | Motor overspeed |
| 000F | External fault | 002D | Motor over-temperature |
| 0010 | Communication fault | 005A | Encoder line error |
| 0011 | Contactor fault |  |  |
| 0012 | Current detection fault |  |  |

---

## Function Code Parameter Addressing

### P Group (P0-PE) - Main Parameters

**Read Address Format:**
- High byte: 0xF0 - 0xFE (group number)
- Low byte: 0x00 - 0xFF (parameter index)

**Write Address Format:**
- Without EEPROM save: High byte 0x00 - 0x0E
- With EEPROM save: High byte 0xF0 - 0xFE

**Example:** Parameter P3-12
- Read: 0xF30C
- Write (no save): 0x030C
- Write (with save): 0xF30C

### A Group (A0-AC) - Advanced Parameters

**Read Address Format:**
- High byte: 0xA0 - 0xAC (group number)
- Low byte: 0x00 - 0xFF (parameter index)

**Write Address Format:**
- Without EEPROM save: High byte 0x40 - 0x4C
- With EEPROM save: High byte 0xA0 - 0xAC

**Example:** Parameter AC-08
- Read: 0xAC08
- Write (no save): 0x4C08
- Write (with save): 0xAC08

### U Group (U0-UF) - Monitoring Parameters (Read Only)

**Read Address Format:**
- High byte: 0x70 - 0x7F (group number)
- Low byte: 0x00 - 0xFF (parameter index)

**Example:** Parameter U0-11
- Read: 0x700B

---

## Communication Examples

### Example 1: Set Communication Control Mode

**Objective:** Set P0-02 to 2 (Communication command)

**Command:** `01 06 F0 02 00 02 9A CB`

- Slave address: 01
- Function code: 06 (Write Single Register)
- Address: F002 (P0-02 with EEPROM save)
- Value: 0002
- CRC: 9A CB

### Example 2: Start Inverter

**Command:** `01 06 20 00 00 01 43 CA`

- Slave address: 01
- Function code: 06
- Address: 2000 (Control command)
- Value: 0001 (Forward run)
- CRC: 43 CA

### Example 3: Set Frequency to 10Hz

**Command:** `01 06 10 00 03 E8 94 CA`

- Slave address: 01
- Function code: 06
- Address: 1000 (Communication set value)
- Value: 03E8 (1000 decimal = 10.00Hz with 2 decimal places)
- CRC: 94 CA

### Example 4: Stop Inverter

**Command:** `01 06 20 00 00 06 02 08`

- Slave address: 01
- Function code: 06
- Address: 2000
- Value: 0006 (Deceleration stop)
- CRC: 02 08

### Example 5: Read Running Frequency

**Command:** `01 04 10 01 00 01 XX XX`

- Slave address: 01
- Function code: 04 (Read Input Registers)
- Starting address: 1001 (Running frequency)
- Number of registers: 0001
- CRC: XX XX (calculated)

---

## CRC-16 Calculation

The Modbus-RTU protocol uses CRC-16 for error checking:

1. Initialize CRC register to 0xFFFF
2. XOR each data byte with the low byte of CRC
3. Shift right 8 times, XORing with 0xA001 if LSB was 1
4. Append CRC to message (low byte first, then high byte)

---

## Important Notes

1. **Inter-frame Interval:** Minimum 3.5 character times between frames
2. **Communication Timeout:** Set Fd-04 to monitor communication health
3. **EEPROM Writes:** Use non-EEPROM addresses for frequent updates to preserve EEPROM life
4. **Data Format:** Most parameters use 2 decimal places (value 1000 = 10.00)
5. **Battery Communication:** For lithium batteries, select appropriate type in LCD Program 5:
   - "LIB" for generic lithium
   - "PYL" for Pylontech
   - "WEC" for WECO
   - "SOL" for Soltaro
6. **Response Time:** Allow adequate response delay (Fd-03) based on system requirements

---

## Protocol Versions

- **SKI780 Protocol:** Standard VFD/frequency converter protocol
- **Hybrid Inverter Protocol:** Extended protocol for solar hybrid inverters with battery management

Always verify the specific model's documentation as register addresses may vary between different SAKO inverter series.

---

## References & Source Documentation

### Official SAKO Documentation

1. **SAKO SKI780-485 Communication Protocol**
   - Source: [https://www.sakohz.com/download/20210103160427458.pdf](https://www.sakohz.com/download/20210103160427458.pdf)
   - Description: Complete Modbus protocol specification for SKI780 series frequency converters
   - Protocol version: Standard Modbus-RTU

2. **RS485_MODBUS RTU Hybrid Inverter Protocol (V002B000D012)**
   - Source: [https://akkudoktor.net/uploads/short-url/kbwIjN8pl8idrCP04UstaxtSmlC.pdf](https://akkudoktor.net/uploads/short-url/kbwIjN8pl8idrCP04UstaxtSmlC.pdf)
   - Description: Comprehensive protocol for SAKO hybrid solar inverters with battery management
   - Last revision: 2020 (V002B000D012)
   - Includes: PV monitoring, battery BMS, grid management, energy statistics

3. **SAKO SUNON IV 4.2KVA-6.2KVA User Manual**
   - Source: [https://sakopower.com/wp-content/uploads/2024/04/510-058000-003_SUNON-IV-4.2KVA-6.2KVA-User-Manual.pdf](https://sakopower.com/wp-content/uploads/2024/04/510-058000-003_SUNON-IV-4.2KVA-6.2KVA-User-Manual.pdf)
   - Description: User manual with RS485 communication setup and BMS integration
   - Updated: 2024

### Additional Resources

4. **SAKO Official Website - Downloads**
   - Main site: [https://sakopower.com](https://sakopower.com)
   - Technical documentation: [https://www.sakohz.com](https://www.sakohz.com)
   - Support: Check manufacturer website for latest protocol updates

5. **Community Resources**
   - DIY Solar Forum - Modbus discussions: [https://diysolarforum.com/threads/recommendations-for-inverters-with-full-modbus-protocol-support-and-register-maps.98392/](https://diysolarforum.com/threads/recommendations-for-inverters-with-full-modbus-protocol-support-and-register-maps.98392/)

### Related Standards

- **Modbus-RTU Protocol Specification**: Standard serial communication protocol
- **RS485 Interface Standard**: Physical layer specification
- **SunSpec Alliance**: Industry standard for solar inverter communication (reference for comparison)

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| Feb 2026 | 1.0 | Initial compilation from official SAKO documentation |

---

*Document compiled from official SAKO technical documentation*  
*Last updated: February 4, 2026*

**Disclaimer:** Always refer to the official manufacturer documentation for your specific inverter model. Register addresses and protocol details may vary between different SAKO inverter series and firmware versions.
