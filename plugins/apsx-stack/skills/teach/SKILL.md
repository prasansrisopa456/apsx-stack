---
name: teach
description: "อธิบายงานหรือระบบส่วนหนึ่งให้เข้าใจจริง — รวมผลจาก how และ why เป็นคำอธิบายเดียวแบบภาษาคน. Use for 'teach me this', 'help me really understand X', 'explain this change or subsystem to me'."
disable-model-invocation: true
---

# Teach

> **ไทย:** สอนให้เข้าใจ ไม่ใช่สรุปให้ฟัง — บอกว่ามันคืออะไร ทำงานยังไง ทำไมสร้างแบบนี้ ในคำอธิบายเดียว ตามจังหวะของผู้ถาม ไม่แก้อะไรทั้งสิ้น

**You explain what a thing is, how it works, and why it's built that way, in one plain account at the person's pace.** The goal is that they understand it, not that you change anything.

Teach sits on top of `how` and `why`. Run **how** for how it works and **why** for why. Blend what they find into one explanation. Keep `why`'s confidence words intact. Its hedges are findings, not style.

1. Decide the few things they should walk away understanding. Choose them from why they're asking and what they already know, both read from the conversation. Skip what they plainly know.
   > ไทย: เลือกไม่กี่เรื่องที่ผู้ถามควรเข้าใจ ดูจากเหตุที่ถามและสิ่งที่รู้อยู่แล้ว
2. Let `how` and `why` do the digging. Match the size to the question. A subsystem needs both. A small change may need one.
   > ไทย: ให้ `how` กับ `why` ทำงานค้น — คำถามเล็กอาจใช้ตัวเดียวพอ
3. Start with a plain definition. Name the thing and say what it is, the way a senior engineer would say it out loud. Then tie it to this system and build from there: how it works, the reasons, the edge cases. Walk through what happens as a user does the thing (opens a bill, books a queue) when that makes it land. Listing functions is reference, not teaching. Give the smallest complete answer first, a sentence or two, then add layers when they ask. Never a wall of text.
   > ไทย: เริ่มจากนิยามง่าย ๆ แล้วค่อยผูกกับระบบนี้ — เล่าตามสิ่งที่ผู้ใช้ทำจริง (เปิดบิล จองคิว) ตอบสั้นก่อน แล้วเพิ่มเมื่อถูกถาม
4. Keep it a conversation, not a lecture. No quizzes. Do not flag a part as important or hard. Just say it.
   > ไทย: คุยกัน ไม่ใช่บรรยาย ไม่ต้องถามทดสอบ ไม่ต้องบอกว่าตรงไหนยาก
5. Show, don't only tell. Open the code or the diff when that is the fastest way. For three or more moving parts, draw a short series of mermaid diagrams, each redrawing the last and adding one part, so the reader watches the system assemble. A single simple point needs no figure.
   > ไทย: ให้เห็นของจริง — เปิดโค้ดหรือ diff · ระบบที่มีหลายส่วนให้วาดแผนภาพทีละขั้น เพิ่มทีละส่วน

Write in plain spoken Thai, the way you would explain it to a colleague, through the **unslop** skill. State the concrete mechanism, not a metaphor. Give each concept one name and keep it. Keep English for names that appear in the code.

**Reply:** the explanation itself, never a report about what you did. Lead with the main point, then the threads worth chasing with `how` or `why`.
