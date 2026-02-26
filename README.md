# Telemetry Data Format Converter

## 📌 Overview

This project converts two different telemetry JSON formats into a single unified format.
It ensures consistency across device data by transforming and normalizing the input structures.

The program automatically detects the input format and converts it to the expected output format. Unit tests verify correctness.

---

## 🎯 Objective

* Accept telemetry data in **two different formats**
* Convert both into a **common unified schema**
* Ensure output matches `data-result.json`
* Pass all automated unit tests

---

## 📂 Project Structure

```
.
├── main.py
├── data-1.json
├── data-2.json
└── data-result.json
```

### Files

* **data-1.json** → Telemetry Format 1 (nested device object, ISO timestamp)
* **data-2.json** → Telemetry Format 2 (flat structure, epoch timestamp)
* **data-result.json** → Expected unified output
* **main.py** → Conversion logic + unit tests

---

## 🔄 Conversion Logic

### ✅ Format 1 Characteristics

* Contains `device` object
* Timestamp in **ISO 8601**
* Location fields are separate

**Processing steps:**

* Extract device id/type
* Convert ISO timestamp → milliseconds since epoch
* Copy location fields
* Copy data block

---

### ✅ Format 2 Characteristics

* Flat device fields
* Timestamp already in milliseconds
* Location is a **slash-separated string**

**Processing steps:**

* Split location string into components
* Map status and temperature fields
* Keep timestamp as-is

---

## 🧠 Format Detection

The program detects the format automatically:

```python
if jsonObject.get('device') is not None:
```

* If `device` exists → Format 1
* Otherwise → Format 2

---

## ▶️ How to Run

### Requirements

* Python 3.x

### Run the program

```bash
python main.py
```

### Expected output

```
OK
```

This means all unit tests passed successfully.

---

## 🧪 Unit Tests

The project uses Python’s `unittest` framework.

Tests included:

* **test_sanity** → verifies expected JSON integrity
* **test_dataType1** → validates Format 1 conversion
* **test_dataType2** → validates Format 2 conversion

---

## ⚙️ Key Functions

### `convertFromFormat1(jsonObject)`

* Handles nested device structure
* Converts ISO timestamp to epoch milliseconds

### `convertFromFormat2(jsonObject)`

* Parses slash-separated location
* Maps flat fields to unified schema

### `main(jsonObject)`

* Detects input format
* Routes to correct converter

---

## 🚀 Result

After conversion, both input formats produce the same unified output structure required by the system.

---

## 👤 Author

Balavardhan
(Forage Virtual Internship Task)
