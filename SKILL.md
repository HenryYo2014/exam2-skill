---
name: exam2-skill
description: Use when the user wants to turn exam review notes, concepts, or a chapter topic into compact last-minute study cards.
---

# Exam2 Skill

Use this skill to convert exam review material into concise study cards for quick revision.

## Workflow

1. Identify the exam topic and the key concepts from the user's input.
2. Create 3-5 compact study cards.
3. Each card should include a title, a short explanation, and one memory cue.
4. Keep the cards focused on the user's supplied material and avoid unrelated knowledge.

## Output Format

Return:

- A one-sentence review focus.
- 3-5 study cards.
- Each card uses this format: `Card title`, `Key idea`, `Memory cue`.

If the topic is too broad, ask the user to provide a chapter, lecture, or concept boundary.
