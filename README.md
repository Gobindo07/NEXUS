# InteractUp Reimagined

NEXUS Round 1 entry by team corvus. A single static page: open `index.html` or deploy the folder to any static host.
InteractUp Reimagined: NEXUS Round 1 Submission
Team: corvus
Submission links
Live website	[https://glittery-quokka-939ddb.netlify.app/]
Source code	[https://github.com/Gobindo07/NEXUS]
Walkthrough video	[https://drive.google.com/file/d/1TrkL8ClCkEYP1C-25jCgdLXueD_RwBHU/view?usp=drive_link]
Google Drive folder	[https://drive.google.com/drive/folders/1v_lldC2SvgnEYm_ptbY6NFERhOSqQjiU?usp=sharing]
Concept
InteractUp offers many things to many people. The existing content is rich, but a first-time visitor has to work out where to begin. This redesign asks who the visitor is, then points them to a starting point. It also lets them try something (speaking) before joining.
Features
    • Audience switcher: headline, message and main action change for students, professionals, colleges, companies and founders. The choice is remembered.
    • 3D constellation: a draggable, tappable map of the 13 initiatives, drawn on a plain canvas.
    • Three-tap quiz: shortlists three initiatives using a transparent tag score.
    • 30-second Speak Booth: random topic, timer, live microphone level and playback. Audio is not uploaded.
    • Streak Arena: daily practice streak stored in the visitor's browser.
    • Filterable competitions and initiatives, and a live project track explorer.
    • Partnership brief builder for colleges and companies, with one-click copy.
    • Ctrl+K search, dark and light themes, scroll progress bar, FAQ.
Design decisions
    • Deep navy background with violet, pink and teal accents, echoing the existing Midnight Neon theme.
    • Large, short headlines and card layouts for quick scanning on phones.
    • Responsive layout, keyboard-accessible controls and support for reduced-motion settings.
    • Content is taken from the existing InteractUp website and the hackathon listing.
Development approach
A single index.html file with HTML, CSS and vanilla JavaScript. No framework, build step or external library, so it loads quickly and can be hosted on any static host. It was tested in headless Chromium at desktop (1280 px) and mobile (375 px) widths.
Current limits and next steps
    • Registration buttons lead to the official InteractUp website; individual form links can be added.
    • There is no backend. Streaks are per device; accounts and an admin panel for competitions would be the next step.
Tools and AI disclosure
Tool / technology	Use
Claude Sonnet 5.6 (Anthropic)	Generated the website code and design, drafted this document and ran the browser tests, from the hackathon brief and website text supplied by the team.
HTML5, CSS3, JavaScript	Website
Canvas API	3D constellation
MediaRecorder and Web Audio APIs	Speak Booth
localStorage	Streak and preferences
Python, Playwright, Chromium	Testing
python-docx	This document
[add hosting service]	Deployment
Deployment
