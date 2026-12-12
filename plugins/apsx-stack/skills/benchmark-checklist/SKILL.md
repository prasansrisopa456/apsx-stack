---
name: benchmark-checklist
description: "ตรวจตัวเลขความเร็วที่วัดได้ก่อนรายงานหรือนำไปตัดสินใจ — ตัวจำกัด การตั้งค่า error การวัดซ้ำ และงานนั้นรันจริงไหม. Use when you run a benchmark or report a speedup or regression you measured."
disable-model-invocation: true
---

# Benchmark checklist

> **ไทย:** ใช้ทุกครั้งที่มี "ตัวเลขความเร็ว" — ก่อน/หลังแก้ query, endpoint ช้าลง, เลือกวิธีทำ · ตอบแต่ละคำถามด้วยหลักฐานจากการรัน ไม่ใช่เดาจากโค้ด

Answer each question with evidence from a run. For a quick ballpark the user asked for, one run is enough. Still check questions 4 and 7, and say that it is one run. A choice between options is never a ballpark.

## Before you run anything

> **ไทย:** ก่อนวัด — เขียนประโยคที่คาดว่าจะรายงานไว้ก่อน และอ่านสคริปต์วัดว่ามันจับเวลาอะไร

- Write down the claim you expect to make, in the words you would report ("รายงานยอดขายรายเดือนเร็วขึ้น 30% ที่ร้านขนาด 60k บิล"). The questions test that sentence.
- Read the measurement script. Note what it times, counts, and ignores.
- Know which database you measure against. A dev database with few rows picks different query plans than production. Say which one you used.

## The questions

1. **Why not double?** Name the limiter. For a query: the `EXPLAIN` plan, rows examined, the index used. For an endpoint: how much of the time is the database and how much is Go code.
   > ไทย: อะไรเป็นตัวจำกัด — ดูจาก EXPLAIN หรือเวลาที่แบ่งระหว่าง DB กับโค้ด Go
2. **Was it tuned?** Run both sides the way production runs them: same data size, same indexes, caches as warm as production sees them. A limiter that is a setting (a missing index, a cold cache) means that side is untuned.
   > ไทย: สองฝั่งรันในสภาพเดียวกับ production ไหม — ขนาดข้อมูล index cache
3. **Did it break limits?** Do the arithmetic. Removing a piece that takes 10% of the request makes the request at most about 11% faster. A result past a limit measured something else: a cache, a no-op, or a bug.
   > ไทย: คิดเลขดู — ผลที่ดีเกินขีดจำกัดแปลว่าวัดอย่างอื่นอยู่
4. **Did it error?** Count failures and check that outputs are correct, not just present. In this codebase a failed request is often HTTP 200 with `status:false`, and it is fast. Check `status` and the row count.
   > ไทย: มี error ไหม — ที่นี่ error มักเป็น HTTP 200 + `status:false` ซึ่งตอบเร็ว ต้องเช็ค `status` กับจำนวนแถว
5. **Does it reproduce?** Run each side at least 5 times, alternating (A, B, A, B). Report the median and the range. A gap smaller than the run-to-run variation is no measurable difference.
   > ไทย: วัดซ้ำฝั่งละอย่างน้อย 5 รอบสลับกัน รายงานค่ากลางและช่วง
6. **Does it matter?** Next to a query result, measure the whole request a user waits on, and report the query as a share of it.
   > ไทย: มีผลกับผู้ใช้จริงไหม — วัดทั้ง request ที่ผู้ใช้รอ
7. **Did it even happen?** Confirm the work ran inside the timed region: the query executed, rows came back, the result was used. Redis-cached responses give numbers for work that never happened.
   > ไทย: งานนั้นรันจริงในช่วงที่จับเวลาไหม — ระวังผลจาก cache ใน Redis

## Report

> **ไทย:** วิธีรายงาน — ขึ้นต้นด้วยข้อสรุป แล้วตัวเลขพร้อมหน่วย จำนวนรอบ ช่วง และตัวจำกัด

- Lead with the verdict: faster, slower, no measurable difference, or inconclusive.
- Give the number with its unit, the run count, the range, and the limiter. For example: "ค่ากลาง 410 ms → 33 ms จาก 7 รอบต่อฝั่ง ช่วงหลังแก้ 32–35 ms ตัวจำกัดคือการสแกนทั้งตารางที่หายไปเมื่อใช้ index".
- Call it inconclusive when you cannot name the limiter, when a side ran untuned, or when you could not check questions 4 and 7. Name the gap.
- Put the runs and the limiter evidence in the wiki work note.
