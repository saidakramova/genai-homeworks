# AI Use-Case Memo: Study Notes Organizer

## 1. Situation & Problem
- Who runs this task: a student reviewing lecture notes and course materials.
- What happens today and how much time it takes: after each lesson, the student rereads long notes, picks out key ideas, and writes practice questions by hand. This can take 30–45 minutes per lesson, and important points may be missed or repeated.
- What we want to improve: create a first-draft summary and review questions in a few minutes, while keeping the student responsible for checking accuracy and learning the material.

## 2. Task Split (Code / ML / LLM)
- Code / SQL (Software 1.0): validate file types and size, organize notes by lesson and date, remove exact duplicate text, and store approved study cards. These steps follow explicit rules and do not need an LLM.
- Classical ML (Software 2.0): not needed for this workflow. There is no tabular forecast or classification problem that justifies a trained predictive model.
- Generative AI / LLM (Software 3.0): summarize the supplied notes in plain language and draft a small set of question-and-answer cards. This is the part that benefits from interpreting varied natural-language explanations. The model must use only the supplied material and mark a question as unresolved when the notes do not contain its answer.

## 3. Inputs & Output
- Inputs (exact fields): `lesson_id` (text), `lesson_date` (ISO date), `language` (language code), and `notes` (plain text copied from the student's own course materials). No account credentials, grades, or private messages are included.
- Output: strict JSON with this shape: `{"lesson_id":"L01","summary":["..."],"cards":[{"question":"...","answer":"...","source_quote":"..."}],"unresolved_questions":["..."]}`. The summary contains at most five points; the model drafts no more than five cards. Each card includes a short quote from the input so the student can verify its source.

## 4. Control & Taboo
- Blast Radius Zone: Yellow (human-reviewed co-pilot). Incorrect notes could teach the student the wrong idea, but the system does not directly affect money, safety, or official grades.
- Human-in-the-Loop (HITL): the student reviews each summary point and checks every card against its source quote. They press “Save approved cards” only after correcting or deleting mistakes; otherwise they can discard the draft. Nothing is submitted to a teacher automatically.
- Strictly forbidden for the model (enforced in code and permissions): it cannot access or change grades, submit coursework, send messages, browse unrelated files, or change the original notes. The application gives the model only the text provided for this lesson and exposes no submission, messaging, or account-management tools.
