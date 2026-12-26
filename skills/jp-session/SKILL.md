---
name: jp-session
description: Japanese study session. Use to study (estudar, sessão) or be assessed on a mission.
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` and `plan.md` (missing: run jp-setup or jp-plan) and the current mission in `content/missions.md`. If this session would pass the daily limit, say so and stop. If `next_session` is past the plan, continue the rotation and add it to the plan.
2. Run the blocks in order (minutes):

| Block | 30 | 60 |
|---|---|---|
| Due cards, as in jp-cards | 8 | 10 |
| New content | 12 | 25 |
| Focus practice | 7 | 20 |
| Recap and record | 3 | 5 |

You have no clock: at each block change, ask how many minutes have passed. When the session time is used up, go to step 5 even with content left.

3. New content: one point at a time, tied to the mission, up to 3 examples in kana (kanji with reading). Show romaji only while `romaji: on`, and while it is on include kana reading practice. Every question waits for the learner's answer; then correct it.
4. Focus practice:
   - reading: short text and comprehension questions.
   - writing: the learner types sentences; correct and explain. Handwriting is on paper, self-checked.
   - listening: the mission's video, then ask what they understood.
   - speaking: shadowing the video's audio, then a text role-play; the learner rates themselves 1 to 5.
5. Record. Done when all of these are saved:
   - `log.md`: a new row, with minutes as the learner reports them.
   - `cards.md`: up to `new_cards_per_session` new items, and every missed one.
   - `plan.md`: `next_session` advanced.
   - `profile.md`: `romaji: off` once hiragana and katakana both reached 90% on two different dates.

## Mission check
Run it when the mission's content has been covered or the learner asks. Test every item of the chosen skills with no hints; speaking is self-reported. Apply the pass rule at the top of `content/missions.md` and record it in `study-data/missions.md`. On a pass, the next mission in the plan becomes current. A passed mission stays passed: for a skill added later, offer reinforcement. With all missions passed, offer reinforcement or the other track.
