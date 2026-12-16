# AI Use-Case Memo: Work-and-Study Deadline Planner

## 1. Situation & Problem
- Who runs this task: a student who balances work, online lessons, and homework.
- What happens today: the student checks work shifts, lesson times, and due dates every day, then decides what to do next. Homework deadlines come up about three times a week. When a shift or lesson changes, the plan must be reconsidered, which can lead to missed deadlines or an unrealistic workload. Planning time has not been measured yet; it varies from day to day.
- What we want to improve: show a realistic draft schedule, highlight deadline conflicts early, and reduce repeated manual replanning. The student can track planning time for a week to measure whether the tool helps.

## 2. Task Split (Code / ML / LLM)
- Code / SQL (Software 1.0): store task records, validate dates and durations, list fixed work shifts and lesson times, calculate free time blocks, sort tasks by due date and chosen priority, and reject overlapping or out-of-hours schedule suggestions. These rules are deterministic.
- Classical ML (Software 2.0): not needed. There is no historical dataset that justifies predicting study performance or task duration; the student can enter estimates directly.
- Generative AI / LLM (Software 3.0): turn the student's task list into a short, readable daily plan and explain which deadlines conflict when there is not enough free time. It may suggest which flexible task to move, but it must not invent free time or change a deadline. Deterministic code checks every suggestion against the supplied availability.

## 3. Inputs & Output
- Inputs (exact fields): `task_id`, `title`, `category` (`WORK`, `LESSON`, `HOMEWORK`), `due_at` (ISO datetime with timezone), `estimated_minutes`, `priority` (`HIGH`, `MEDIUM`, `LOW`), `fixed_events` (start and end datetimes), and `available_blocks` (start and end datetimes). Task notes are optional and should not contain confidential work information.
- Output: strict JSON: `{"schedule":[{"task_id":"HW-01","suggested_start":"2026-12-17T18:00+05:00","suggested_end":"2026-12-17T19:00+05:00","reason":"Due soon"}],"conflicts":[{"task_id":"HW-02","issue":"Not enough available time before deadline"}]}`. The application rejects invalid times, overlaps, or suggestions after a deadline.

## 4. Control & Taboo
- Blast Radius Zone: Yellow (human-reviewed co-pilot). A poor plan can cause stress or a late assignment, but the system does not submit work or make decisions for an employer or school.
- Human-in-the-Loop (HITL): the student checks the proposed times, workload, and conflicts, then presses “Apply selected changes” to update the personal planner. They can edit or discard the draft. No calendar changes happen before confirmation.
- Strictly forbidden for the model (enforced in code and permissions): it cannot submit homework, mark tasks complete, change deadlines, reschedule work shifts or lessons, message a manager or teacher, or access unrelated files and private work systems. The LLM has no tools to modify calendars; only the planner can apply entries selected and confirmed by the student.
