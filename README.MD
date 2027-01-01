₿ ETPC Bitcoin Explorer v1.1
Full Stack · Bitcoin Core RPC · Mining Workflow

₿ ETPC Bitcoin Explorer
Bitcoin Core RPC · Local Node · REST API
Full-Stack Bitcoin Blockchain Explorer
� � �
ตรวจสอบข้อมูล Bitcoin Blockchain จาก Bitcoin Core Node ของคุณผ่านหน้าเว็บและ REST API
เริ่มต้นใช้งาน · API Reference · ข้อจำกัด

📑 สารบัญ
ภาพรวม
เริ่มต้นใช้งาน
REST API
ความปลอดภัยและข้อจำกัด
แผนผังระบบและการขุด
ตัวอย่างโค้ด RPC
เอกสารอ้างอิง
🌐 Overview
ETPC Bitcoin Explorer เป็นเว็บแอปสำหรับดูสถานะเครือข่าย ค้นหาบล็อกและธุรกรรม และตรวจสอบข้อมูลจาก Bitcoin Core RPC โดยใช้ Node.js 20+ และไม่ต้องติดตั้ง npm dependencies เพิ่มเติม
Dashboard
Explorer
Monitoring
Blockchain overview
Block Height / Hash
Mempool
Network status
Transaction TXID
Difficulty / Hashrate
Disclaimer: โปรเจกต์นี้เป็นอิสระ ไม่ได้มีความเกี่ยวข้องอย่างเป็นทางการกับ Bitcoin Core
🚀 Quick Start
1. ตั้งค่า Bitcoin Core
เพิ่มใน bitcoin.conf (สำหรับใช้งานในเครื่องเท่านั้น):
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
2. ตั้งค่า Environment
cp .env.example .env
แก้ไขไฟล์ .env:
PORT=3000
RPC_URL=http://127.0.0.1:8332
RPC_USER=your_username
RPC_PASSWORD=your_password
3. ทดสอบและเปิดเซิร์ฟเวอร์
npm test
npm start
เปิด Dashboard: localhost:3000
⚡ API Reference
Base URL: http://127.0.0.1:3000/api · ทุก Endpoint ใช้ GET
Endpoint
รายละเอียด
/health
ตรวจสอบการเชื่อมต่อ Node
/dashboard
ภาพรวม Blockchain
/blocks/:heightOrHash
ค้นหา Block Height / Hash
/tx/:txid
ตรวจสอบ Transaction
/mempool
Pending Transactions
/mining
Difficulty / Hashrate
/network
สถานะเครือข่าย
/compare
ข้อมูล Local Node (ยังไม่เชื่อมต่อภายนอก)
/address/:address
ยังไม่รองรับ ต้องเพิ่ม Address Indexer (501)
/health ส่งสถานะ 503 เมื่อเชื่อมต่อ Node ไม่สำเร็จ
🔐 Security & Limitations
ใช้ RPC credentials ที่ปลอดภัย และจำกัดการเข้าถึงเฉพาะ localhost
ห้ามเผยแพร่ .env หรือเปิดพอร์ต RPC สู่สาธารณะ
ต้องเชื่อมต่อ Bitcoin Core Node จริง ไม่มีข้อมูล Blockchain จำลอง
การค้นหา TXID ย้อนหลังอาจต้องเปิด txindex=1
Address History ต้องใช้ Indexer เพิ่มเติม
Compare ยังแสดงเฉพาะข้อมูลจาก Local Node
ก่อนเปิด Public API ควรเพิ่ม Authentication, HTTPS/TLS และ Rate Limiting
🧩 Architecture & Mining Workflow
การเชื่อมต่อระบบ
flowchart LR
  U[Browser Dashboard] --> A[Node.js REST API]
  A --> R[Bitcoin Core JSON-RPC]
  R --> N[Local Bitcoin Node]
  N --> B[Blockchain and Mempool]
ขั้นตอนการขุด Bitcoin (Proof of Work)
�
flowchart TD
  A[Bitcoin Core Node / Mempool] --> B[Block template]
  B --> C[Construct block header and coinbase]
  C --> D[ASIC hashes header using SHA-256 twice]
  D --> E{Hash meets network target?}
  E -- No --> F[Change nonce / extraNonce]
  F --> D
  E -- Yes --> G[Submit candidate block]
  G --> H[Node validates and broadcasts]
  H --> I[Other nodes validate and extend chain]
หมายเหตุ: ETPC Explorer แสดงข้อมูลและติดตามสถานะการขุดเท่านั้น ไม่ได้ขุด Bitcoin ด้วยตัวเอง ภาพประกอบเป็นภาพเชิงแนวคิด ไม่ใช่ข้อมูลเครือข่ายแบบเรียลไทม์ การขุดจริงต้องใช้ mining software/hardware และระบบประกอบบล็อกที่เหมาะสม
Bitcoin Core มี getblocktemplate สำหรับข้อมูลประกอบบล็อก และ submitblock สำหรับส่งบล็อกที่สร้างเสร็จแล้ว แต่โปรเจกต์นี้ไม่เปิด endpoint สำหรับส่งบล็อก เพื่อจำกัดสิทธิ์ของหน้าเว็บ
🔌 RPC Connection Example
โค้ดเชื่อมต่อ RPC จริงอยู่ที่ src/bitcoin.js และอ่านค่าจาก src/config.js โดยเก็บรหัสผ่านไว้ฝั่งเซิร์ฟเวอร์ ไม่ส่งไปยังเบราว์เซอร์
// ตัวอย่างการเรียกใช้งานจาก backend
import { rpc } from './src/bitcoin.js';

const blockchain = await rpc('getblockchaininfo');
const mempool = await rpc('getmempoolinfo');
const mining = await rpc('getmininginfo');

console.log({
  network: blockchain.chain,
  height: blockchain.blocks,
  pendingTransactions: mempool.size,
  difficulty: mining.difficulty,
  estimatedNetworkHashrate: mining.networkhashps
});
การทดสอบการเชื่อมต่อ: หลัง npm start เปิด Health Check หรือรัน:
curl http://127.0.0.1:3000/api/health
curl http://127.0.0.1:3000/api/mining
ตัวอย่างผลลัพธ์เมื่อเชื่อมต่อสำเร็จ (ค่าตัวอย่าง ไม่ใช่ข้อมูลจริง):
{"ok":true,"rpc":true,"chain":"main"}
การแก้ปัญหา: หากได้รับ 503 ให้ตรวจว่า Bitcoin Core ทำงานอยู่, URL/พอร์ตถูกต้อง, RPC credentials ตรงกัน และไฟล์ .env ไม่ได้ถูกเผยแพร่
📚 Reference
Bitcoin Core RPC Documentation
Bitcoin Developer Guide: Mining
Visual in this file was generated with Microsoft Copilot.

ETPC Bitcoin Explorer · v1.0.0
Local Node · Blockchain Verification · REST API

),
  ETPC Bitcoin Mining Platform Mainnet ASIC v1.0.0
# Changelog

All notable changes to the **ETPC Bitcoin Mining Platform** will be documented in this file.

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and uses https://semver.org/spec/v2.0.0.html for release identifiers.

## [Unreleased]

### Planned
- Verify ASIC device connectivity and mining endpoint configuration.
- Document Bitcoin Mainnet connectivity and operational test results.
- Add reproducible tests, security checks, and monitoring validation.

## [1.0.0] - Release candidate (date pending)

### Added
- Initial project documentation structure for ETPC Bitcoin Mining Platform.
- Documentation outline for ASIC setup, Bitcoin Mainnet, architecture, and security.
- Initial release naming convention: `ETPC Mainnet ASIC Release`.

### Security
- Repository ignore rules for local secrets, wallet files, credentials, logs, and build artifacts.

### Verification status
- **Not yet verified:** ASIC mining functionality, Bitcoin Mainnet connectivity, hashrate, payouts, and production readiness.
- This changelog describes proposed repository contents; it does not certify deployment or mining activity.

> **Release note:** Tag `v1.0.0` should be created only after confirming the files and release scope in the repository. A Git tag is not proof of mining operation.

gitignore
This file is used to define files and folders that Git should overlook, especially important information of the mining system.
# ETPC Bitcoin Mining Platform - .gitignore
# Keep examples and templates versioned; never commit live secrets.

# Environment variables and local secrets
.env
.env.*
!.env.example
!.env.*.example
*.secret
*.secrets
secrets/
credentials/

# Private keys, certificates, and wallet credentials
*.key
*.pem
*.p12
*.pfx
*.keystore
*.wallet
wallet.dat
wallets/
*.seed
*.mnemonic

# Bitcoin node / mining runtime data
.bitcoin/
bitcoin-data/
blocks/
chainstate/
indexes/
peers.dat
mempool.dat
fee_estimates.dat
*.cookie
*.pid

# Logs, runtime files and local data
*.log
logs/
*.tmp
*.temp
*.cache
cache/
tmp/
*.sqlite
*.sqlite3
*.db

# Build output and dependencies
dist/
build/
coverage/
node_modules/
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/

# Editor / OS files
.DS_Store
Thumbs.db
.idea/
.vscode/*
!.vscode/extensions.json

# Local overrides
config/*.local.json
config/*.private.json

# Note: tracked files are not removed by .gitignore.
# Review `git status` and `git diff --cached` before committing.

Git Commands for Release v1.0.0
# ตรวจสอบสถานะ Repository
git status

# เพิ่มไฟล์
git add CHANGELOG.md .gitignore

# ตรวจสอบก่อน Commit
git diff --cached

# สร้าง Commit
git commit -m "feat(mining): release ETPC Bitcoin Mining Platform Mainnet ASIC"

# สร้าง Release Tag
git tag -a v1.0.0 -m "ETPC Mainnet ASIC Release"

# Push ขึ้น GitHub
git push origin main --tags
