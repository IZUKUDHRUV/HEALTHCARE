<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Healthcare Companion</title>
    <style>
        :root {
            --ink: #172033;
            --muted: #667085;
            --bg: #eef6f5;
            --panel: #ffffff;
            --line: #d7e3e2;
            --teal: #0f766e;
            --teal-dark: #0b5f59;
            --blue: #2563eb;
            --green: #16a34a;
            --amber: #d97706;
            --red: #dc2626;
            --shadow: 0 24px 70px rgba(15, 31, 50, 0.14);
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            font-family: Inter, "Segoe UI", Arial, sans-serif;
            color: var(--ink);
            background:
                radial-gradient(circle at top left, rgba(37, 99, 235, 0.16), transparent 34rem),
                linear-gradient(135deg, #f8fbff 0%, var(--bg) 48%, #edf7ee 100%);
        }

        main {
            width: min(1180px, calc(100% - 32px));
            margin: 0 auto;
            padding: 32px 0;
        }

        .app-shell {
            display: grid;
            grid-template-columns: 0.9fr 1.1fr;
            min-height: calc(100vh - 64px);
            overflow: hidden;
            background: rgba(255, 255, 255, 0.78);
            border: 1px solid rgba(255, 255, 255, 0.8);
            border-radius: 28px;
            box-shadow: var(--shadow);
            backdrop-filter: blur(18px);
        }

        .hero {
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 38px;
            color: #ffffff;
            background:
                linear-gradient(160deg, rgba(13, 78, 73, 0.92), rgba(18, 111, 104, 0.82)),
                url("https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=1200&q=80") center/cover;
        }

        .brand {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            font-weight: 800;
            letter-spacing: 0;
        }

        .brand-mark {
            display: grid;
            place-items: center;
            width: 42px;
            height: 42px;
            border-radius: 12px;
            background: rgba(255, 255, 255, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.34);
        }

        .hero-content {
            margin: 74px 0 36px;
        }

        h1 {
            max-width: 560px;
            margin: 0;
            font-size: clamp(2.2rem, 5vw, 4.6rem);
            line-height: 0.98;
            letter-spacing: 0;
        }

        .hero p {
            max-width: 520px;
            margin: 22px 0 0;
            font-size: 1.08rem;
            line-height: 1.7;
            color: rgba(255, 255, 255, 0.88);
        }

        .hero-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
        }

        .stat {
            min-height: 94px;
            padding: 16px;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.13);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        .stat strong {
            display: block;
            font-size: 1.45rem;
        }

        .stat span {
            display: block;
            margin-top: 6px;
            font-size: 0.82rem;
            color: rgba(255, 255, 255, 0.78);
        }

        .workspace {
            padding: 34px;
            background: linear-gradient(180deg, rgba(255, 255, 255, 0.96), rgba(248, 252, 251, 0.96));
        }

        .topbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 18px;
            margin-bottom: 26px;
        }

        .topbar h2 {
            margin: 0;
            font-size: 1.65rem;
            letter-spacing: 0;
        }

        .pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            white-space: nowrap;
            padding: 9px 12px;
            border-radius: 999px;
            color: var(--teal-dark);
            background: #def7f1;
            font-size: 0.86rem;
            font-weight: 800;
        }

        .pill-dot {
            width: 9px;
            height: 9px;
            border-radius: 50%;
            background: var(--green);
        }

        .health-form {
            display: grid;
            gap: 18px;
        }

        .field {
            display: grid;
            gap: 9px;
        }

        label {
            display: flex;
            justify-content: space-between;
            gap: 12px;
            font-size: 0.95rem;
            font-weight: 800;
        }

        label span {
            color: var(--muted);
            font-weight: 700;
        }

        .input-wrap {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 13px 15px;
            border: 1px solid var(--line);
            border-radius: 8px;
            background: #ffffff;
            transition: border-color 0.2s, box-shadow 0.2s, transform 0.2s;
        }

        .input-wrap:focus-within {
            border-color: rgba(15, 118, 110, 0.72);
            box-shadow: 0 0 0 4px rgba(15, 118, 110, 0.12);
            transform: translateY(-1px);
        }

        .icon {
            flex: 0 0 auto;
            display: grid;
            place-items: center;
            width: 38px;
            height: 38px;
            border-radius: 8px;
            color: var(--teal);
            background: #e8f8f4;
            font-size: 1.15rem;
        }

        input {
            width: 100%;
            min-width: 0;
            border: 0;
            outline: 0;
            color: var(--ink);
            background: transparent;
            font-size: 1.04rem;
            font-weight: 700;
        }

        input::placeholder {
            color: #98a2b3;
            font-weight: 600;
        }

        .actions {
            display: grid;
            grid-template-columns: 1fr auto;
            gap: 12px;
            margin-top: 4px;
        }

        button {
            min-height: 52px;
            border: 0;
            border-radius: 8px;
            cursor: pointer;
            font: inherit;
            font-weight: 900;
            transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
        }

        .primary-btn {
            color: #ffffff;
            background: linear-gradient(135deg, var(--teal), var(--blue));
            box-shadow: 0 16px 32px rgba(15, 118, 110, 0.2);
        }

        .primary-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 20px 38px rgba(15, 118, 110, 0.26);
        }

        .ghost-btn {
            width: 52px;
            color: var(--teal);
            background: #e7f6f3;
        }

        .ghost-btn:hover {
            background: #d8f0ec;
        }

        .notice {
            margin: 20px 0 0;
            padding: 14px 16px;
            border: 1px solid #dbe7f2;
            border-radius: 8px;
            color: #475467;
            background: #f7fbff;
            font-size: 0.9rem;
            line-height: 1.55;
        }

        .report {
            display: none;
            margin-top: 24px;
            padding-top: 22px;
            border-top: 1px solid var(--line);
        }

        .report.active {
            display: block;
            animation: reveal 0.32s ease-out;
        }

        @keyframes reveal {
            from {
                opacity: 0;
                transform: translateY(12px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .score-card {
            display: grid;
            grid-template-columns: auto 1fr;
            gap: 18px;
            align-items: center;
            padding: 20px;
            border-radius: 8px;
            color: #ffffff;
            background: linear-gradient(135deg, #0f766e, #2563eb);
        }

        .score-ring {
            --score: 0deg;
            display: grid;
            place-items: center;
            width: 112px;
            aspect-ratio: 1;
            border-radius: 50%;
            background: conic-gradient(#ffffff var(--score), rgba(255,255,255,0.2) 0);
        }

        .score-ring span {
            display: grid;
            place-items: center;
            width: 82px;
            aspect-ratio: 1;
            border-radius: 50%;
            background: rgba(10, 66, 64, 0.94);
            font-size: 1.6rem;
            font-weight: 900;
        }

        .score-card h3 {
            margin: 0 0 7px;
            font-size: 1.35rem;
        }

        .score-card p {
            margin: 0;
            color: rgba(255, 255, 255, 0.84);
            line-height: 1.55;
        }

        .report-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-top: 14px;
        }

        .report-section {
            min-height: 156px;
            padding: 16px;
            border: 1px solid var(--line);
            border-radius: 8px;
            background: #ffffff;
        }

        .section-top {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            margin-bottom: 12px;
        }

        .report-section h3 {
            margin: 0;
            font-size: 1rem;
        }

        .tag {
            padding: 5px 8px;
            border-radius: 999px;
            font-size: 0.72rem;
            font-weight: 900;
        }

        .tag.good {
            color: #087443;
            background: #dcfae6;
        }

        .tag.watch {
            color: #92400e;
            background: #fef3c7;
        }

        .tag.risk {
            color: #b42318;
            background: #fee4e2;
        }

        .report-section p {
            margin: 0;
            color: #526070;
            font-size: 0.93rem;
            line-height: 1.55;
        }

        .error {
            display: none;
            margin: 14px 0 0;
            color: #b42318;
            font-size: 0.9rem;
            font-weight: 800;
        }

        .error.active {
            display: block;
        }

        @media (max-width: 900px) {
            main {
                width: min(720px, calc(100% - 24px));
                padding: 12px 0;
            }

            .app-shell {
                grid-template-columns: 1fr;
                min-height: 0;
                border-radius: 18px;
            }

            .hero,
            .workspace {
                padding: 24px;
            }

            .hero-content {
                margin: 44px 0 28px;
            }

            .report-grid,
            .hero-stats {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 560px) {
            body {
                background: #f4faf9;
            }

            .topbar,
            .score-card,
            .actions {
                grid-template-columns: 1fr;
            }

            .topbar {
                align-items: flex-start;
            }

            .pill {
                white-space: normal;
            }

            .ghost-btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <main>
        <section class="app-shell" aria-label="AI Healthcare Companion">
            <aside class="hero">
                <div class="brand" aria-label="AI Healthcare Companion">
                    <span class="brand-mark" aria-hidden="true">+</span>
                    CareMind AI
                </div>

                <div class="hero-content">
                    <h1>Emotion-Aware AI Healthcare Companion</h1>
                    <p>Check your daily stress, sleep, and activity balance in a calm dashboard that turns simple inputs into personalized wellness guidance.</p>
                </div>

                <div class="hero-stats" aria-label="Companion focus areas">
                    <div class="stat">
                        <strong>3</strong>
                        <span>Daily health signals reviewed</span>
                    </div>
                    <div class="stat">
                        <strong>100</strong>
                        <span>Wellness score baseline</span>
                    </div>
                    <div class="stat">
                        <strong>1 min</strong>
                        <span>Fast personal check-in</span>
                    </div>
                </div>
            </aside>

            <section class="workspace">
                <div class="topbar">
                    <div>
                        <h2>Daily Health Check</h2>
                    </div>
                    <div class="pill"><span class="pill-dot" aria-hidden="true"></span> Private browser-only report</div>
                </div>

                <form class="health-form" id="healthForm">
                    <div class="field">
                        <label for="stress">Stress Level <span>1 low - 10 high</span></label>
                        <div class="input-wrap">
                            <span class="icon" aria-hidden="true">!</span>
                            <input type="number" id="stress" min="1" max="10" required placeholder="Example: 5">
                        </div>
                    </div>

                    <div class="field">
                        <label for="sleep">Sleep Hours <span>per day</span></label>
                        <div class="input-wrap">
                            <span class="icon" aria-hidden="true">Zz</span>
                            <input type="number" id="sleep" min="0" max="24" step="0.5" required placeholder="Example: 7.5">
                        </div>
                    </div>

                    <div class="field">
                        <label for="activity">Physical Activity <span>hours per day</span></label>
                        <div class="input-wrap">
                            <span class="icon" aria-hidden="true">Run</span>
                            <input type="number" id="activity" min="0" max="24" step="0.5" required placeholder="Example: 1.5">
                        </div>
                    </div>

                    <div class="actions">
                        <button class="primary-btn" type="submit">Generate Health Report</button>
                        <button class="ghost-btn" type="button" id="resetBtn" title="Reset form" aria-label="Reset form">↻</button>
                    </div>
                </form>

                <p class="error" id="errorMessage">Please enter stress from 1-10 and sleep/activity from 0-24 hours.</p>

                <p class="notice">This is a simple wellness companion for awareness and habit tracking. It is not a medical diagnosis or a replacement for professional care.</p>

                <div class="report" id="report" aria-live="polite"></div>
            </section>
        </section>
    </main>

    <script>
        const form = document.getElementById("healthForm");
        const report = document.getElementById("report");
        const resetBtn = document.getElementById("resetBtn");
        const errorMessage = document.getElementById("errorMessage");

        const clamp = (value, min, max) => Math.min(Math.max(value, min), max);

        function analyzeInputs(stress, sleep, activity) {
            let score = 100;
            const sections = [];

            if (stress >= 8) {
                score -= 30;
                sections.push({
                    title: "High Stress",
                    tag: "Risk",
                    level: "risk",
                    text: "Add short breathing breaks, reduce multitasking, and consider talking to someone you trust today."
                });
            } else if (stress >= 5) {
                score -= 15;
                sections.push({
                    title: "Moderate Stress",
                    tag: "Watch",
                    level: "watch",
                    text: "Try a reset routine: stretch, hydrate, step away from screens, or practice slow breathing."
                });
            } else {
                sections.push({
                    title: "Low Stress",
                    tag: "Good",
                    level: "good",
                    text: "Your stress level looks steady. Keep protecting the habits that help you feel balanced."
                });
            }

            if (sleep < 6) {
                score -= 20;
                sections.push({
                    title: "Insufficient Sleep",
                    tag: "Risk",
                    level: "risk",
                    text: "Aim for 7-8 hours when possible and keep a consistent wind-down time."
                });
            } else if (sleep < 7) {
                score -= 8;
                sections.push({
                    title: "Almost Rested",
                    tag: "Watch",
                    level: "watch",
                    text: "You are close to the recommended range. A little extra rest could improve recovery."
                });
            } else {
                sections.push({
                    title: "Good Sleep",
                    tag: "Good",
                    level: "good",
                    text: "You are giving your body meaningful recovery time. Keep that rhythm going."
                });
            }

            if (activity < 1) {
                score -= 20;
                sections.push({
                    title: "Low Activity",
                    tag: "Watch",
                    level: "watch",
                    text: "Start small with a walk, mobility work, or light exercise to build consistency."
                });
            } else {
                sections.push({
                    title: "Active Day",
                    tag: "Good",
                    level: "good",
                    text: "Great job staying physically active. Movement is supporting your overall wellness."
                });
            }

            score = clamp(score, 0, 100);

            let condition = "Needs Improvement";
            let message = "Your report shows a few areas that deserve attention today.";

            if (score >= 80) {
                condition = "Excellent";
                message = "Your core daily signals look strong. Keep the routine gentle and consistent.";
            } else if (score >= 60) {
                condition = "Good";
                message = "You are doing well, with one or two habits that could use a small adjustment.";
            }

            return { score, condition, message, sections };
        }

        function renderReport(result) {
            const degrees = Math.round((result.score / 100) * 360);
            const cards = result.sections.map((section) => `
                <article class="report-section">
                    <div class="section-top">
                        <h3>${section.title}</h3>
                        <span class="tag ${section.level}">${section.tag}</span>
                    </div>
                    <p>${section.text}</p>
                </article>
            `).join("");

            report.innerHTML = `
                <section class="score-card">
                    <div class="score-ring" style="--score: ${degrees}deg">
                        <span>${result.score}</span>
                    </div>
                    <div>
                        <h3>${result.condition}</h3>
                        <p>${result.message}</p>
                    </div>
                </section>
                <div class="report-grid">${cards}</div>
            `;
            report.classList.add("active");
        }

        form.addEventListener("submit", (event) => {
            event.preventDefault();

            const stress = Number(document.getElementById("stress").value);
            const sleep = Number(document.getElementById("sleep").value);
            const activity = Number(document.getElementById("activity").value);

            const valid = Number.isFinite(stress)
                && Number.isFinite(sleep)
                && Number.isFinite(activity)
                && stress >= 1
                && stress <= 10
                && sleep >= 0
                && sleep <= 24
                && activity >= 0
                && activity <= 24;

            errorMessage.classList.toggle("active", !valid);

            if (!valid) {
                report.classList.remove("active");
                return;
            }

            renderReport(analyzeInputs(stress, sleep, activity));
        });

        resetBtn.addEventListener("click", () => {
            form.reset();
            report.classList.remove("active");
            report.innerHTML = "";
            errorMessage.classList.remove("active");
        });
    </script>
</body>
</html>
