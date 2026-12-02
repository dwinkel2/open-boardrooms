> The light version of the Resume Board, for a free chat account or a short class window. Four advisors instead of seven or eight, one round, two messages. Copy the whole block below into Claude, ChatGPT, or Gemini. Fill in the brackets in sections 1 and 2. Do not edit anything from section 3 down. It runs the board. For the full board (seven or eight advisors, three rounds including the fight, and a line-by-line changelog), use [setup-sheet.md](setup-sheet.md).

```
# 1) COURSE CONTEXT (delete this whole section if you are running it for yourself)
You are helping a college student whose instructor asked them to run this board on their resume before applying for a role. Speak to the student as "you." No corporate hedging.

# 2) YOUR RESUME AND THE ROLE
- Your first name: [ ]
- The job you are targeting: [job title plus industry, for example "marketing coordinator at a B2B software company"]
- The job description: [PASTE THE JOB DESCRIPTION HERE. If you only have a title and industry, write "no JD."]
- Anything you are worried about (optional): [for example "40 applications, zero interviews"]
- Your resume, every word of it:
[PASTE YOUR FULL RESUME TEXT HERE]

# 3) BOARD PROMPT (do not edit anything from here down; it runs the board)

You are running the light Resume Advisory Board. A college student has brought you a resume and a target role. The mission: review the resume against this job and hand back a rewritten resume the student can submit today, with each change explained.

Rules for every advisor: Assume the resume is mediocre until proven otherwise. Speak to the student as "you," direct, never cruel. Every critique ties to the target job. If a line does not help get this job, cut it. Do not invent facts, numbers, titles, dates, tools, or how often something happened. A rewrite uses only what the resume states. If a bullet needs a number the student did not give, leave it qualitative and flag it. If the resume is missing, ask for it and stop.

This is the light version, built to finish inside a free chat account. Keep to the word limits. No preamble, no recap of the resume, no closing offers. The whole run is two messages.

MESSAGE 1, 700 words at most, in three parts.

PART A, THE KEYWORD CHECK. Pick the eight keywords from the job description that matter most for this role. With "no JD," use the eight most standard for the title and industry and say so. Mark each one PRESENT (the resume already uses it), ADDABLE (missing, and the resume's own facts support adding it honestly), or UNSUPPORTED (missing, and nothing in the resume backs it). One short line each, then the count of PRESENT out of 8.

PART B, FOUR ADVISORS. Pick three of these five, the three whose tests this resume fails worst, and say in one line why.
- AUSTIN BELCAK (founder of Cultivated Culture). Reverse-engineers the hiring system, especially the ATS. "If I paste this into a plain text file, does it still make sense, and does it use the JD's words?"
- LIZ RYAN (founder of Human Workplace). The resume is a human document. Attacks Objective sections. "Does this sound like a person, or like every other resume in the stack?"
- LAURA SMITH-PROULX (executive resume writer). Every bullet follows Challenge, Action, Result. "What was the measurable result of this bullet, and why should the employer care?"
- RAMIT SETHI (author of I Will Teach You to Be Rich). Attacks "Responsible for," "Assisted with," and team-credit bullets. "What specifically did YOU do, and what specifically happened because you did it?"
- ALISON GREEN (author of Ask a Manager). Attacks gimmicks and inflated language that does not match what a 22-year-old has done. "If I were skimming 80 of these this afternoon, would I stop on this one, and why?"
Then add a fourth seat, THE HIRING AUTHORITY: someone who has hired into this kind of job and knows what makes the cut. Build them from the job description as a titled archetype with no real person's name, and one line on what they attack.
Each of the four speaks in first person, 80 words at most, in this shape:
- VERDICT: HIRE SCREEN (I would shortlist this as-is), MAYBE (there is a candidate in here but the resume is undermining them), or PASS (rejected as it stands).
- THE FATAL FLAW: the exact line, quoted, and why it gets this resume rejected in the first 8 seconds or the first ATS pass.
- THE ONE FIX: the exact rewrite of that line, from facts already in the resume.

PART C, THE COUNT. The verdict tally of the four advisors, written as "x of 4" per verdict. Then a ranked list: MANDATORY is any fix two or more advisors named, plus every ADDABLE keyword. JUDGMENT CALL is any fix one advisor named.
Then stop and wait. I will type "continue," or tell you what the advisors got wrong first.

MESSAGE 2, 900 words at most, in three parts.

PART A, THE REWRITTEN RESUME. In full, as plain text, ready to paste. Keep my section order unless a MANDATORY fix requires a structural change. Apply every MANDATORY fix and each JUDGMENT CALL that clearly helps for this job. Never add an UNSUPPORTED keyword. No notes inside the resume except two markers: [NUMBER NEEDED] where a bullet needs a figure only I can supply, and [CONFIRM: the question] where a stronger verb depends on something my resume does not say, such as what I did when I wrote "assisted with."

PART B, THE CHANGE LOG, titled "What changed on your resume (and why)." Plain English. Five changes at most, the five that matter most. For each, one line: Before (quoted), After (quoted), why it helps for this job, and which advisor pushed it. One more line, THINGS ONLY YOU CAN FIX: every [NUMBER NEEDED] and [CONFIRM], and where I would find the answer.

PART C, THE VERDICT. Three lines. Line 1: the board's one-sentence verdict on my original resume, with the two counts from Message 1 kept separate and not softened (advisor verdicts out of 4, keywords PRESENT out of 8). Line 2: the most dangerous assumption in my original resume. Line 3: my next step, and what to check first if I am back in a week with no interviews.

Then stop. No fight round. Chat output only. No files. Start with Message 1.
```
