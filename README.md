# Post-Quantum Communication Framework for IoT Devices 🔐⚡

![IoT](https://img.shields.io/badge/IoT-blue?logo=internetofthings&logoColor=white) 
![Quantum](https://img.shields.io/badge/Quantum_Computing-purple?logo=quantconnect&logoColor=white) 
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) 
![Post-Quantum](https://img.shields.io/badge/Post--Quantum-green?logo=shield&logoColor=white) 

---

## 📖 Overview
This project introduces a **Post-Quantum Communication Framework** tailored for **resource-constrained IoT devices**, ensuring **future-proof security against quantum-based attacks**.  

It integrates **Post-Quantum Cryptography (PQC)** algorithms into IoT infrastructures while balancing **efficiency, scalability, and interoperability**.  

🌍 By securing IoT networks today, this framework ensures resilience in the upcoming **quantum era**.

---

## 🎯 Objectives
- Implement lightweight **PQC algorithms** (CRYSTALS-Kyber, Dilithium, NTRU).  
- Achieve **end-to-end secure communication** for IoT devices.  
- Ensure **compatibility** with existing IoT ecosystems (MQTT, CoAP).  
- Optimize for **low power consumption, minimal memory use, and reduced latency**.  
- Develop a **monitoring node** for real-time tracking and validation.  
- Test resilience against **classical and quantum-based attacks**.  

---

## 🚀 Key Features
- **Genesis Block Creation** → Establishes a secure blockchain ledger for device identities.  
- **PQC Encryption** → Ensures resistance against quantum algorithms like Shor’s.  
- **Monitoring Node** → Manages account balances, validates transactions, and ensures data integrity.  
- **Multi-Node Communication** → IoT nodes simulated with Java sockets for secure peer-to-peer messaging.  
- **Resilience Testing** → Attack scenarios include **MITM, Replay, and Quantum Simulation**.  
- **Hardware Reusability** → Lightweight design makes it suitable for **low-power IoT devices**.  
- **Performance Analysis** → Benchmarks PQC vs Classical cryptography in terms of **speed, memory, and throughput**.  

---

## 🛠️ Tech Stack  

**Languages, Frameworks & Tools**  
<p align="left">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Post--Quantum_Cryptography-5D3FD3?style=flat-square"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
</p>

---

## 📂 Project Structure

```plaintext
Post-Quantum-Communication-IoT/
│
├── 📘 docs/                  # Documentation, research papers, references
│   ├── PQC_Overview.pdf
│   ├── IoT_Security_Challenges.md
│   └── Research_Paper.pdf
│
├── 💻 src/                   # Core source code
│   ├── client/               # IoT device simulation nodes
│   │   └── IoTClient.java
│   ├── server/               # Central monitoring node
│   │   └── MonitoringServer.java
│   └── security/             # Cryptographic modules
│       ├── PQC_Encryption.java
│       └── BlockchainLedger.java
│
├── 🔬 simulations/            # Attack scenarios & test cases
│   ├── MITM_Attack.py
│   ├── Replay_Attack.py
│   └── Quantum_Attack_Simulation.py
│
├── 📊 analysis/              # Data logs, performance, metrics
│   ├── traffic_logs.csv
│   ├── performance_report.json
│   └── pqc_vs_classical.xlsx
│
├── 📦 resources/             # Figures, diagrams, datasets
│   ├── system_architecture.png
│   ├── block_flowchart.png
│   └── dataset_sample.csv
│
└── 📄 README.md              # Project overview (this file)
```
---
## ⚙️ Installation & Setup
```
git clone https://github.com/architkiran/Post-Quantum-Communication-IoT.git
cd Post-Quantum-Communication-IoT
```

```
javac -d build src/**/*.java
```

```
java -cp build server.MonitoringServer
```

```
java -cp build client.IoTClient
```
---
## 📊 Results & Findings

- Encryption Strength: PQC algorithms resisted simulated Shor’s attacks.

- Performance: Minimal latency added (<15%) compared to classical encryption.

- Scalability: Successfully simulated multiple IoT devices communicating securely.

- Attack Resilience: Replay & MITM attacks mitigated via enhanced PQC + Blockchain.

## 🔮 Future Work

- Extend PQC integration to real IoT hardware (ESP32, Raspberry Pi).

- Optimize PQC algorithms further for ultra-low-power IoT sensors.

- Add hybrid mode (Classical + PQC for transition phase).

- Collaboration with NIST PQC standardization efforts.
