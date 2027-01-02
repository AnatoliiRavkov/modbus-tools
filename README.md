<h1 align="center">Modbus Tools</h1>

<p align="center">
  <b>Free Modbus master (poll) for Windows 7–11</b><br>
  Read and write PLCs, meters and drives over Modbus TCP, TLS, UDP, RTU and ASCII. No installation.
</p>

<p align="center">
  <a href="https://github.com/AnatoliiRavkov/modbus-tools/releases/latest"><img src="https://img.shields.io/github/v/release/AnatoliiRavkov/modbus-tools?label=version" alt="Latest version"></a>
  <a href="https://github.com/AnatoliiRavkov/modbus-tools/releases"><img src="https://img.shields.io/github/downloads/AnatoliiRavkov/modbus-tools/total?label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%207%E2%80%9311-0e7490" alt="Platform">
  <img src="https://img.shields.io/badge/price-free-3C9A5F" alt="Free">
</p>

<p align="center">
  <a href="https://scadora.app/tools/modbus-tools/"><b>Website</b></a> ·
  <a href="https://github.com/AnatoliiRavkov/modbus-tools/releases/latest"><b>Download</b></a> ·
  <a href="#на-русском"><b>На русском</b></a>
</p>

![Modbus Tools](docs/modbus-tools.png)

This repository hosts **downloads and release notes only**. Modbus Tools is free to use, including commercially.

## Download

Get `modbus-tools-<version>-win7-x86.exe` from **[Releases](https://github.com/AnatoliiRavkov/modbus-tools/releases/latest)** and run it: there is nothing to install. It is a 32-bit build that runs on 32- and 64-bit Windows 7 SP1, 8.1, 10 and 11. Every release lists the SHA-256 checksum. The file is not code-signed yet, so Windows SmartScreen may warn you: compare the checksum, then choose *More info → Run anyway*.

## What it does

- Modbus TCP, Modbus TCP Security (TLS), Modbus UDP, RTU and ASCII over a COM port, RTU and ASCII over TCP and UDP
- Several polls at once; 16/32/64-bit integers, float, double and strings with byte and word swap, two-point scaling with units, a register analyzer
- Write functions 05, 06, 15 and 16, single bits of a holding register; traffic log, live chart, communication statistics, a register map, search for addresses, unit IDs and values, test center
- Register snapshots in JSON: compare with the device and restore a selected range with a read-back check
- Register map import from CSV with automatic splitting of large ranges; a map editor with names, units and scaling; comparison of two polls; a Float32/64 byte order hint from a known value
- CSV, SQLite and Excel logging, workspaces, printing; English and Russian interface

## Feedback

Found a bug or missing a feature? Open an **[issue](https://github.com/AnatoliiRavkov/modbus-tools/issues)** with the version, what you did and what happened.

## All Scadora repositories

| | What it is |
| --- | --- |
| **[Scadora](https://github.com/AnatoliiRavkov/scadora-releases)** | Free SCADA and HMI for Windows: screen editor, PLC drivers, alarms, trends, web HMI |
| **[Modbus Tools](https://github.com/AnatoliiRavkov/modbus-tools)** (this one) | Modbus master: poll and write devices over TCP, RTU and ASCII |
| **[Modbus Simulator](https://github.com/AnatoliiRavkov/modbus-simulator)** | Modbus slave simulator: test a SCADA or a master without hardware |
| **[Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge)** | OPC UA server for Modbus, Siemens S7, Omron, Mitsubishi, IEC 104, M-Bus and DLMS devices |
| **[Scadora OPC UA Client](https://github.com/AnatoliiRavkov/scadora-opc-ua-client)** | OPC UA client: browse, monitor, chart and write tags of any OPC UA server |
| **[Scadora BACnet Explorer](https://github.com/AnatoliiRavkov/scadora-bacnet-explorer)** | BACnet/IP explorer: find controllers, read objects, check command priorities and schedules |
| **[Scadora Meter Tools](https://github.com/AnatoliiRavkov/scadora-meter-tools)** | Meter reader for M-Bus and DLMS/COSEM, Wireless M-Bus telegram decoder |
| **[Scadora Alarm Notifier](https://github.com/AnatoliiRavkov/scadora-alarm-notifier)** | Alarm messages from Modbus TCP and OPC UA tags to Telegram, e-mail and webhooks |
| **[Scadora Protocol Gateway](https://github.com/AnatoliiRavkov/scadora-protocol-gateway)** | Modbus TCP/RTU gateway: serve Siemens S7, OPC UA and RTU data to Modbus clients |
| **[Scadora Modbus TCP Analyzer](https://github.com/AnatoliiRavkov/scadora-modbus-tcp-analyzer)** | Modbus TCP capture analyzer: requests, replies, latency, timeouts and a register map from PCAP files |
| **[Scadora S7 Tools](https://github.com/AnatoliiRavkov/scadora-s7-tools)** | Siemens S7 watch table: read, chart and write tags without TIA Portal |
| **[Scadora Serial Terminal](https://github.com/AnatoliiRavkov/scadora-serial-terminal)** | COM port terminal with HEX, ASCII and Modbus RTU decoding |
| **[Scadora Data Logger](https://github.com/AnatoliiRavkov/scadora-data-logger)** | Modbus TCP, OPC UA and Siemens S7 logger to SQLite and PostgreSQL |
| **[Scadora Suite](https://github.com/AnatoliiRavkov/scadora-suite)** | All twelve tools in one archive, started from one window |

All tools: **[scadora.app/tools](https://scadora.app/tools/)**.

---

## На русском

**Modbus Tools** — бесплатный Modbus-мастер для Windows 7–11: опрос и запись контроллеров, счётчиков и приводов по Modbus TCP, TLS, UDP, RTU и ASCII. Установка не нужна. Здесь лежат только файлы для скачивания и описания версий.

- **Скачать:** [последняя версия](https://github.com/AnatoliiRavkov/modbus-tools/releases/latest), страница на сайте — [scadora.app/ru/tools/modbus-tools/](https://scadora.app/ru/tools/modbus-tools/).
- **Ошибки и пожелания:** [Issues](https://github.com/AnatoliiRavkov/modbus-tools/issues), можно на русском.
- **Другие программы:** [Scadora](https://github.com/AnatoliiRavkov/scadora-releases) (SCADA и HMI), [Modbus Simulator](https://github.com/AnatoliiRavkov/modbus-simulator), [Industrial OPC Bridge](https://github.com/AnatoliiRavkov/industrial-opc-bridge), [Scadora OPC UA Client](https://github.com/AnatoliiRavkov/scadora-opc-ua-client), [все инструменты](https://scadora.app/ru/tools/).
