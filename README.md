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

Docker Compose
The Compose stack runs ETPC Explorer only. Bitcoin Core must already be running and reachable via RPC.
cp .env.docker.example .env
# Edit .env with your local Bitcoin Core RPC credentials
# Ensure Bitcoin Core RPC listens on an interface reachable from Docker,
# with firewall rules restricting access to the Docker host/container only.
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs -f explorer
Open ETPC Explorer and check RPC health.
docker compose down
Important: host.docker.internal is mapped to the Docker host gateway. On Linux, Bitcoin Core listening only on 127.0.0.1 of the host is not reachable through that gateway. Configure a secure host interface and strict rpcallowip/firewall restrictions for the Docker network, or use a dedicated private network. Never expose RPC port 8332 publicly. Docker healthcheck tests the HTTP app only; /api/health tests the Bitcoin RPC connection. Do not commit .env.

ETPC Bitcoin Explorer
Full-stack local Bitcoin Core explorer (Node.js 20+, no external npm dependencies). Not affiliated with Bitcoin Core.
Setup
Configure Bitcoin Core RPC on localhost. Use a dedicated RPC credential; never expose port 8332 publicly.
Copy .env.example to .env and set RPC_URL, RPC_USER, RPC_PASSWORD.
Run npm test then npm start.
Open http://127.0.0.1:3000.
Example bitcoin.conf (local only):
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
# Prefer rpcauth credentials for production deployments.
Endpoints
GET /api/health (503 if node unavailable)
GET /api/dashboard
GET /api/blocks/:heightOrHash
GET /api/tx/:txid
GET /api/mempool
GET /api/mining
GET /api/network
GET /api/compare (local data only; external comparison not configured)
GET /api/address/:address (501: requires separate address indexer)
Important limitations
No fake live data. An actual Bitcoin Core node is required for live responses.
getrawtransaction may require txindex=1 to query arbitrary historical transactions, or a suitable wallet/mempool context.
Address balance/history is not supported by Bitcoin Core's generic RPC alone; use an indexer.
Compare reports only local node state until an external trusted source is integrated.
Bind server to loopback by default; add authentication, rate limiting, TLS and access controls before exposing a public API.
RPC reference: https://bitcoincore.org/en/doc/29.0.0/rpc/
