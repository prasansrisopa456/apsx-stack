### Session pickup

> **ไทย:** รับงานต่อจาก session ก่อน — อ่านร่องรอยที่มีอยู่ อย่าทำซ้ำสิ่งที่เสร็จแล้ว

**You own the resume point. Read the prior trail, don't redo it.**

1. Locate the prior trail, in this order:
   - The work note in `Clinic-APP/_meta/` for the topic. This repo records cause, change, and status there.
   - `git log` and `git status` for what landed and what is uncommitted.
   - The earlier transcript, only if the notes are not enough: `~/.claude/projects/<slug>/*.jsonl`, where the slug is this workspace path with each `/`, `.`, and space changed to `-`. Read only this workspace's folder. Parse a long transcript in a subagent and keep the short timeline here.
   > ไทย: หาร่องรอยเดิม — บันทึกงานใน wiki ก่อน แล้ว git แล้วค่อยดูบทสนทนาเก่าถ้ายังไม่พอ
2. Reconstruct the state: what landed, what is uncommitted, the open items, the decisions made. A deploy status written in a note was true on the day it was written. Ask the machine: `./scripts/deployed.sh <commit>`.
   > ไทย: สถานะ deploy ในบันทึกเป็นของวันที่เขียน — ถามเครื่องจริงด้วย `./scripts/deployed.sh`
3. Diff done against pending. Name the resume point. Do not rerun finished work.
   > ไทย: เทียบสิ่งที่ทำแล้วกับที่ค้าง บอกจุดที่จะทำต่อ
4. Route the remaining work to the matching playbook. That playbook owns the rest.
5. Verify the inherited claims against the original goal on the real thing (**Prove It Works**). An earlier "it passed" is not the proof.
   > ไทย: ตรวจข้ออ้างที่รับช่วงมากับของจริง — คำว่า "ผ่านแล้ว" จากรอบก่อนยังไม่ใช่หลักฐาน

**Reply:** where the earlier work stopped, what you inherited and what you redid (ideally nothing), the resume point, and the outcome.
