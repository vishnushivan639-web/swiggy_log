# Real-Time Parallel Log Aggregation Engine with Custom Socket Slicing

## Project Overview

This project is a Python-based Real-Time Parallel Log Aggregation Engine developed for Big Data Analytics. The system simulates multiple branch servers that continuously generate log data. A multi-threaded log harvester collects these logs through TCP socket connections, validates them using regular expressions, partitions them dynamically based on service and severity level, stores them in custom binary format, and provides real-time ingestion statistics.

---

## Project Features

- Multi-threaded log collection
- TCP Socket communication
- Custom socket slicing
- Regular Expression (Regex) log validation
- Dynamic log partitioning
- Binary log storage
- Real-time log ingestion statistics
- Binary log reader for verification

---

## Technologies Used

- Python 3
- Socket Programming
- Multi-threading
- Regular Expressions (Regex)
- Struct Module
- File Handling
- Binary Data Encoding

---

## Project Structure

```
Big Data Task1/
│── log_server_simulator.py
│── log_harvester_demon.py
│── read_binary_logs.py
│── partitions/
│    ├── swiggy-chennai_INFO.bin
│    ├── swiggy-chennai_ERROR.bin
│    ├── swiggy-bangalore_INFO.bin
│    ├── swiggy-mumbai_WARNING.bin
│    └── ...
└── README.md
```

---

## How to Run the Project

### Step 1

Start the simulated branch servers.

```bash
python log_server_simulator.py
```

---

### Step 2

Start the Log Harvester Daemon.

```bash
python log_harvester_demon.py
```

---

### Step 3

Read any generated binary partition file.

```bash
python read_binary_logs.py partitions/swiggy-chennai_INFO.bin
```

---

## Workflow

1. Simulated branch servers generate log data.
2. The Log Harvester connects to all servers simultaneously.
3. Incoming logs are validated using Regex.
4. Valid logs are converted into structured payloads.
5. Logs are partitioned dynamically by service and log level.
6. Records are stored as compact binary files.
7. The Binary Reader decodes and displays stored records.

---

## Output

- Real-time log streaming
- Live ingestion statistics
- Binary partition files
- Decoded readable log records

---

## Learning Outcomes

- TCP Socket Programming
- Parallel Processing using Threads
- Binary File Encoding
- Custom Socket Slicing
- Log Aggregation
- Dynamic Partitioning
- Big Data Data Ingestion Concepts

---

## Author

**A. Vishnu Lakshmi**
