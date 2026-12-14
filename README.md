# Think-First-
Think First — a single-file, mobile-friendly web app designed for students and working professionals, with zero personal questions (no names, schools, or employers asked).
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Think First</title>
  <style>
    :root {
      --bg: #f5f7fa;
      --card: #ffffff;
      --soft: #eef2f7;
      --text: #161b26;
      --muted: #5a6475;
      --border: #dce2ec;
      --blue: #2563eb;
      --blue-dark: #1d4ed8;
      --blue-soft: #eff6ff;
      --green: #0f766e;
      --green-soft: #ecfdf5;
      --amber: #b45309;
      --amber-soft: #fffbeb;
      --radius: 16px;
      --radius-sm: 11px;
      --shadow: 0 2px 12px rgba(22, 27, 38, 0.06);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
    }

    .hidden { display: none !important; }

    /* Top Header */
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }

    .header-inner {
      max-width: 780px;
      margin: 0 auto;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 9px;
      font-weight: 800;
      font-size: 1.05rem;
      letter-spacing: -0.02em;
    }

    .brand-icon {
      width: 32px;
      height: 32px;
      border-radius: 9px;
      background: var(--text);
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 0.85rem;
      font-weight: 800;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .nav-tabs {
      display: flex;
      background: var(--soft);
      padding: 3px;
      border-radius: 10px;
      gap: 3px;
    }

    .nav-btn {
      border: 0;
      background: transparent;
      color: var(--muted);
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 0.86rem;
      font-weight: 650;
      cursor: pointer;
      min-height: 36px;
    }

    .nav-btn.active {
      background: var(--card);
      color: var(--text);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
    }

    .role-chip {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      border-radius: 999px;
      padding: 6px 11px;
      font-size: 0.78rem;
      font-weight: 650;
      cursor: pointer;
      min-height: 34px;
    }

    .role-chip:hover { background: var(--soft); }

    /* Container */
    main {
      max-width: 780px;
      margin: 0 auto;
      padding: 20px 16px 56px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      margin-bottom: 16px;
    }

    h1, h2, h3 {
      margin: 0 0 8px;
      letter-spacing: -0.02em;
      line-height: 1.25;
    }

    h1 { font-size: 1.45rem; }
    h2 { font-size: 1.15rem; }
    h3 { font-size: 0.98rem; }

    p { margin: 0 0 12px; }

    /* Welcome / Track Selection Screen */
    .welcome-wrap {
      max-width: 560px;
      margin: 24px auto 0;
      text-align: center;
    }

    .welcome-sub {
      color: var(--muted);
      font-size: 1rem;
      margin-bottom: 22px;
    }

    .role-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      text-align: left;
    }

    .role-card {
      border: 2px solid var(--border);
      background: var(--card);
      border-radius: var(--radius);
      padding: 20px;
      cursor: pointer;
      transition: all 0.15s ease;
      font-family: inherit;
      color: var(--text);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .role-card:hover {
      border-color: var(--blue);
      background: var(--blue-soft);
      transform: translateY(-2px);
    }

    .role-emoji {
      font-size: 1.8rem;
      line-height: 1;
    }

    .role-title {
      font-size: 1.1rem;
      font-weight: 750;
    }

    .role-desc {
      font-size: 0.88rem;
      color: var(--muted);
      line-height: 1.45;
    }

    .privacy-note {
      margin-top: 18px;
      font-size: 0.82rem;
      color: var(--muted);
    }

    /* Stepper */
    .stepper {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 16px;
    }

    .step-pill {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 10px;
      font-size: 0.8rem;
      font-weight: 650;
      color: var(--muted);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
    }

    .step-pill.active {
      border-color: var(--blue);
      background: var(--blue-soft);
      color: var(--blue);
    }

    .step-pill.done {
      border-color: #a7f3d0;
      background: var(--green-soft);
      color: var(--green);
    }

    .step-num {
      width: 20px;
      height: 20px;
      border-radius: 999px;
      background: rgba(0, 0, 0, 0.08);
      display: grid;
      place-items: center;
      font-size: 0.72rem;
      flex-shrink: 0;
    }

    .step-pill.active .step-num { background: var(--blue); color: #fff; }
    .step-pill.done .step-num { background: var(--green); color: #fff; }

    /* Challenge */
    .top-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
    }

    .pill {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 650;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--soft);
      color: var(--muted);
    }

    .pill.blue { background: var(--blue-soft); color: var(--blue); }
    .pill.green { background: var(--green-soft); color: var(--green); }

    .scenario-box {
      background: var(--soft);
      border-left: 3px solid var(--text);
      padding: 14px 15px;
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
      margin: 10px 0 14px;
      font-size: 0.96rem;
    }

    .prompt-q {
      font-weight: 700;
      margin: 0;
      font-size: 1rem;
    }

    /* Inputs & Buttons */
    label {
      display: block;
      font-weight: 700;
      font-size: 0.93rem;
      margin-bottom: 8px;
    }

    textarea {
      width: 100%;
      min-height: 160px;
      padding: 14px;
      font-family: inherit;
      font-size: 1rem;
      line-height: 1.5;
      color: var(--text);
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: var(--radius-sm);
      resize: vertical;
    }

    textarea:focus {
      outline: none;
      border-color: var(--blue);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
    }

    .meta-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      margin-top: 8px;
      font-size: 0.82rem;
      color: var(--muted);
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 14px;
    }

    .btn {
      border: 1px solid transparent;
      border-radius: 11px;
      padding: 11px 18px;
      min-height: 46px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 650;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-primary { background: var(--blue); color: #fff; }
    .btn-primary:hover:not(:disabled) { background: var(--blue-dark); }
    .btn-primary:disabled { opacity: 0.45; cursor: not-allowed; }

    .btn-secondary {
      background: var(--card);
      border-color: var(--border);
      color: var(--text);
    }
    .btn-secondary:hover { background: var(--soft); }

    .btn-ghost {
      background: transparent;
      color: var(--muted);
      padding: 6px 10px;
      min-height: 36px;
      font-size: 0.84rem;
    }
    .btn-ghost:hover { background: var(--soft); color: var(--text); }

    /* Probes */
    .probe-list {
      display: grid;
      gap: 10px;
      margin-top: 10px;
    }

    .probe-item {
      background: var(--amber-soft);
      border: 1px solid #fde68a;
      border-radius: var(--radius-sm);
      padding: 13px 14px;
      display: flex;
      gap: 11px;
      align-items: flex-start;
    }

    .probe-num {
      width: 24px;
      height: 24px;
      border-radius: 7px;
      background: var(--amber);
      color: #fff;
      font-size: 0.8rem;
      font-weight: 700;
      display: grid;
      place-items: center;
      flex-shrink: 0;
      margin-top: 1px;
    }

    .probe-text {
      font-size: 0.95rem;
      font-weight: 550;
      color: #451a03;
    }

    .draft-box {
      background: var(--soft);
      border-radius: var(--radius-sm);
      padding: 12px;
      font-size: 0.9rem;
      color: var(--muted);
      white-space: pre-wrap;
      max-height: 150px;
      overflow-y: auto;
    }

    /* Scores */
    .score-summary {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin: 12px 0 16px;
    }

    .score-stat {
      background: var(--soft);
      border-radius: var(--radius-sm);
      padding: 12px;
      text-align: center;
    }

    .stat-label {
      font-size: 0.74rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--muted);
    }

    .stat-val {
      font-size: 1.4rem;
      font-weight: 800;
      margin-top: 2px;
    }

    .gain-pos { color: var(--green); }
    .gain-flat { color: var(--muted); }

    .rubric-list {
      display: grid;
      gap: 12px;
    }

    .rubric-item {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 14px;
    }

    .rubric-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
    }

    .score-pair {
      display: flex;
      align-items: center;
      gap: 6px;
      font-weight: 700;
      font-size: 0.88rem;
    }

    .chip {
      padding: 3px 8px;
      border-radius: 7px;
      background: var(--soft);
    }

    .chip.v2 { background: var(--blue-soft); color: var(--blue); }

    .explain-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .explain-card {
      background: var(--bg);
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 0.88rem;
    }

    .explain-card strong {
      display: block;
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--muted);
      margin-bottom: 4px;
    }

    /* Dashboard */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-bottom: 16px;
    }

    .kpi-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      box-shadow: var(--shadow);
      text-align: center;
    }

    .skill-bars {
      display: grid;
      gap: 12px;
      margin-top: 10px;
    }

    .skill-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.88rem;
      font-weight: 650;
      margin-bottom: 5px;
    }

    .track {
      height: 10px;
      background: var(--soft);
      border-radius: 999px;
      overflow: hidden;
    }

    .fill {
      height: 100%;
      border-radius: 999px;
    }

    .history-list {
      display: grid;
      gap: 10px;
      margin-top: 10px;
    }

    .history-card {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      overflow: hidden;
    }

    .history-btn {
      width: 100%;
      border: 0;
      background: var(--card);
      padding: 13px 14px;
      text-align: left;
      cursor: pointer;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      font-family: inherit;
      color: var(--text);
    }

    .history-btn:hover { background: var(--bg); }

    .history-body {
      border-top: 1px solid var(--border);
      background: #fafbfd;
      padding: 14px;
      display: grid;
      gap: 10px;
      font-size: 0.88rem;
    }

    .empty-msg {
      text-align: center;
      color: var(--muted);
      padding: 24px 12px;
      font-size: 0.92rem;
    }

    @media (max-width: 640px) {
      .role-grid { grid-template-columns: 1fr; }
      .explain-grid { grid-template-columns: 1fr; }
      .score-summary { grid-template-columns: 1fr; }
      .kpi-grid { grid-template-columns: 1fr; }
      .step-label { display: none; }
      .card { padding: 16px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand">
        <div class="brand-icon">TF</div>
        <span>Think First</span>
      </div>
      <div class="header-actions hidden" id="appNav">
        <button class="role-chip" id="switchRoleBtn" type="button" title="Switch track"></button>
        <nav class="nav-tabs" aria-label="Main navigation">
          <button class="nav-btn active" id="navPractice" type="button">Practice</button>
          <button class="nav-btn" id="navDashboard" type="button">Progress</button>
        </nav>
      </div>
    </div>
  </header>

  <main>
    <!-- SCREEN 0: Role Selection (First Screen) -->
    <section id="welcomeScreen" class="welcome-wrap">
      <div class="card">
        <h1>Welcome to Think First</h1>
        <p class="welcome-sub">
          Build sharper judgment in 5 minutes. Write your own take before seeing any feedback, answer two follow-up questions, and track how your thinking improves.
        </p>
        <p style="font-weight:700; margin-bottom:12px;">Choose your track to begin:</p>
        <div class="role-grid">
          <button class="role-card" id="pickStudentBtn" type="button">
            <div class="role-emoji">🎓</div>
            <div class="role-title">Student</div>
            <div class="role-desc">
              Everyday campus, study, teamwork, and media-literacy challenges.
            </div>
          </button>
          <button class="role-card" id="pickProfessionalBtn" type="button">
            <div class="role-emoji">💼</div>
            <div class="role-title">Professional</div>
            <div class="role-desc">
              Workplace decisions, team dynamics, data claims, and project trade-offs.
            </div>
          </button>
        </div>
        <p class="privacy-note">
          No account needed. We never ask for your name, school, or employer.
        </p>
      </div>
    </section>

    <!-- SCREEN 1: Practice Flow -->
    <section id="practiceView" class="hidden">
      <div class="stepper">
        <div class="step-pill active" id="step1Pill">
          <span class="step-num">1</span>
          <span class="step-label">Your Answer</span>
        </div>
        <div class="step-pill" id="step2Pill">
          <span class="step-num">2</span>
          <span class="step-label">Two Questions & Revise</span>
        </div>
        <div class="step-pill" id="step3Pill">
          <span class="step-num">3</span>
          <span class="step-label">Scores</span>
        </div>
      </div>

      <!-- Challenge Card -->
      <article class="card">
        <div class="top-row">
          <div>
            <span class="pill blue" id="challengeTrackPill"></span>
            <span class="pill" id="challengeTagPill"></span>
          </div>
          <button class="btn btn-ghost" id="swapChallengeBtn" type="button">Try another ↻</button>
        </div>
        <h1 id="challengeTitle"></h1>
        <div class="scenario-box" id="challengeScenario"></div>
        <p class="prompt-q" id="challengePrompt"></p>
      </article>

      <!-- Step 1: Write Independently -->
      <section class="card" id="step1Card">
        <label for="v1Input">Write your own answer first</label>
        <textarea
          id="v1Input"
          placeholder="Share what you think is really going on, what evidence might be missing, and what you would do..."
        ></textarea>
        <div class="meta-row">
          <span id="v1Counter">0 words (write at least 15 words)</span>
          <span>Feedback stays hidden until you submit.</span>
        </div>
        <div class="btn-row">
          <button class="btn btn-primary" id="submitV1Btn" type="button" disabled>
            Submit My Answer
          </button>
        </div>
      </section>

      <!-- Step 2: Two Probing Questions + Revision -->
      <section id="step2Section" class="hidden">
        <div class="card">
          <div class="top-row">
            <h2>Two Questions to Test Your Thinking</h2>
            <span class="pill">No answer given</span>
          </div>
          <div class="probe-list" id="probeList"></div>
          <details style="margin-top:12px;">
            <summary style="cursor:pointer; font-size:0.86rem; font-weight:650; color:var(--muted);">
              Look back at your first answer (V1)
            </summary>
            <div class="draft-box" id="v1Preview" style="margin-top:8px;"></div>
          </details>
        </div>

        <div class="card">
          <label for="v2Input">Revise your answer (V2)</label>
          <textarea
            id="v2Input"
            placeholder="Update your answer to address the two questions above..."
          ></textarea>
          <div class="meta-row">
            <span id="v2Counter">0 words</span>
            <button class="btn btn-ghost" id="resetV2Btn" type="button">Reset to V1</button>
          </div>
          <div class="btn-row">
            <button class="btn btn-primary" id="submitV2Btn" type="button">
              Score Both Versions
            </button>
          </div>
        </div>
      </section>

      <!-- Step 3: Scores & Plain-Language Explanations -->
      <section id="step3Section" class="hidden">
        <div class="card">
          <div class="top-row">
            <h2>How Your Thinking Improved</h2>
            <span class="pill green">Saved to Progress</span>
          </div>

          <div class="score-summary">
            <div class="score-stat">
              <div class="stat-label">First Draft (V1)</div>
              <div class="stat-val" id="v1AvgOut">—</div>
            </div>
            <div class="score-stat">
              <div class="stat-label">Revised (V2)</div>
              <div class="stat-val" id="v2AvgOut">—</div>
            </div>
            <div class="score-stat">
              <div class="stat-label">Change</div>
              <div class="stat-val" id="deltaOut">—</div>
            </div>
          </div>

          <div class="rubric-list" id="rubricOut"></div>

          <div class="btn-row" style="margin-top:16px;">
            <button class="btn btn-primary" id="nextChallengeBtn" type="button">
              Next Challenge →
            </button>
            <button class="btn btn-secondary" id="openDashboardBtn" type="button">
              View Progress Dashboard
            </button>
          </div>
        </div>
      </section>
    </section>

    <!-- SCREEN 2: Progress Dashboard -->
    <section id="dashboardView" class="hidden">
      <div class="kpi-grid">
        <div class="kpi-box">
          <div class="stat-label">Completed</div>
          <div class="stat-val" id="dashCount">0</div>
        </div>
        <div class="kpi-box">
          <div class="stat-label">Avg Revised Score</div>
          <div class="stat-val" id="dashAvgV2">—</div>
        </div>
        <div class="kpi-box">
          <div class="stat-label">Avg Improvement</div>
          <div class="stat-val gain-pos" id="dashAvgGain">—</div>
        </div>
      </div>

      <div class="card">
        <div class="top-row">
          <h2>Score Trend</h2>
          <span class="pill">Gray = First Draft · Blue = Revised</span>
        </div>
        <div id="chartBox" style="overflow-x:auto;"></div>
      </div>

      <div class="card">
        <h2>Average Skill Scores (Revised Answers)</h2>
        <div class="skill-bars" id="skillBarsBox"></div>
      </div>

      <div class="card">
        <div class="top-row">
          <h2>Past Challenges</h2>
          <button class="btn btn-ghost" id="clearDataBtn" type="button" style="color:#b91c1c;">
            Clear History
          </button>
        </div>
        <div class="history-list" id="historyListBox"></div>
      </div>
    </section>
  </main>

  <script>
    (function () {
      "use strict";

      const STORAGE_KEY = "think_first_sessions_v2";

      const CHALLENGES = {
        student: [
          {
            id: "stu-group-project",
            tag: "Teamwork",
            title: "The Silent Group Member",
            scenario:
              "Two days before a big class presentation, one teammate still hasn't finished their slides and stopped replying to group messages. Another teammate suggests doing the missing work overnight and removing the silent person's name from the cover slide.",
            prompt:
              "What might be happening here, and what is the smartest way for the group to handle the next 48 hours?",
            keywords: [
              "check", "ask", "emergency", "sick", "family", "stress", "instructor",
              "teacher", "professor", "deadline", "backup", "plan", "split", "fair",
              "evidence", "messages", "credit", "honest", "conflict", "boundary"
            ],
            probes: [
              {
                signals: ["sick", "emergency", "family", "ask", "reason", "why", "check in", "call", "reach out"],
                question:
                  "Before assuming your teammate is simply lazy, what real-life reasons could explain their silence—and how would you check?"
              },
              {
                signals: ["instructor", "teacher", "professor", "ta", "email", "document", "log", "record"],
                question:
                  "What happens if you remove someone's name on your own without looping in the instructor or keeping a fair record of who did what?"
              },
              {
                signals: ["split", "backup", "divide", "plan b", "draft", "midnight", "deadline", "burnout"],
                question:
                  "How can the rest of the team protect your final grade right now without burning out one person overnight?"
              },
              {
                signals: ["future", "next time", "clear", "role", "checkpoint", "agreement"],
                question:
                  "What simple check-in habit could keep a situation like this from happening on a future project?"
              }
            ]
          },
          {
            id: "stu-viral-study",
            tag: "Study Habits",
            title: "The Viral Study Hack",
            scenario:
              "A popular study creator posts a video claiming: 'Just re-read your chapters twice and highlight key lines—it got 84% of my followers higher grades!' The claim comes from a quick poll on their social media page.",
            prompt:
              "Should you trust this study advice for your upcoming exams? Explain what makes the claim weak or strong.",
            keywords: [
              "poll", "bias", "follower", "self-report", "active", "recall", "quiz",
              "practice", "test", "passive", "recognition", "memory", "compare",
              "control", "other", "sleep", "time", "sample", "proof"
            ],
            probes: [
              {
                signals: ["poll", "follower", "bias", "self-report", "volunteer", "sample", "who"],
                question:
                  "Who usually votes in an influencer's quick poll—and why might fans who had bad results stay quiet or skip voting?"
              },
              {
                signals: ["active", "recall", "quiz", "practice", "test", "passive", "forget", "familiar"],
                question:
                  "Why can re-reading and highlighting make material feel familiar during study time while still failing you on a real test?"
              },
              {
                signals: ["compare", "control", "experiment", "else", "other", "hour", "time"],
                question:
                  "Even if some followers improved, how do you know it wasn't just because they spent more total hours studying?"
              },
              {
                signals: ["instead", "flashcard", "explain", "problem", "mix", "test yourself"],
                question:
                  "How could you test this method against a different study habit on one small quiz before finals?"
              }
            ]
          },
          {
            id: "stu-ai-shortcut",
            tag: "Choices & Ethics",
            title: "The Late-Night Essay Shortcut",
            scenario:
              "You have three deadlines in one week and feel exhausted. A friend suggests letting an AI chatbot write your entire 1,000-word reflection essay and just changing a few sentences so it sounds like you. 'Everyone does it for busywork,' they say.",
            prompt:
              "Weigh the short-term relief against the real risks and missed value of taking that shortcut.",
            keywords: [
              "learn", "skill", "writing", "think", "voice", "policy", "rule",
              "plagiarism", "detect", "hallucinat", "wrong", "fake", "habit",
              "trust", "extension", "outline", "feedback", "rubric", "honest"
            ],
            probes: [
              {
                signals: ["skill", "learn", "think", "future", "exam", "interview", "habit", "muscle"],
                question:
                  "Beyond the risk of getting caught, what skill or confidence do you quietly lose if you skip wrestling with your own thoughts?"
              },
              {
                signals: ["extension", "ask", "outline", "brainstorm", "feedback", "chunk", "smaller", "imperfect"],
                question:
                  "If the real problem is having three deadlines at once, what honest options exist besides turning in AI-written work?"
              },
              {
                signals: ["wrong", "fake", "citation", "generic", "rule", "policy", "consequence", "trust"],
                question:
                  "What risks come from trusting a chatbot's facts or voice when your grade—and your instructor's trust—is on the line?"
              },
              {
                signals: ["everyone", "bandwagon", "excuse", "peer"],
                question:
                  "Why is 'everyone does it' a weak reason to make a decision about your own work?"
              }
            ]
          },
          {
            id: "stu-campus-coffee",
            tag: "Everyday Logic",
            title: "The Campus Cafe Price Hike",
            scenario:
              "Your campus coffee shop raised drink prices by 20% at the start of the month. Two weeks later, total daily dollar sales were almost the same as last month. The manager declares: 'Students don't mind the higher prices at all.'",
            prompt:
              "Look closely at the manager's math and reasoning. What might they be missing?",
            keywords: [
              "fewer", "customer", "cup", "volume", "weather", "midterm", "exam",
              "cold", "wait", "alternative", "walk", "thermos", "home", "habit",
              "two weeks", "long-term", "cost", "profit", "math"
            ],
            probes: [
              {
                signals: ["fewer", "customer", "volume", "cup", "unit", "math", "20%"],
                question:
                  "If prices went up 20% and total dollar sales stayed flat, what actually happened to the number of students buying coffee?"
              },
              {
                signals: ["midterm", "exam", "weather", "cold", "rain", "event", "calendar", "week"],
                question:
                  "Two weeks is a short window—what campus events (like midterms or cold weather) could temporarily keep sales up even if students hate the price?"
              },
              {
                signals: ["habit", "alternative", "home", "other", "thermos", "adjust", "next month"],
                question:
                  "Why might students still buy drinks this week out of habit, yet switch to making coffee at home next month?"
              },
              {
                signals: ["survey", "ask", "count", "compare", "loyalty", "snack"],
                question:
                  "What simple numbers should the manager check before assuming students are happy?"
              }
            ]
          }
        ],

        professional: [
          {
            id: "pro-support-drop",
            tag: "Data & Operations",
            title: "The 35% Drop in Support Tickets",
            scenario:
              "Six weeks after launching an automated help bot, customer support tickets dropped by 35%. Pleased by the chart, a manager recommends cutting the human support team by a third next quarter to save money.",
            prompt:
              "Evaluate the manager's reasoning and explain what the team should check before cutting staff.",
            keywords: [
              "churn", "leave", "quit", "frustrat", "broken", "hidden", "form",
              "season", "holiday", "baseline", "satisfaction", "csat", "rating",
              "complex", "hard", "escalat", "accurate", "wrong", "repeat", "users"
            ],
            probes: [
              {
                signals: ["churn", "leave", "quit", "give up", "frustrat", "active", "retention"],
                question:
                  "Could fewer tickets mean frustrated customers are quietly giving up or leaving instead of getting their problems solved?"
              },
              {
                signals: ["broken", "hidden", "hard to find", "button", "ui", "form", "contact"],
                question:
                  "What if the new help bot simply made it harder to reach a human, blocking tickets without fixing issues?"
              },
              {
                signals: ["season", "month", "calendar", "holiday", "last year", "baseline", "short"],
                question:
                  "Six weeks is a short time—what normal seasonal dips or product changes could explain fewer tickets?"
              },
              {
                signals: ["complex", "hard", "escalat", "csat", "rating", "accuracy", "wrong", "cut"],
                question:
                  "If the bot only handles easy questions while humans get the hardest ones, what happens to response quality if you cut a third of the team?"
              }
            ]
          },
          {
            id: "pro-remote-hours",
            tag: "Management",
            title: "The Chat Activity Report",
            scenario:
              "IT logs show remote employees spend 12% fewer hours active on team chat and send fewer messages than in-office staff. Based on this report, leadership plans to order everyone back to the office 5 days a week starting next month.",
            prompt:
              "What is weak about the evidence behind this decision, and what could go wrong if they roll it out?",
            keywords: [
              "output", "result", "quality", "work", "focus", "deep", "interrupt",
              "distract", "role", "job", "department", "quit", "turnover", "talent",
              "morale", "commute", "game", "busy", "pilot", "test", "measure"
            ],
            probes: [
              {
                signals: ["output", "result", "quality", "deliver", "goal", "focus", "deep", "interrupt"],
                question:
                  "Do chat hours actually measure good work—or could fewer chat messages mean longer blocks of uninterrupted focus?"
              },
              {
                signals: ["role", "job", "department", "senior", "team", "compare", "different"],
                question:
                  "Could the remote group and the in-office group do different types of jobs, making a direct chat comparison unfair?"
              },
              {
                signals: ["quit", "turnover", "leave", "talent", "hiring", "morale", "cost", "commute"],
                question:
                  "What hidden costs—like top performers quitting or harder hiring—might outweigh any benefit of a strict 5-day rule?"
              },
              {
                signals: ["pilot", "test", "survey", "hybrid", "try", "small", "measure"],
                question:
                  "How could leadership test where in-person time genuinely helps before making a permanent, all-or-nothing rule?"
              }
            ]
          },
          {
            id: "pro-toxic-star",
            tag: "Team Culture & Risk",
            title: "The High-Selling Troublemaker",
            scenario:
              "Your top salesperson brings in 25% of total company revenue. However, two junior teammates recently quit because of how harshly this person treats them, and engineering says the rep keeps promising custom features to clients without asking first.",
            prompt:
              "How should leadership judge this person's real value to the company and handle the next 30 days?",
            keywords: [
              "cost", "rework", "engineering", "churn", "refund", "quit", "hiring",
              "culture", "trust", "message", "standard", "rule", "approval", "sign-off",
              "warning", "boundary", "fire", "transition", "risk", "depend"
            ],
            probes: [
              {
                signals: ["cost", "rework", "engineering", "churn", "refund", "hiring", "replace", "net"],
                question:
                  "Once you subtract the cost of replacing teammates who quit and building unplanned custom features, is that 25% revenue as profitable as it looks?"
              },
              {
                signals: ["culture", "message", "signal", "standard", "tolerate", "other", "trust"],
                question:
                  "What lesson does the rest of the company learn if hitting sales targets excuses mistreating colleagues?"
              },
              {
                signals: ["approval", "sign-off", "process", "system", "commission", "incentive", "rule"],
                question:
                  "What missing company rule or sales incentive allowed unapproved features to be promised in the first place?"
              },
              {
                signals: ["boundary", "pip", "warning", "deadline", "fire", "exit", "transition", "account", "risk"],
                question:
                  "Whether you set a strict final warning or let them go, how do you protect key client relationships from relying on one person?"
              }
            ]
          },
          {
            id: "pro-rush-launch",
            tag: "Trade-offs",
            title: "The Two-Week Client Demand",
            scenario:
              "A major client threatens to cancel their contract unless your team builds and ships a custom feature in two weeks. Your engineers warn that rushing it means skipping safety tests and risking bugs for every other customer.",
            prompt:
              "How should you weigh the trade-offs here and respond to both the client and your team?",
            keywords: [
              "other", "customer", "reputation", "bug", "outage", "workaround",
              "manual", "temporary", "phase", "partial", "bluff", "negotiate",
              "real need", "why", "contract", "cost", "burnout", "test", "honest"
            ],
            probes: [
              {
                signals: ["why", "real need", "problem", "workaround", "manual", "temporary", "simpler"],
                question:
                  "Have you checked what underlying problem the client is actually trying to solve—and whether a simple temporary workaround could hold them over?"
              },
              {
                signals: ["other", "customer", "all users", "bug", "outage", "reputation", "trust", "support"],
                question:
                  "How does the potential loss of one client compare against the risk of breaking the product for all your other customers?"
              },
              {
                signals: ["phase", "split", "scope", "timeline", "negotiate", "honest", "date"],
                question:
                  "If the client needs certainty more than perfection, how could you offer a smaller safe first step within two weeks and a firm date for the rest?"
              },
              {
                signals: ["precedent", "future", "every", "demand", "habit", "burnout"],
                question:
                  "What precedent do you set with this client—and your engineers—if threats force you to skip quality checks?"
              }
            ]
          }
        ]
      };

      // App State
      let selectedTrack = null; // "student" | "professional"
      let currentIdx = 0;
      let currentV1 = "";
      let activeProbes = [];
      let savedThisAttempt = false;

      // Elements
      const appNav = document.getElementById("appNav");
      const switchRoleBtn = document.getElementById("switchRoleBtn");
      const navPractice = document.getElementById("navPractice");
      const navDashboard = document.getElementById("navDashboard");

      const welcomeScreen = document.getElementById("welcomeScreen");
      const pickStudentBtn = document.getElementById("pickStudentBtn");
      const pickProfessionalBtn = document.getElementById("pickProfessionalBtn");

      const practiceView = document.getElementById("practiceView");
      const dashboardView = document.getElementById("dashboardView");

      const step1Pill = document.getElementById("step1Pill");
      const step2Pill = document.getElementById("step2Pill");
      const step3Pill = document.getElementById("step3Pill");

      const challengeTrackPill = document.getElementById("challengeTrackPill");
      const challengeTagPill = document.getElementById("challengeTagPill");
      const challengeTitle = document.getElementById("challengeTitle");
      const challengeScenario = document.getElementById("challengeScenario");
      const challengePrompt = document.getElementById("challengePrompt");
      const swapChallengeBtn = document.getElementById("swapChallengeBtn");

      const step1Card = document.getElementById("step1Card");
      const v1Input = document.getElementById("v1Input");
      const v1Counter = document.getElementById("v1Counter");
      const submitV1Btn = document.getElementById("submitV1Btn");

      const step2Section = document.getElementById("step2Section");
      const probeList = document.getElementById("probeList");
      const v1Preview = document.getElementById("v1Preview");
      const v2Input = document.getElementById("v2Input");
      const v2Counter = document.getElementById("v2Counter");
      const resetV2Btn = document.getElementById("resetV2Btn");
      const submitV2Btn = document.getElementById("submitV2Btn");

      const step3Section = document.getElementById("step3Section");
      const v1AvgOut = document.getElementById("v1AvgOut");
      const v2AvgOut = document.getElementById("v2AvgOut");
      const deltaOut = document.getElementById("deltaOut");
      const rubricOut = document.getElementById("rubricOut");
      const nextChallengeBtn = document.getElementById("nextChallengeBtn");
      const openDashboardBtn = document.getElementById("openDashboardBtn");

      // Helpers
      function countWords(text) {
        const clean = text.trim();
        return clean ? clean.split(/\s+/).length : 0;
      }

      function clamp(val, min, max) {
        return Math.min(max, Math.max(min, val));
      }

      function round1(val) {
        return Math.round(val * 10) / 10;
      }

      function escapeHtml(str) {
        return str
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#039;");
      }

      function loadHistory() {
        try {
          const data = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
          return Array.isArray(data) ? data : [];
        } catch {
          return [];
        }
      }

      function saveHistory(list) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
      }

      function trackLabel(track) {
        return track === "student" ? "Student" : "Professional";
      }

      // Track Selection
      function startTrack(track) {
        selectedTrack = track;
        switchRoleBtn.textContent = `${track === "student" ? "🎓" : "💼"} ${trackLabel(track)} ▾`;

        welcomeScreen.classList.add("hidden");
        appNav.classList.remove("hidden");
        showTab("practice");

        // Pick first uncompleted challenge in this track
        const list = CHALLENGES[selectedTrack];
        const doneIds = new Set(loadHistory().map((item) => item.challengeId));
        const uncompleted = list.findIndex((c) => !doneIds.has(c.id));
        loadChallenge(uncompleted >= 0 ? uncompleted : 0);
      }

      pickStudentBtn.addEventListener("click", () => startTrack("student"));
      pickProfessionalBtn.addEventListener("click", () => startTrack("professional"));

      switchRoleBtn.addEventListener("click", () => {
        appNav.classList.add("hidden");
        practiceView.classList.add("hidden");
        dashboardView.classList.add("hidden");
        welcomeScreen.classList.remove("hidden");
        window.scrollTo({ top: 0, behavior: "smooth" });
      });

      function showTab(tab) {
        if (tab === "practice") {
          navPractice.classList.add("active");
          navDashboard.classList.remove("active");
          practiceView.classList.remove("hidden");
          dashboardView.classList.add("hidden");
        } else {
          navDashboard.classList.add("active");
          navPractice.classList.remove("active");
          dashboardView.classList.remove("hidden");
          practiceView.classList.add("hidden");
          renderDashboard();
        }
      }

      navPractice.addEventListener("click", () => showTab("practice"));
      navDashboard.addEventListener("click", () => showTab("dashboard"));

      // Challenge Loading
      function setStep(num) {
        [step1Pill, step2Pill, step3Pill].forEach((pill, i) => {
          pill.classList.remove("active", "done");
          if (i + 1 < num) pill.classList.add("done");
          else if (i + 1 === num) pill.classList.add("active");
        });
      }

      function loadChallenge(index) {
        const list = CHALLENGES[selectedTrack];
        currentIdx = index % list.length;
        const ch = list[currentIdx];

        challengeTrackPill.textContent = trackLabel(selectedTrack);
        challengeTagPill.textContent = `${ch.tag} · ${currentIdx + 1}/${list.length}`;
        challengeTitle.textContent = ch.title;
        challengeScenario.textContent = ch.scenario;
        challengePrompt.textContent = ch.prompt;

        currentV1 = "";
        activeProbes = [];
        savedThisAttempt = false;
        v1Input.value = "";
        v2Input.value = "";
        updateV1Counter();

        step1Card.classList.remove("hidden");
        step2Section.classList.add("hidden");
        step3Section.classList.add("hidden");
        setStep(1);
      }

      swapChallengeBtn.addEventListener("click", () => {
        loadChallenge(currentIdx + 1);
      });

      function updateV1Counter() {
        const words = countWords(v1Input.value);
        v1Counter.textContent =
          words < 15
            ? `${words} words (write ${15 - words} more to unlock questions)`
            : `${words} words — ready to submit`;
        submitV1Btn.disabled = words < 15;
      }

      function updateV2Counter() {
        const words = countWords(v2Input.value);
        v2Counter.textContent = `${words} words`;
        submitV2Btn.disabled = words < 15;
      }

      v1Input.addEventListener("input", updateV1Counter);
      v2Input.addEventListener("input", updateV2Counter);

      // Select Two Tailored Probing Questions
      function pickTwoProbes(text, challenge) {
        const lower = text.toLowerCase();
        const ranked = challenge.probes.map((probe, idx) => {
          const hits = probe.signals.reduce((n, sig) => n + (lower.includes(sig) ? 1 : 0), 0);
          return { probe, hits, idx };
        });
        ranked.sort((a, b) => a.hits - b.hits || a.idx - b.idx);
        return [ranked[0].probe, ranked[1].probe];
      }

      // Plain-Language Scorer
      function scoreAnswer(text, challenge, probesUsed, originalDraft = null) {
        const clean = text.trim();
        const lower = clean.toLowerCase();
        const words = clean.split(/\s+/).filter(Boolean);
        const wordCount = words.length;
        const sentences = clean.split(/[.!?]+/).map((s) => s.trim()).filter((s) => s.length > 3);
        const avgSentenceLen = wordCount / Math.max(1, sentences.length);

        // 1. Clarity
        let clarity = 3.2;
        const breaks = /\n\s*\n/.test(clean) || /(^|\n)\s*(\d+\.|-|\*)\s+/.test(clean);
        const flowWords = [
          "first", "second", "third", "because", "however", "so", "therefore",
          "instead", "next", "finally", "overall", "1.", "2."
        ];
        const flowHits = flowWords.filter((w) => lower.includes(w)).length;
        const hasAction = /(should|would|recommend|suggest|first step|before|instead|ask|check)/i.test(clean);

        if (wordCount >= 35) clarity += 1.3;
        if (wordCount >= 75) clarity += 0.8;
        if (breaks) clarity += 1.2;
        clarity += Math.min(1.6, flowHits * 0.45);
        if (hasAction) clarity += 1.0;
        if (avgSentenceLen >= 8 && avgSentenceLen <= 24) clarity += 0.8;
        else if (avgSentenceLen > 34) clarity -= 0.7;

        clarity = round1(clamp(clarity, 1.5, 9.8));

        const clarityWhy = [];
        if (breaks) {
          clarityWhy.push("Breaking your ideas into clear sections makes your answer easy to scan and follow.");
        } else {
          clarityWhy.push("Putting your points into a few short paragraphs or bullet points would make this easier to read.");
        }
        if (flowHits >= 2) {
          clarityWhy.push("Linking words like 'because' or 'instead' clearly connect your reasons.");
        } else {
          clarityWhy.push("Adding simple connecting words (like 'First', 'However', or 'As a next step') would make your line of thought clearer.");
        }
        if (hasAction) {
          clarityWhy.push("You end with a clear decision or next step.");
        } else {
          clarityWhy.push("It isn't fully clear what specific action you want to take.");
        }

        // 2. Evidence
        let evidence = 2.6;
        const topicHits = challenge.keywords.filter((kw) => lower.includes(kw));
        const checkWords = [
          "data", "number", "compare", "check", "ask", "test", "measure",
          "example", "proof", "fact", "assume", "reason", "evidence", "survey", "track"
        ];
        const checkHits = checkWords.filter((w) => lower.includes(w));
        const hasNumbers = /\d+%?/.test(clean);

        evidence += Math.min(2.8, topicHits.length * 0.65);
        evidence += Math.min(2.3, checkHits.length * 0.55);
        if (hasNumbers) evidence += 0.6;
        if (wordCount >= 65) evidence += 0.6;

        let probeHits = 0;
        probesUsed.forEach((p) => {
          if (p.signals.some((s) => lower.includes(s))) probeHits += 1;
        });
        evidence += originalDraft ? probeHits * 0.75 : probeHits * 0.35;
        evidence = round1(clamp(evidence, 1.5, 9.8));

        const evidenceWhy = [];
        if (topicHits.length >= 3) {
          evidenceWhy.push(`You backed up your answer with solid situation details (like ${topicHits.slice(0, 3).join(", ")}).`);
        } else if (topicHits.length >= 1) {
          evidenceWhy.push(`You pointed out a good clue (${topicHits.slice(0, 2).join(", ")}), though a couple of other key facts still need checking.`);
        } else {
          evidenceWhy.push("Your answer leans mostly on general opinion instead of specific facts or clues from the story.");
        }
        if (checkHits.length >= 2) {
          evidenceWhy.push("You also explained how to double-check the facts before acting.");
        } else {
          evidenceWhy.push("Naming what facts or numbers you would check first would make your case much stronger.");
        }

        // 3. Originality
        let originality = 2.8;
        const uniqueSet = new Set(words.map((w) => w.toLowerCase().replace(/[^a-z0-9]/g, "")).filter(Boolean));
        const variety = wordCount > 0 ? uniqueSet.size / wordCount : 0;
        const freshAngles = [
          "long-term", "short-term", "side effect", "hidden", "other side",
          "meanwhile", "balance", "middle", "compromise", "both", "habit",
          "future", "trust", "incentive", "cost", "risk", "another reason", "what if"
        ];
        const angleHits = freshAngles.filter((a) => lower.includes(a));

        if (variety >= 0.6 && wordCount >= 35) originality += 1.1;
        else if (variety >= 0.5) originality += 0.5;
        originality += Math.min(3.1, angleHits.length * 0.75);
        if (wordCount >= 85) originality += 0.8;

        if (originalDraft) {
          if (clean !== originalDraft.trim()) originality += 0.7;
          if (wordCount - countWords(originalDraft) >= 20) originality += 0.8;
        }
        originality = round1(clamp(originality, 1.5, 9.8));

        const originalityWhy = [];
        if (angleHits.length >= 3) {
          originalityWhy.push("You went beyond the obvious first reaction and spotted hidden effects, people's motives, or smart middle-ground options.");
        } else if (angleHits.length >= 1) {
          originalityWhy.push("You brought in a thoughtful extra angle instead of giving a quick yes-or-no take.");
        } else {
          originalityWhy.push("Your answer sticks to the most obvious point; thinking about how other people might react or what happens a month later would add fresh depth.");
        }
        if (originalDraft) {
          if (clean === originalDraft.trim()) {
            originalityWhy.push("Since nothing changed from your first draft, the ideas stayed the same.");
          } else if (probeHits === 2) {
            originalityWhy.push("Great revision—you wove both follow-up questions directly into a richer answer.");
          } else if (wordCount > countWords(originalDraft) + 10) {
            originalityWhy.push("You expanded your thinking nicely from your first draft.");
          }
        }

        const overall = round1((clarity + evidence + originality) / 3);
        return {
          overall,
          clarity: { score: clarity, explanation: clarityWhy.join(" ") },
          evidence: { score: evidence, explanation: evidenceWhy.join(" ") },
          originality: { score: originality, explanation: originalityWhy.join(" ") }
        };
      }

      // Step Actions
      submitV1Btn.addEventListener("click", () => {
        const text = v1Input.value.trim();
        if (countWords(text) < 15) return;

        currentV1 = text;
        const ch = CHALLENGES[selectedTrack][currentIdx];
        activeProbes = pickTwoProbes(currentV1, ch);

        probeList.innerHTML = activeProbes
          .map(
            (p, idx) => `
            <div class="probe-item">
              <div class="probe-num">${idx + 1}</div>
              <div class="probe-text">${escapeHtml(p.question)}</div>
            </div>
          `
          )
          .join("");

        v1Preview.textContent = currentV1;
        v2Input.value = currentV1;
        updateV2Counter();

        step1Card.classList.add("hidden");
        step2Section.classList.remove("hidden");
        step3Section.classList.add("hidden");
        setStep(2);
        step2Section.scrollIntoView({ behavior: "smooth", block: "start" });
      });

      resetV2Btn.addEventListener("click", () => {
        v2Input.value = currentV1;
        updateV2Counter();
      });

      submitV2Btn.addEventListener("click", () => {
        const v2Text = v2Input.value.trim();
        if (countWords(v2Text) < 15) return;

        const ch = CHALLENGES[selectedTrack][currentIdx];
        const v1Scores = scoreAnswer(currentV1, ch, activeProbes, null);
        const v2Scores = scoreAnswer(v2Text, ch, activeProbes, currentV1);

        if (v2Text === currentV1) {
          v2Scores.clarity.score = v1Scores.clarity.score;
          v2Scores.evidence.score = v1Scores.evidence.score;
          v2Scores.originality.score = v1Scores.originality.score;
          v2Scores.overall = v1Scores.overall;
          v2Scores.clarity.explanation = "Same text as your first draft—try editing or adding a few lines to improve clarity.";
          v2Scores.evidence.explanation = "Same text as your first draft—the two follow-up questions weren't addressed yet.";
        }

        showResults(v1Scores, v2Scores);

        if (!savedThisAttempt) {
          const history = loadHistory();
          history.push({
            id: `${ch.id}-${Date.now()}`,
            date: new Date().toISOString(),
            track: selectedTrack,
            challengeId: ch.id,
            title: ch.title,
            tag: ch.tag,
            probes: activeProbes.map((p) => p.question),
            v1Text: currentV1,
            v2Text: v2Text,
            v1: v1Scores,
            v2: v2Scores
          });
          saveHistory(history);
          savedThisAttempt = true;
        }

        step2Section.classList.add("hidden");
        step3Section.classList.remove("hidden");
        setStep(3);
        step3Section.scrollIntoView({ behavior: "smooth", block: "start" });
      });

      function diffText(a, b) {
        const d = round1(b - a);
        if (d > 0) return `+${d.toFixed(1)}`;
        return d.toFixed(1);
      }

      function showResults(v1, v2) {
        v1AvgOut.textContent = `${v1.overall.toFixed(1)} / 10`;
        v2AvgOut.textContent = `${v2.overall.toFixed(1)} / 10`;
        const gain = round1(v2.overall - v1.overall);
        deltaOut.textContent = diffText(v1.overall, v2.overall);
        deltaOut.className = "stat-val " + (gain > 0 ? "gain-pos" : "gain-flat");

        const items = [
          { key: "clarity", title: "Clarity" },
          { key: "evidence", title: "Evidence" },
          { key: "originality", title: "Originality" }
        ];

        rubricOut.innerHTML = items
          .map((item) => {
            const s1 = v1[item.key];
            const s2 = v2[item.key];
            const diff = diffText(s1.score, s2.score);
            const diffClass = s2.score > s1.score ? "gain-pos" : "gain-flat";

            return `
              <div class="rubric-item">
                <div class="rubric-top">
                  <h3>${item.title}</h3>
                  <div class="score-pair">
                    <span class="chip">V1: ${s1.score.toFixed(1)}</span>
                    <span>→</span>
                    <span class="chip v2">V2: ${s2.score.toFixed(1)}</span>
                    <span class="${diffClass}" style="font-size:0.82rem;">(${diff})</span>
                  </div>
                </div>
                <div class="explain-grid">
                  <div class="explain-card">
                    <strong>First Draft (V1)</strong>
                    ${escapeHtml(s1.explanation)}
                  </div>
                  <div class="explain-card">
                    <strong>Revised (V2)</strong>
                    ${escapeHtml(s2.explanation)}
                  </div>
                </div>
              </div>
            `;
          })
          .join("");
      }

      nextChallengeBtn.addEventListener("click", () => {
        loadChallenge(currentIdx + 1);
        window.scrollTo({ top: 0, behavior: "smooth" });
      });

      openDashboardBtn.addEventListener("click", () => showTab("dashboard"));

      // Dashboard Rendering
      function renderDashboard() {
        const history = loadHistory();
        const dashCount = document.getElementById("dashCount");
        const dashAvgV2 = document.getElementById("dashAvgV2");
        const dashAvgGain = document.getElementById("dashAvgGain");
        const chartBox = document.getElementById("chartBox");
        const skillBarsBox = document.getElementById("skillBarsBox");
        const historyListBox = document.getElementById("historyListBox");

        dashCount.textContent = history.length;

        if (history.length === 0) {
          dashAvgV2.textContent = "—";
          dashAvgGain.textContent = "—";
          chartBox.innerHTML = `<div class="empty-msg">Finish one challenge to see your score chart here.</div>`;
          skillBarsBox.innerHTML = `<div class="empty-msg">No scores yet.</div>`;
          historyListBox.innerHTML = `<div class="empty-msg">Your past answers and feedback will appear here.</div>`;
          return;
        }

        const avgV2 = history.reduce((s, h) => s + h.v2.overall, 0) / history.length;
        const avgGain = history.reduce((s, h) => s + (h.v2.overall - h.v1.overall), 0) / history.length;

        dashAvgV2.textContent = `${avgV2.toFixed(1)}/10`;
        dashAvgGain.textContent = `${avgGain >= 0 ? "+" : ""}${avgGain.toFixed(1)}`;

        const avgClarity = history.reduce((s, h) => s + h.v2.clarity.score, 0) / history.length;
        const avgEvidence = history.reduce((s, h) => s + h.v2.evidence.score, 0) / history.length;
        const avgOriginality = history.reduce((s, h) => s + h.v2.originality.score, 0) / history.length;

        const skills = [
          { name: "Clarity", val: avgClarity, color: "#2563eb" },
          { name: "Evidence", val: avgEvidence, color: "#0f766e" },
          { name: "Originality", val: avgOriginality, color: "#7c3aed" }
        ];

        skillBarsBox.innerHTML = skills
          .map(
            (sk) => `
            <div>
              <div class="skill-top">
                <span>${sk.name}</span>
                <span>${sk.val.toFixed(1)} / 10</span>
              </div>
              <div class="track">
                <div class="fill" style="width:${(sk.val / 10) * 100}%; background:${sk.color};"></div>
              </div>
            </div>
          `
          )
          .join("");

        drawChart(history, chartBox);

        const recentFirst = [...history].reverse();
        historyListBox.innerHTML = recentFirst
          .map((item, idx) => {
            const dStr = new Date(item.date).toLocaleDateString(undefined, {
              month: "short",
              day: "numeric"
            });
            const diff = diffText(item.v1.overall, item.v2.overall);
            const trackBadge = item.track === "student" ? "Student" : "Professional";

            return `
              <div class="history-card">
                <button class="history-btn" type="button" data-idx="${idx}">
                  <div>
                    <div style="font-weight:700;">${escapeHtml(item.title)}</div>
                    <div style="font-size:0.78rem; color:var(--muted); margin-top:2px;">
                      ${trackBadge} · ${escapeHtml(item.tag)} · ${dStr}
                    </div>
                  </div>
                  <div class="score-pair">
                    <span class="chip">V1: ${item.v1.overall.toFixed(1)}</span>
                    <span class="chip v2">V2: ${item.v2.overall.toFixed(1)}</span>
                    <span class="${item.v2.overall > item.v1.overall ? "gain-pos" : "gain-flat"}" style="font-size:0.8rem;">(${diff})</span>
                  </div>
                </button>
                <div class="history-body hidden" id="histBody-${idx}">
                  <div>
                    <strong>First Draft (V1):</strong>
                    <div class="draft-box" style="margin-top:4px;">${escapeHtml(item.v1Text)}</div>
                  </div>
                  <div>
                    <strong>Two Questions Asked:</strong>
                    <ul style="margin:5px 0 0 18px; padding:0;">
                      ${item.probes.map((q) => `<li style="margin-bottom:4px;">${escapeHtml(q)}</li>`).join("")}
                    </ul>
                  </div>
                  <div>
                    <strong>Revised Answer (V2):</strong>
                    <div class="draft-box" style="margin-top:4px; color:var(--text);">${escapeHtml(item.v2Text)}</div>
                  </div>
                  <div class="explain-grid">
                    <div class="explain-card">
                      <strong>Clarity (${item.v1.clarity.score.toFixed(1)} → ${item.v2.clarity.score.toFixed(1)})</strong>
                      ${escapeHtml(item.v2.clarity.explanation)}
                    </div>
                    <div class="explain-card">
                      <strong>Evidence (${item.v1.evidence.score.toFixed(1)} → ${item.v2.evidence.score.toFixed(1)})</strong>
                      ${escapeHtml(item.v2.evidence.explanation)}
                    </div>
                  </div>
                  <div class="explain-card">
                    <strong>Originality (${item.v1.originality.score.toFixed(1)} → ${item.v2.originality.score.toFixed(1)})</strong>
                    ${escapeHtml(item.v2.originality.explanation)}
                  </div>
                </div>
              </div>
            `;
          })
          .join("");

        historyListBox.querySelectorAll(".history-btn").forEach((btn) => {
          btn.addEventListener("click", () => {
            document.getElementById(`histBody-${btn.dataset.idx}`).classList.toggle("hidden");
          });
        });
      }

      function drawChart(history, container) {
        const recent = history.slice(-10);
        const w = Math.max(360, recent.length * 52 + 54);
        const h = 175;
        const padL = 32;
        const padR = 16;
        const padT = 16;
        const padB = 28;
        const plotW = w - padL - padR;
        const plotH = h - padT - padB;

        const xAt = (i) =>
          recent.length === 1 ? padL + plotW / 2 : padL + (i / (recent.length - 1)) * plotW;
        const yAt = (val) => padT + plotH - (val / 10) * plotH;

        const v1Line = recent.map((item, i) => `${xAt(i)},${yAt(item.v1.overall)}`).join(" ");
        const v2Line = recent.map((item, i) => `${xAt(i)},${yAt(item.v2.overall)}`).join(" ");

        const grid = [0, 2, 5, 8, 10]
          .map((n) => {
            const y = yAt(n);
            return `
              <line x1="${padL}" y1="${y}" x2="${w - padR}" y2="${y}" stroke="#e5eaf2" stroke-width="1" />
              <text x="${padL - 7}" y="${y + 4}" text-anchor="end" font-size="11" fill="#64748b">${n}</text>
            `;
          })
          .join("");

        const dots = recent
          .map((item, i) => {
            const x = xAt(i);
            const y1 = yAt(item.v1.overall);
            const y2 = yAt(item.v2.overall);
            return `
              <line x1="${x}" y1="${y1}" x2="${x}" y2="${y2}" stroke="#cbd5e1" stroke-width="1.5" />
              <circle cx="${x}" cy="${y1}" r="4" fill="#94a3b8" />
              <circle cx="${x}" cy="${y2}" r="5" fill="#2563eb" />
              <text x="${x}" y="${h - 8}" text-anchor="middle" font-size="11" fill="#64748b">#${history.length - recent.length + i + 1}</text>
            `;
          })
          .join("");

        container.innerHTML = `
          <svg viewBox="0 0 ${w} ${h}" width="100%" height="${h}" style="min-width:300px;" role="img" aria-label="Score chart comparing first draft and revised answers">
            ${grid}
            ${
              recent.length > 1
                ? `<polyline fill="none" stroke="#94a3b8" stroke-width="2" stroke-dasharray="5,4" points="${v1Line}" />
                   <polyline fill="none" stroke="#2563eb" stroke-width="2.5" points="${v2Line}" />`
                : ""
            }
            ${dots}
          </svg>
        `;
      }

      document.getElementById("clearDataBtn").addEventListener("click", () => {
        if (confirm("Clear your saved progress? This cannot be undone.")) {
          localStorage.removeItem(STORAGE_KEY);
          renderDashboard();
        }
      });
    })();
  </script>
</body>
</html>
