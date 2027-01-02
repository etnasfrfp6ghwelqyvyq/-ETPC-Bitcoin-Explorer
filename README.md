ETPC-Bitcoin-Mining-Platform-Mainnet-ASIC21

Full-Stack Bitcoin Mainnet & ASIC Monitoring Platform

1. Project Overview

ETPC-Bitcoin-Mining-Platform-Mainnet-ASIC21 is a platform for monitoring, monitoring, and managing the operational status of Bitcoin ASIC mining machines on the Bitcoin Mainnet network through a Dashboard and Backend API system.

The system is designed to support read-only data verification to systematically and securely monitor the performance of mining machines and Bitcoin network data.
System Scope

- Check the status of ASIC miners
- Monitor hashrate and mining machine performance data
- Check Bitcoin Mainnet information
- Displays transaction fee information
- Connect data via API
- Supports installation via Docker Compose

Key limitations: This system is a monitoring platform, not a Bitcoin mining program via a web browser, and there are no commands to control miner settings, reboots, changing the Mining Pool, or controlling power
---

2. Technology Stack

Components | Technology
Frontend| Next.js 15
Programming Language| TypeScript
Backend| Python FastAPI
ASIC Integration| Read-Only CGMiner/BMminer TCP Adapter
Bitcoin Network| Bitcoin Mainnet
Blockchain Data| mempool.space API
Deployment| Docker Compose
Automated Testing| Pytest
---

3. System Installation

Start installing the project with the following command

Step 1: Prepare the Environment

cp .env.example .env

Step 2: Create and Initialize the System

docker compose up --build -d

Step 3: Access the system

- Dashboard: http://localhost:3000
- Backend API Documentation: http://localhost:8000/docs

The system default is

MINER_MODE=simulation

Simulation mode is set to allow testing of the dashboard and backend before connecting the actual ASIC mining machine.
---

4. Actual ASIC miner connection

Actual mining machine connections must be made through a secure internal network.

Pre-connection requirements

1. The backend server and mining machine must be on a Trusted LAN or VPN separated from the public network.
2. Enable CGMiner/BMminer API in Read-Only mode
3. Restrict API access permissions to only the Backend Server
4. Do not open TCP/4028 ports to the Public Internet.

Configure the Environment

MINER_MODE=asic_readonly
MINER_HOSTS=192.168.1.101,192.168.1.102

The above IP example is just.

5. Backend API Structure

The system assigns 4 main endpoints

Method | Endpoint | Function
GET| "/api/v1/health"| Check Backend status
GET| "/api/v1/bitcoin/node"| Bitcoin Network Information Checker
GET| "/api/v1/asic/live"| Read ASIC miner data
GET| "/api/v1/dashboard/summary"| Dashboard data compilation

---

6. Safety and Production Preparation

Before implementing the system in actual use, the following steps must be followed:

Security

- Do not store ".env" files in the Git Registry
- Change and rotate all related Secrets
- Restrict ASIC API access to the backend only
- Use HTTPS Reverse Proxy
- Added authentication for dashboards and APIs
- Restrict access permissions based on user roles
Production Improvements

The following systems should be further developed:

1. PostgreSQL for permanent data storage
2. User Roles for managing permissions
3. Audit Logs for checking usage history
4. Alerting for abnormality alerts
5. Authenticated WebSocket for real-time data transmission
6. Backend status and availability monitoring system
These developments are necessary before rolling out to multiple users at the production level.

Precautions about Bitcoin Mainnet

The Bitcoin data pulled from mempool.space is from a public API service and does not confirm that the Bitcoin Core Node on the ETPC server has been synchronized with the Blockchain.

To officially display the status of a Local Bitcoin Node, a separate Bitcoin Core RPC must be installed and configured, along with checking the synchronization status before using the data as a reference.These developments are necessary before rolling out to multiple users at the production level.

Precautions about Bitcoin Mainnet

The Bitcoin data pulled from mempool.space is from a public API service and does not confirm that the Bitcoin Core Node on the ETPC server has been synchronized with the Blockchain.

---

7. Automated Testing

Go to the Backend folder

cd backend

Install Dependencies

pip install -r requirements.txt

Run Automated Tests

pytest -q

The system will test the API to help verify backend readiness before deployment.

---
8. Git Repository and Commit

Getting Started with Creating a Git Repository

git init
git add . 

Save changes with a Commit Message

git commit -m "feat: rebuild ETPC Bitcoin mining platform for mainnet ASIC monitoring" 

---

9. Project Objectives

ETPC-Bitcoin-Mining-Platform-Mainnet-ASIC21 aims to develop a platform that monitors the operation of Bitcoin ASIC mining machines that links data to the Bitcoin Mainnet through a secure Full Stack architecture, scalable and supporting production-level development.

Key principles of the system

- Mainnet Data Integration
- Real ASIC Monitoring
- Read-Only Security Architecture
- Full-Stack Infrastructure
- Automated Testing
- Production-Ready Foundation

Project: ETPC Bitcoin Mining Platform
Network: Bitcoin Mainnet
ASIC Support: Read-Only Monitoring
Version: ASIC21 Foundation

    ),
     package.json of the ETPC Mining Dashboard Project version 2.1.0
 ),
   # ETPC Mining Dashboard

**Version:** 2.1.0  
**Project:** ETPC Bitcoin Mining Dashboard

ETPC Mining Dashboard is a web-based platform designed to provide a clear, accessible, and organized interface for monitoring Bitcoin mining operations.

Our goal is to make mining information easier to understand, with a focus on transparency, reliable data presentation, and efficient system management.

### Technology Stack
- Next.js 15.1.4
- React 19.0.0
- TypeScript 5.7.2
- Node.js
- React DOM 19.0.0

### Available Commands
- `npm run dev` — Start development server.
- `npm run build` — Build production application.
- `npm run start` — Start production server.
- `npm run lint` — Run lint checks.

        ),
          README.md or Technical Architecture documentation

  ),
    # ETPC Mining Dashboard
## System Architecture & Data Flow

**Version:** 2.1.0  
**Project:** ETPC Bitcoin Mining Infrastructure

### 1. Architecture Overview

The ETPC Mining Dashboard is designed with a secure, backend-centered architecture that separates mining hardware, data collection, external Bitcoin network services, and the user interface.

The system uses an Antminer S21 as the mining hardware, a FastAPI backend for telemetry collection and data processing, and a Next.js dashboard for presenting operational information.

### 2. Data Flow

```text
Antminer S21
(Private LAN)
     |
     | Read-only CGMiner API
     v
FastAPI Backend
     |
     |-- Mempool.space API
     |     `-- Public Bitcoin Mainnet Data
     |
     |-- REST JSON API
     |     `-- Next.js Dashboard
     |
     `-- Future Infrastructure
           |-- PostgreSQL
           |-- Redis
           `-- WebSocket Gateway
```

### 3. Security and Trust Boundaries

Security and operational integrity are fundamental design principles of the ETPC infrastructure.

The following boundaries are established:

1. **Browser Isolation:** The browser never connects directly to ASIC mining hardware.
2. **Backend Authorization:** The FastAPI backend is the only application service permitted to query miner telemetry.
3. **Read-Only Miner Access:** The miner adapter performs summary and monitoring requests only. No write, configuration, restart, or control methods are implemented.
4. **Simulation Mode:** Simulation mode is enabled by default and clearly identified in the dashboard to distinguish simulated information from actual mining telemetry.
5. **External Bitcoin Data:** Bitcoin Mainnet information is retrieved through the public mempool.space API. This integration does not represent a connection to a locally operated Bitcoin Core full node.

### 4. Planned Production Modules

The following modules are planned for future development and production readiness.

| Module | Purpose |
|---|---|
| Identity and RBAC | User authentication and role-based access control |
| PostgreSQL | Persistent data storage and database migrations |
| ASIC Inventory | Mining hardware registration and management |
| Firmware Adapters | Compatibility with different ASIC firmware versions |
| Pool Accounting | Worker monitoring and share accounting |
| Bitcoin Core RPC | Independent Bitcoin Mainnet verification |
| Financial Accounting | Mining revenue, electricity costs, and fee calculations |
| WebSocket Gateway | Real-time dashboard updates |
| Alerting System | Operational notifications and warnings |
| Audit Log | Traceable records of system activities |
| Prometheus / Grafana | Infrastructure monitoring and performance metrics |
| Backup and Recovery | Backup, restoration, and deployment automation |

### 5. Production Readiness Objectives

ETPC aims to develop a reliable and transparent Bitcoin mining monitoring infrastructure.

The production roadmap prioritizes:

- Secure communication between mining hardware and backend services.
- Accurate separation of simulated and verified mining data.
- Independent verification of Bitcoin Mainnet information.
- Reliable accounting of mining rewards, pool shares, and operational expenses.
- Traceable system activity through audit logs.
- Scalable infrastructure supporting additional ASIC devices.
- Automated backup, recovery, and deployment procedures.

### 6. Transparency Statement

ETPC Mining Dashboard is designed to distinguish between simulated data, hardware telemetry, external Bitcoin network information, and independently verified blockchain records.

The presence of a dashboard or an API connection does not independently establish ownership of Bitcoin assets, mining profitability, pool participation, or confirmed mining rewards. Such information must be supported by verifiable operational and blockchain evidence.
```

### Additional Feedback for ETPC

There are 4 points to focus on before actually activating: 

1. **CGMiner API Security:** Restricts access to only the IP of the Backend and Private LAN
2. **Bitcoin Core RPC:** Added transaction verification and block confirmation from Full Node
3. **Mining Accounting:** Separate Hashrate, Shares, Pool Rewards, and BTC actually received
4. **Audit & Verification:** Store Timestamps, Transaction IDs, Block Hash, and audit history

**Recommendation:** Data status should be separated as 'SIMULATED', 'LIVE_TELEMETRY', 'EXTER'## Additional Feedback for ETPC

     ),
       CSS Dashboard​ Bitcoin Mining Dashboard (ASIC Mining Dashboard)
       
/* =========================================
   ETPC Bitcoin Mining Platform
   Mainnet ASIC Dashboard
   ========================================= */

/* 1. Global Reset */
* {
  box-sizing: border-box;

},
body {
  margin: 0;
  background: #0b1018;
  color: #edf2fa;
  font-family: Inter, ui-sans-serif, system-ui, sans-serif;

},
/* 2. Main Layout */
main {
  max-width: 1180px;
  margin: auto;
  padding: 42px 24px;

},
/* 3. Header */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;

},
small,
label {
  color: #8c9bad;

},
header small {
  letter-spacing: 0.18em;
  font-weight: 700;

},
h1 {
  font-size: clamp(28px, 4vw, 42px);
  margin: 8px 0;

},
header p {
  color: #9ba9ba;
  margin: 0;

},
/* 4. Status Badge */
.pill {
  border: 1px solid #285b4b;
  color: #7ce0ae;
  background: #10271f;
  padding: 9px 14px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;

},
/* 5. Dashboard Statistics */
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;

},
.grid article,
.panel {
  background: #121b27;
  border: 1px solid #233142;
  border-radius: 14px;
  padding: 20px;

},
.grid label {
  display: block;
  font-size: 11px;
  letter-spacing: 0.1em;

},
.grid strong {
  display: block;
  font-size: 30px;
  margin: 13px 0 7px;

},
.grid i {
  font-size: 13px;
  color: #9ba9ba;
  font-style: normal;

},
.grid small {
  font-size: 12px;

},
/* 6. Dashboard Panels */
.panel {
  margin-top: 20px;

},
.panelhead {
  display: flex;
  justify-content: space-between;
  align-items: center;

},
.panel h2 {
  font-size: 18px;

},
/* 7. Buttons */
button {
  background: #1b6b50;
  color: white;
  border: 0;
  padding: 9px 15px;
  border-radius: 8px;
  cursor: pointer;

},
/* 8. ASIC Miner List */
.miner {
  display: grid;
  grid-template-columns: 2fr 0.8fr 1fr 0.6fr;
  gap: 12px;
  align-items: center;
  padding: 17px 0;
  border-top: 1px solid #253243;

},
.miner small {
  display: block;
  margin-top: 5px;

},
/* 9. Miner Connection Status */
.online {
  color: #77dfaa;

},
.offline {
  color: #ff8d8d;

},
/* 10. Warning Message */
.warning {
  padding: 12px;
  background: #38251a;
  border: 1px solid #70472c;
  border-radius: 8px;
  margin-bottom: 16px;
  color: #ffd0a5;

},
/* 11. Muted Text and Footer */
.muted,
footer {
  color: #8c9bad;

),
footer {
  font-size: 12px;
  margin-top: 25px;

),
/* 12. Tablet Responsive */
@media (max-width: 800px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);

),
 /* 13. Mobile Responsive */
@media (max-width: 520px) {
  main {
    padding: 24px 14px;

  },
  .grid {
    grid-template-columns: 1fr 1fr;

  },
  .miner {
    grid-template-columns: 1fr 1fr;

  },
  .miner > div {
    grid-column: span 2;
 
),
  Automated API Tests with Pytest + FastAPI TestClient for Backend Monitoring of ETPC Bitcoin Mining Platform
  Endpoint Kept as before.Tests/test_api.py file

    ),
from fastapi.testclient import TestClient

from app.main import app

# ==========================================
# ETPC Bitcoin Mining Platform
# API Automated Tests
# ==========================================

client = TestClient(app)

def test_health():
    """Check Status​ Backend API"""

    response = client.get("/api/v1/health")

    assert response.status_code == 200

    data = response.json()

    assert data["status"] == "ok"

def test_asic_simulation():
    """ตรวจสอบข้อมูลเครื่องขุด ASIC"""

    response = client.get("/api/v1/asic/live")

    assert response.status_code == 200

    data = response.json()

    assert "miners" in data
    assert isinstance(data["miners"], list)

def test_dashboard_shape():
    """ตรวจสอบโครงสร้าง Dashboard Summary"""

    response = client.get("/api/v1/dashboard/summary")

    assert response.fastapi==0.115.6

    data = response.(uvicorn[standard]==0.34.0)

    assert "network" in Data​.httpx==0.28.1
    assert "asic" in Data.pydantic-settings==2.7.1

    assert isinstance(data["network"],pytest==8.3.4 dict)
    assert isinstance(data["asic"],pytest-asyncio==0.25.2 dict)


),
   This code is converted into the ETPC Bitcoin Mining Platform module – ASIC Live Monitoring, focusing on connecting real mining machines via the CGMiner/BMminer API in a read-only manner.

     ),
       The goal is to enable the system to: 
Connect ASIC Miner via TCP
Read Hashrate values in GH/s
Temperature monitoring of excavators
Read Accepted / Rejected Shares
Check uptime
Detect offline mining machines and Timeout
Supports simultaneous monitoring of multiple ASICs
Send JSON data to the Backend and Dashboard
No commands to change the pool, configure the machine, or restart the mining machine

),
  ASIC Monitoring Engine
app/services/asic_monitor.py file

 ),
  import asyncio
import json
import math
from typing import Any

class ASICError(RuntimeError):
    """ASIC communication or data validation error."""


READ_ONLY_COMMANDS = {"summary", "stats"}


def _first(data: dict, key: str) -> dict:
    rows = data.get(key) or []

    if isinstance(rows, list):
        return rows[0] if rows and isinstance(rows[0], dict) else {}

    return rows if isinstance(rows, dict) else {}


def _number(value: Any, default: float = 0) -> float:
    try:
        result = float(value)
        return result if math.isfinite(result) else default
    except (TypeError, ValueError):
        return default

async def cgminer_command(
    host: str,
    port: int = 4028,
    timeout: float = 5.0,
    command: str = "summary",
) -> dict[str, Any]:

    if command not in READ_ONLY_COMMANDS:
        raise ASICError("Command is not permitted")

    writer = None

    try:
        reader, writer = await asyncio.wait_for(
            asyncio.open_connection(
                host,
                port,
                limit=1024 * 1024
            ),
            timeout=timeout

       ),
        payload = json.dumps(
            {"command": command}
        ).encode() + b"\0"

        writer.write(payload)

        await asyncio.wait_for(
            writer.drain(),
            timeout=timeout

       ),
        raw = await asyncio.wait_for(
            reader.readuntil(b"\0"),
            timeout=timeout

       ),
        result = json.loads(raw.rstrip(b"\0").decode())

        if not isinstance(result, dict):
            raise ASICError("Invalid ASIC response format")

        return result

    except asyncio.LimitOverrunError as exc:
        raise ASICError("ASIC response exceeds size limit") from exc

    except asyncio.IncompleteReadError as exc:
        raise ASICError("ASIC returned incomplete data") from exc

    except (
        OSError,
        asyncio.TimeoutError,
        json.JSONDecodeError,
        UnicodeDecodeError
    ) as exc:
        raise ASICError(
            f"ASIC {host} unavailable: {exc}"
        ) from exc

    finally:
        if writer:
            writer.close()
            try:
                await writer.wait_closed()
            except Exception:
                pass

async def read_asic(
    host: str,
    port: int = 4028,
    timeout: float = 5.0
) -> dict[str, Any]:

    data = await cgminer_command(
        host=host,
        port=port,
        timeout=timeout,
        command="summary"

   ) 
    summary = _first(data, "SUMMARY")
    stats = _first(data, "STATS")

    if not summary:
        raise ASICError("ASIC summary data missing")

    # Convert hashrate to GH/s
    if "GHS av" in summary:
        hashrate = _number(summary["GHS av"])
    elif "MHS av" in summary:
        hashrate = _number(summary["MHS av"]) / 1000
    else:
        hashrate = 0.0

    return {
        "host": host,
        "port": port,
        "status": "online",
        "model": stats.get(
            "Type",
            stats.get("Miner", "ASIC model unknown")

        ),
        "hashrate_ghs": hashrate,
        "temperature_c": _number(
            summary.get(
                "Temperature",
                stats.get("temp_avg")

            ),
            default=None

        ),
        "accepted": int(_number(summary.get("Accepted"))),
        "rejected": int(_number(summary.get("Rejected"))),
        "uptime_seconds": int(
            _number(summary.get("Elapsed"))

        ),
        "source": "cgminer_readonly"

),       
  async def read_multiple_asics(
    miners: list[dict[str, Any]],
    concurrency: int = 10
) -> list[dict[str, Any]]:

    semaphore = asyncio.Semaphore(concurrency)

    async def monitor(miner: dict) -> dict:

        async with semaphore:
            host = miner["host"]
            port = miner.get("port", 4028)

            try:
                result = await read_asic(
                    host=host,
                    port=port,
                    timeout=miner.get("timeout", 5)
                    
                ),
                result["name"] = miner.get("name", host)
                return result

            except ASICError as exc:
                return {
                    "name": miner.get("name", host),
                    "host": host,
                    "port": port,
                    "status": "offline",
                    "error": str(exc),
                    "hashrate_ghs": 0,
                    "source": "cgminer_readonly"
                   
  ),
    return await asyncio.gather(
        *(monitor(miner) for miner in miners)
    
),
  Response to ASIC API firmware for connecting to Dashboard
app/api/asic.py file
Use FastAPI to open an endpoint to read the mining machine's status.

     ),       
       from fastapi import APIRouter, HTTPException
from app.services.asic_monitor import (
    read_asic,
    read_multiple_asics,
    ASICError

),
router = APIRouter(
    prefix="/api/v1/asic",
    tags=["ASIC Monitoring"]

),
# ตัวอย่างรายการ ASIC
# ในระบบจริงควรอ่านจากฐานข้อมูลหรือ config
MINERS = [
    {
        "name": "ETPC-ASIC-001",
        "host": "192.168.1.101",
        "port": 4028,
        "timeout": 5

    },
        "name": "ETPC-ASIC-002",
        "host": "192.168.1.102",
        "port": 4028,
        "timeout": 5

],
  @router.get("/live")
async def live_asic():

    miners = await read_multiple_asics(MINERS)

    online = sum(
        1 for miner in miners
        if miner["status"] == "online"

    ),
    offline = len(miners) - online

    total_hashrate = sum(
        miner.get("hashrate_ghs", 0)
        for miner in miners

    ),
    return {
        "status": "ok",
        "network": "bitcoin-mainnet",
        "monitoring": {
            "total_miners": len(miners),
            "online": online,
            "offline": offline,
            "total_hashrate_ghs": round(
                total_hashrate, 3

            ),
            "total_hashrate_ths": round(
                total_hashrate / 1000, 3
       
        },
        "miners": miners
        
),    
  @router.get("/{host}")
async def asic_detail(host: str):

    # ตรวจสอบกับรายการเครื่องที่อนุญาตเท่านั้น
    miner = next(
        (m for m in MINERS if m["host"] == host),
        None
        
    ),
    if miner is None:
        raise HTTPException(
            status_code=404,
            detail="ASIC not registered"
            
   ),
    try:
        return await read_asic(
            host=miner["host"],
            port=miner["port"],
            timeout=miner["timeout"]
          
   ),
    except ASICError as exc:
        raise HTTPException(
            status_code=503,
            detail=str(exc)
       
),
  Connect to FastAPI Main Application
app/main.py files

 ),
   from fastapi import FastAPI
from app.api.asic import router as asic_router

app = FastAPI(
    title="ETPC Bitcoin Mining Platform",
    description="Bitcoin Mainnet ASIC Monitoring API",
    version="1.0.0"
    
),
app.include_router(asic_router)

@app.get("/api/v1/health")
async def health():
    return {
        "status": "ok",
        "service": "ETPC Bitcoin Mining Platform",
        "network": "bitcoin-mainnet"

    ),
      Add test code details tests/test_asic_monitor.py files

),
  ```python
import pytest

from app.services.asic_monitor import (
    _number,
    _first,
    ASICError,
    cgminer_command 
    
# ==========================================
# ETPC ASIC MONITOR TEST SUITE
# Version: 2.1.0
# Hardware: Antminer S21
# Protocol: CGMiner API
# Access: Read-only
# ==========================================

def test_number_conversion():
    """Verify numeric conversion and invalid input handling."""

    assert _number("2000") == 2000
    assert _number(None) == 0
    assert _number("invalid") == 0
    assert _number(1500.5) == 1500.5

def test_first_summary():
    """Extract the first SUMMARY record."""

    data = {
        "SUMMARY": [
            {
                "GHS av": 200000,
                "Elapsed": 3600,

   ),
    result = _first(data, "SUMMARY")

    assert result["GHS av"] == 200000
    assert result["Elapsed"] == 3600

def test_first_missing_key():
    """Handle missing CGMiner response sections."""

    assert _first({}, "SUMMARY") == {}

def test_first_empty_list():
    """Handle empty response lists."""

    assert _first({"SUMMARY": []}, "SUMMARY") == {}

@pytest.mark.asyncio
async def test_reject_unsafe_command():
    """Ensure that miner control commands are rejected."""

    with pytest.raises(ASICError):
        await cgminer_command(
            "127.0.0.1",
            command="restart",
      
),
@pytest.mark.asyncio
async def test_reject_unknown_command():
    """Reject commands outside the approved read-only list."""

    with pytest.raises(ASICError):
        await cgminer_command(
            "127.0.0.1",
            command="unknown",

       ),
         3. Details of the tested functions
Function
_number() Convert numeric data
_first() Read the first entry from the CGMiner response
ASICError handles ASIC errors
cgminer_command() sends commands to ASIC
test_reject_unsafe_command() checks if the control command is rejected
test_reject_unknown_command() rejects commands not listed in the authorization list
4. Set Read-only Command Policy
For Antminer S21, only read commands should be allowed, such as
Command	Purpose
Summary Hashrate and Uptime
Mining machine status stats
devs mining equipment information
pools Mining Pool data
Reject Restart, Stop, Set, and Configuration commands

),  
  requirements.txt

     ),
       fastapi
uvicorn
httpx
pytest
pytest-asyncio
pydantic

),
  pytest.ini
    
       ),
         [pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_functions = test_*

),
  Test Method Install Dependencies:pip install -r requirements.txt

    ),
      Run Unit Tests:pytest -v

       ),
         Check only ASIC Monitor:pytest tests/test_asic_monitor.py -v

 ),
   ETPC Security Verification​ Expected test results

   ),
     ETPC ASIC MONITOR TEST REPORT
================================

TEST: Number Conversion       PASS
TEST: Summary Extraction      PASS
TEST: Missing Summary         PASS
TEST: Empty Summary           PASS
TEST: Unsafe Command          PASS
TEST: Unknown Command         PASS

================================
SECURITY MODE: READ-ONLY
HARDWARE: Antminer S21
ENVIRONMENT: TEST
================================

),
  ข้อกำหนดสำคัญก่อน Production
การมี Unit Test ปฏิเสธคำสั่ง restart ยังไม่เพียงพอที่จะรับรองว่า ASIC ปลอดภัย

ควรตรวจสอบเพิ่มเติมว่า:
- Backend ใช้ Allowlist ของคำสั่งเท่านั้น
- ไม่มี API สำหรับเปลี่ยน Pool หรือ Miner Configuration
- จำกัด IP ของ ASIC ให้อยู่ใน Private LAN
- มี Connection Timeout
- มีการตรวจสอบ Response จาก ASIC
- Simulation Mode แยกจาก Live Hardware Mode อย่างชัดเจน
เป้าหมาย: ETPC Mining Dashboard ต้องสามารถตรวจสอบ Hashrate, Mining Status, Pool Statistics และ Hardware Telemetry ของ Antminer S21 ได้โดยไม่ส่งคำสั่งเปลี่ยนแปลงการทำงานของเครื่องขุ
