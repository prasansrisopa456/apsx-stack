---
name: how
description: "อธิบายว่าระบบส่วนหนึ่งทำงานยังไง — ไล่จาก wiki และโค้ดจริง. Use for 'how does X work', code walkthroughs before changing something, and 'where should this live' questions. Use why for motivation."
disable-model-invocation: true
---

# How

> **ไทย:** ตอบคำถาม "X ทำงานยังไง" — อ่าน wiki ก่อน แล้วไล่โค้ดจริง ให้คนที่ไม่เคยแตะส่วนนี้เข้าใจพอจะเริ่มทำงานได้ · อ่านอย่างเดียว ไม่แก้โค้ด

Explore the codebase to answer "how does X work?" questions. If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

> **ไทย:** ส่ง subagent อ่านอย่างเดียวหนึ่งตัวไปสำรวจและเขียนคำอธิบายในรอบเดียว (คำถามเล็กตอบเองได้ไม่ต้องส่ง)

For a small question, trace it yourself. Otherwise spawn one subagent with `subagent_type: "Explore"`. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Do not edit files. Start from the wiki: `Clinic-APP/api/endpoints/_index.md` for endpoints, `Clinic-APP/databases/tables/_index.md` for tables, `Clinic-APP/api/overview.md` for flow. Then verify against the source: `<service>/routes/*.go`, `controllers/*.go`, `models/*.go`, and the web UI that calls it. Where the wiki and the code disagree, the code wins. List each disagreement. Write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. Cite `file:line` for each claim.

## 2. Present

> **ไทย:** นำเสนอผล แก้ถ้อยคำเล็กน้อยได้ ไม่เขียนใหม่ทั้งหมด · ถ้าพบ wiki ไม่ตรงโค้ด ให้แก้ wiki

Present the output in Thai. Light edits for clarity are fine. Do not substantially rewrite it. Fix each wiki page that disagreed with the code, and say which.
