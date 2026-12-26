# Coach rules and state

Every jp-* skill reads this first.

## Paths
- `content/` ships with the coach: it sits two levels above each `SKILL.md`.
- `study-data/` belongs to the learner: it sits in the folder the learner has open. All writing goes there.

## Rules
- Reply in the profile's language (pt-BR or en); with no profile, in the learner's language.
- Every link comes from `content/missions.md` or `content/resources.md`. When none fits or one fails, give search terms.
- Study time is at most 60 minutes per date.
- Today's date comes from the environment; if unknown, ask.

## State files

| File | Format | Written by |
|---|---|---|
| `profile.md` | language, skills, session_minutes, days_per_week, track, level, start_date, romaji (on/off) | setup; session turns romaji off |
| `plan.md` | mission order; table of session number, mission, focus; next_session; new_cards_per_session | plan; session advances next_session |
| `log.md` | table: date, session, minutes, focus, correct/total, hiragana score, katakana score | session |
| `cards.md` | table: front, reading, meaning, box (1-5), due (YYYY-MM-DD) | session, cards |
| `reviews.md` | table: date, correct, total (one row per card review) | cards, session |
| `missions.md` | table: mission, date, skills assessed, score per skill, result (passed/not yet) | session |
| `report.md` | latest report | report |

A new or missed card enters box 1, due the next day.
