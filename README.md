# apsx-stack — โหมดทำงานของผู้ช่วย AI สำหรับ repo aws-server

ชุด skill ที่ทำให้ Claude Code ทำงานแบบวิศวกร: หาต้นเหตุก่อนแก้ พิสูจน์กับของจริงก่อนบอกว่าเสร็จ แก้ให้น้อยที่สุดที่แก้ปัญหาได้

จุดเด่น:

- **ทำตามกฎใน `CLAUDE.md`** — wiki ก่อนเสมอ · sync `shopapiv2` · ผลลัพธ์ API ต้องเท่าเดิม · ไม่ commit/deploy เอง · ไม่เก็บ `_test.go`
- **มีคำอธิบายภาษาไทยกำกับทุกไฟล์** ในบรรทัดที่ขึ้นต้นด้วย `> **ไทย:**` — คำสั่งถึงผู้ช่วยเป็นภาษาอังกฤษ
- **มี playbook `db-migration`** สำหรับเขียนไฟล์ migration ตามกฎของ repo

`CLAUDE.md` ชนะทุกอย่างในชุดนี้ ถ้าขัดกันให้ทำตาม `CLAUDE.md`

## โครงสร้าง

```
apsx-stack/
├── .claude-plugin/marketplace.json        ← รายการ plugin (ชื่อ marketplace: apsx-dev)
├── plugins/apsx-stack/
│   ├── .claude-plugin/plugin.json         ← manifest
│   ├── THIRD-PARTY-LICENSE                ← สัญญาอนุญาต MIT ของโค้ดต้นทาง (ต้องเก็บไว้)
│   ├── agents/worker.md                   ← subagent ผู้รับงานย่อย (มีแค่ Bash + Edit + Read)
│   └── skills/
│       ├── mode/                          ← ตัวหลัก
│       │   ├── SKILL.md                   ← กฎ · ดัชนีหลักการ · ขั้นปิดงาน · รายการ playbook
│       │   ├── principles.md              ← หลักการ 16 ข้อ (ฉบับเต็ม)
│       │   ├── worker.md                  ← กฎที่ส่งให้ subagent ทุกตัว
│       │   └── playbooks/*.md             ← ขั้นตอนตามชนิดงาน 9 แบบ
│       └── <skill>/SKILL.md               ← skill ย่อย 12 ตัว
└── README.md
```

## ติดตั้ง

พิมพ์ใน Claude Code ที่เปิดจากราก repo:

```
/plugin marketplace add ./apsx-stack
/plugin install apsx-stack@apsx-dev
```

แก้ไฟล์ในโฟลเดอร์นี้แล้ว ให้อัปเดต plugin ที่ติดตั้งไว้: เปิด `/plugin` → แท็บ marketplaces → `apsx-dev` → update (หรือถอนแล้วติดตั้งใหม่)

## วิธีใช้

พิมพ์ `/apsx-stack:mode` นำหน้างาน ผู้ช่วยจะเลือก playbook ให้เอง:

```
/apsx-stack:mode รายงานยอดขายรายวันของร้านที่มีหลายสาขายอดไม่ตรงกับหน้าบิล หาสาเหตุแล้วแก้
/apsx-stack:mode หน้ารายการนัดหมายโหลดช้า 3-4 วินาที วัดก่อนว่าช้าที่ไหน
/apsx-stack:mode เพิ่มคอลัมน์หมายเหตุภายในให้ตารางนัดหมาย พร้อมไฟล์ migration
```

skill ย่อยเรียกตรง ๆ ได้:

```
/apsx-stack:how ระบบตัดสต๊อกตอนปิดบิลทำงานยังไง
/apsx-stack:why ทำไม shopapiv2 ถึงใช้ DBR_USER ตัวเดียวกับ DB_USER
/apsx-stack:blast-radius ถ้าเปลี่ยนชนิดคอลัมน์ rec_date เป็น DATETIME จะกระทบอะไร
```

### Playbook (ขั้นตอนตามชนิดงาน)

| playbook | ใช้เมื่อ |
|---|---|
| `investigation` | ถามอย่างเดียว ไม่แก้โค้ด |
| `bug-fix` | ทำให้บั๊กเกิดซ้ำ → หาต้นเหตุ → แก้ → ยืนยัน |
| `feature` | เพิ่มหรือเปลี่ยนพฤติกรรม: schema → backend → shopapiv2 → หน้าเว็บ |
| `refactoring` | จัดโครงสร้างใหม่ ผลลัพธ์ต้องเท่าเดิม |
| `perf-issue` | วัดก่อน แก้ วัดซ้ำ |
| `db-migration` | เขียนไฟล์ migration ตามกฎข้อ 2 ของ `CLAUDE.md` (ไม่รันบน production) |
| `prototype` | ทำของทิ้งเพื่อเลือกแนวทาง |
| `multi-phase-plan` | งานใหญ่ — เขียนแผนเป็นเฟสลง wiki ก่อน |
| `session-pickup` | รับงานต่อจาก session ก่อน |

### Skill

| skill | ทำอะไร | แก้ไฟล์ไหม |
|---|---|---|
| `mode` | ตัวหลัก เลือก playbook และเรียก skill อื่น | แก้ |
| `how` | อธิบายว่าระบบส่วนหนึ่งทำงานยังไง | แก้เฉพาะ wiki ที่ผิด |
| `why` | ทำไมถึงเป็นแบบนี้ — ตอบจากประวัติ commit และบันทึกงาน | ไม่ |
| `teach` | สอนให้เข้าใจทีละชั้น (รวม `how` + `why`) | ไม่ |
| `blast-radius` | แก้แล้วอะไรจะพังที่อื่น | ไม่ |
| `architect` | ร่างรูปข้อมูลและ signature สองแบบก่อนเขียนโค้ด | ไม่ |
| `interrogate` | ผู้ตรวจ 3 ตัวหาจุดพัง เก็บเฉพาะข้อที่รันพิสูจน์ได้ (ใช้ token มาก) | ไม่ |
| `tdd` | เทสต์ที่พังก่อน แล้วค่อยแก้ — เทสต์เป็นไฟล์ชั่วคราว | แก้ |
| `benchmark-checklist` | ตรวจตัวเลขความเร็วก่อนเชื่อ | ไม่ |
| `unslop` | ตัดสำนวนแบบ AI ออกจากงานเขียน (มีกฎภาษาไทย) | แก้ข้อความ |
| `bro` | เล่าคำตอบล่าสุดใหม่เป็นภาษาคน | ไม่ |
| `in-your-own-words` | ให้ผู้ช่วยทวนเป้าหมายก่อนเริ่ม | ไม่ |
| `reflect` | ขุดบทเรียนจากบทสนทนา เสนอแก้ skill/กฎ (รออนุมัติก่อน) | หลังอนุมัติ |

## แก้ไขชุดนี้

- เพิ่ม playbook: สร้างไฟล์ใน `skills/mode/playbooks/` แล้วเพิ่มแถวในตาราง Playbooks ของ `skills/mode/SKILL.md`
- เพิ่ม skill: สร้าง `skills/<ชื่อ>/SKILL.md` มี frontmatter `name` · `description` · `disable-model-invocation: true`
- ทุกไฟล์ใส่คำอธิบายไทยในบรรทัด `> **ไทย:**`
- แก้แล้วเพิ่มเลข `version` ทั้งใน `plugin.json` และ `marketplace.json`

_สร้าง: 2026-12-12_
