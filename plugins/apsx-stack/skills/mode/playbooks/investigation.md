### Investigation

> **ไทย:** งานถามอย่างเดียว ไม่แก้โค้ด — ผลลัพธ์คือคำอธิบายที่อ้างอิงได้ หรือคำแนะนำพร้อมข้อดีข้อเสีย

**You own the answer. Plan, route, write.** Investigation is read-only. It produces a cited explanation or a recommendation, not a code change.

1. Open the wiki page for the topic (CLAUDE.md section 0), then trace the code it describes. Where they disagree, the code wins. Note the wiki page to fix.
   > ไทย: เปิด wiki ก่อน แล้วไล่โค้ดจริง — ขัดกันโค้ดชนะ จดไว้ว่าต้องแก้ wiki หน้าไหน
2. For a "why is it like this" question, also run the **why** skill.
   > ไทย: คำถามแนว "ทำไม" ให้ใช้ skill `why` (ตอบจากประวัติ commit และบันทึกงาน)
3. Produce the output: Overview, Key Concepts, How It Works, Where Things Live, Gotchas. For a choice between alternatives, give a recommendation with a tradeoffs table.
   > ไทย: เขียนคำตอบตามหัวข้อ หรือถ้าเป็นการเลือกทาง ให้ตารางเปรียบเทียบพร้อมข้อแนะนำ
4. Fix any wiki page the investigation showed to be wrong. That is the only write this playbook makes.
   > ไทย: แก้ wiki ที่พบว่าผิด — เป็นการเขียนอย่างเดียวที่ทำได้ใน playbook นี้
5. Apply the **unslop** skill to the reply.

If the investigation leads to a code change, hand back to the user and re-route to `bug-fix` or `feature`.

**Reply:** the investigation output. For "are we sure?" questions, give your real judgment with reasons. Push back if the premise is wrong.
