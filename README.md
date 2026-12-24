# IDAI-203-1000480-Jhansi Barigela

# MindPatch: AI-Assisted Digital Detox and Wellness Planner

# MindPatch — Digital Detox & Wellness Planner App Prototype

## Project Overview & Purpose
**MindPatch** is an AI-assisted digital wellness and detox planner app prototype designed for students and young adults experiencing digital fatigue, academic burnout, and screen-time stress. Built with a calm, minimalist interface (soft lavender, crisp white, and pastel blue), MindPatch gently nudges users toward balanced routines, emotional self-awareness, and healthier technology habits.

### Prototype: https://canva.link/ayc0i74qgw6rzcq
### Wireframes: https://thumb-body-21361243.figma.site/

## Research Findings & Behavioral Grounding
- **Digital Fatigue & Youth Mental Health:** Excessive screen time and constant notifications contribute to stress, sleep disruption, and cognitive overload among students.
- **Competitive App Review:** Reviewed existing wellness apps such as *Headspace*, *Forest*, and *Reflectly* to combine guided mindfulness, habit consistency, and low-friction journaling without overwhelming the user.
- **Behavioral Design Concepts:** Applied **nudging**, **positive reinforcement**, and **habit loop models** (Cue → Routine → Reward) to encourage sustainable digital balance rather than strict restriction.

### References
- [WHO Europe — Adolescent/Youth Digital Health & Well-being Report](https://iris.who.int/bitstream/handle/10665/381480/WHO-EURO-2025-12187-51959-79851-eng.pdf?sequence=2&isAllowed=y)
- [NCBI / PMC — Digital Well-Being & Screen Time Research (PMC8221420)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8221420/)
- [NCBI / PMC — Youth Mental Health & Technology (PMC9638701)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9638701/)
- [Nielsen Norman Group — Emotional Design](https://www.nngroup.com/topic/emotional-design/)
- [Calm Technology Principles](https://calmtech.com/)

## Key Features & App Flow
1. **Mood Logging:** Quick 1–5 emoji slider with labeled emotional states and color-coded context tags (*Study, Social Media, Tired*).
2. **Screen-Time Input Dashboard:** Manual daily screen-time logging with simple category breakdowns and weekly visual trends.
3. **AI-Generated Detox Planner:** Suggests personalized detox breaks based on mood, screen time, time of day, and routine patterns, with gentle *Accept / Snooze / Swap* controls.
4. **Gratitude Journal:** A calm, distraction-free reflection space with daily prompts and saved entry history.
5. **Habit Tracker with Rewards:** Daily wellness checklists, streak counters, goal progress bars, and encouraging badges.
6. **Daily Wellness Tips & Nudges:** Bite-sized mindful tech tips and adaptive evening/study reminders.

**Core User Flow:**
`Home Dashboard` → `Mood Logger` → `Screen-Time Input` → `AI Detox Planner & Nudge` → `Gratitude Journal` → `Habit Tracker & Rewards`

## AI Logic Simulation & Adaptation
While no live ML model is coded, MindPatch's adaptive planner logic is mapped via flowchart and a simulated 5-day behavior log:
- **Inputs:** `mood_score` (1–5), `screen_time_hrs`, `time_of_day`, `routine_pattern`.
- **Example Rule:** `IF mood_score < 3 AND screen_time_hrs > 2.0 → suggest 20-minute offline reset`.
- **5-Day Adaptation:** Shifts break duration and nudge timing based on whether users complete or snooze suggestions (e.g., adjusting from 20-min evening resets to 10-min walks or evening gratitude prompts).
- **Future Integrations:** Journal sentiment analysis, wearable sleep/stress sync, and calendar integration.

## Testing, Reflection & Iterations
Usability testing was conducted with **[2–3]** peers using structured Google Forms feedback.
- **Iteration 1 (Mood Logger):** Added clear text labels beneath emojis (*Overwhelmed, Tired, Okay, Good, Calm*) to reduce hesitation.
- **Iteration 2 (AI Nudge Controls):** Added *Snooze 15 min* and *Swap Activity* options alongside *Accept* so nudges feel supportive rather than intrusive.

## Screenshots & Demo Walkthrough
- **Home / Dashboard:** <img width="412" height="886" alt="image" src="https://github.com/user-attachments/assets/0ea5b8f8-2986-44b6-a489-4d042abbdf51" />

- **Mood Logger:** <img width="406" height="878" alt="image" src="https://github.com/user-attachments/assets/21546354-b57d-4d2f-8452-3f6a3a15745e" />

- **Screen-Time Dashboard:** <img width="410" height="886" alt="image" src="https://github.com/user-attachments/assets/8deef8c7-8b24-4579-9344-a29211ba9efc" />

- **AI Detox Planner:** <img width="410" height="882" alt="image" src="https://github.com/user-attachments/assets/1a99cf5b-f4b2-40d5-90d4-bc50bc274f69" />

- **Gratitude Journal & Habits:** <img width="408" height="880" alt="image" src="https://github.com/user-attachments/assets/217ded5a-bd4f-407b-b00e-63038edafe3f" />

## Prototype & Project Links
- **Figma Prototype:* (https://thumb-body-21361243.figma.site/)
- **Canva Prototype (Optional):** //canva.link/ayc0i74qgw6rzcq
- **AI Logic Flowchart / Simulation Log:** (https://docs.google.com/spreadsheets/d/1MsHSDEH910KUGJxD8p-1K6oxVVvq2uflwwEKYvGGmss/edit?usp=sharing)

## Student Information
- **Name:** Jhansi Barigela
- **Candidate Registration Number:** 1000480
- **CRS Name:** Artificial Intelligence
- **Course Name:** Critical and Creative Thinking
- **School Name:** Birla Open Minds International School, Kollur
