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
- **Home / Dashboard:** ![Home Screen](screenshots/home.png)
- **Mood Logger:** ![Mood Logger](screenshots/mood-logger.png)
- **Screen-Time Dashboard:** ![Screen-Time Dashboard](screenshots/screen-time.png)
- **AI Detox Planner:** ![AI Detox Planner](screenshots/ai-planner.png)
- **Gratitude Journal & Habits:** ![Journal and Habits](screenshots/journal-habits.png)
- **Before & After Iteration:** ![Iteration Comparison](screenshots/iteration.png)

## Prototype & Project Links
- **Figma Prototype:** [Paste your Figma prototype URL here]
- **Canva Prototype (Optional):** [Paste your Canva prototype URL here]
- **AI Logic Flowchart / Simulation Log:** [Link to Draw.io / Google Sheets or file in repo]
- **GitHub Repository:** `https://github.com/[YourUsername]/IADAI%20203([Student_id])-[studentname]`

## Student Information
- **Name:** [Your Full Name]
- **Candidate Registration Number:** [Your Student ID]
- **CRS Name:** Artificial Intelligence
- **Course Name:** Critical and Creative Thinking
- **School Name:** [Your School Name]
