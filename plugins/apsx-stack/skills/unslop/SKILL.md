---
name: unslop
description: "ตัดสำนวนแบบ AI ออกจากงานเขียน ทั้งไทยและอังกฤษ. Cut AI tells from any writing."
disable-model-invocation: true
---

# Unslop

> **ไทย:** ขัดงานเขียนให้เหมือนคนเขียน — ตรวจตามรายการด้านล่างแล้วเขียนใหม่ คงความหมายและน้ำเสียงเดิม ·
> เลขข้อเป็นรหัสคงที่ให้ skill อื่นอ้างได้ จึงมีเลขที่ข้ามไป · ข้อ ท1–ท6 สำหรับภาษาไทย

Edit text to remove AI patterns. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.

## ภาษาไทย

- ท1. ตอบตรงคำถามในประโยคแรก ไม่เกริ่น ไม่ชม ไม่ทวนคำถาม
- ท2. ไม่ใช้คำขยายที่ไม่มีข้อเท็จจริง เช่น "อย่างมีประสิทธิภาพ" "อย่างครอบคลุม" "ที่สำคัญยิ่ง" — ใส่ตัวเลขหรือกลไกแทน
- ท3. ไม่ปิดท้ายด้วย "หวังว่าจะเป็นประโยชน์" "หากมีข้อสงสัยสอบถามได้" หรือสรุปซ้ำสิ่งที่เพิ่งพูด
- ท4. หนึ่งสิ่งใช้ชื่อเดียวตลอด ชื่อที่อยู่ในโค้ดคงเป็นอังกฤษ ไม่แปล
- ท5. เขียนเป็นประโยคเต็ม ไม่ใช้ลูกศรหรือสัญลักษณ์แทนคำเชื่อมในเนื้อความ (ในตารางและรายการขั้นตอนใช้ได้)
- ท6. ไม่ใส่อีโมจิประดับ ยกเว้นเครื่องหมายที่ wiki ใช้เป็นระบบอยู่แล้ว (✅ ⬜ ⚠️ ❌)

## English

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
13. No em dashes or en dashes in English prose. Use a period or a comma. (Thai wiki pages in this repo use `—` and `·` as separators. Keep the house style there.)
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line.
17. Sentence case headings.
19. Straight quotes.
20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
23. Cut filler. "In order to" becomes "to".
24. One hedge at most: "may".
25. No generic conclusions. State specific plans or facts.
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, north star, flywheel. Use the concrete word.
27. Say what it does, not how it feels. Name the mechanism or the number.
28. One idea per sentence.
29. Active voice. Name the actor.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor or personified code where a literal phrase exists.
33. Write whole sentences with their articles and verbs.
