# Sharmarke Gahayr

**Full-Stack Developer | Technology Entrepreneur**  
Hargeisa, Somaliland · gahayrsharmarke@gmail.com

---

### About Me

I am a software developer and technology entrepreneur based in Hargeisa, Somaliland, focused on building practical software systems, digital products, and technology-driven businesses that solve real operational and community challenges.

My engineering work spans full-stack web applications—architecting relational database schemas, custom authentication flows, and responsive interfaces with **React**, **Next.js**, **TypeScript**, and **SQL (PostgreSQL / Supabase)**—alongside native-integrated mobile applications built with **Flutter**, **Dart**, and **Android (Kotlin)** system services.

---

### Technical Skills

- **Core Stack:** React (18 & 19), Next.js 14 (App Router), JavaScript (ES6+), TypeScript, SQL (PostgreSQL / Supabase), MongoDB
- **Mobile & Native Systems:** Flutter, Dart 3, Native Android (Kotlin Foreground Services, UsageStatsManager, AccessibilityService)
- **Backend, Styling & Tooling:** Node.js, Express.js, Tailwind CSS, Vite, HTML5, CSS3, REST APIs, Git & GitHub Actions

---

### Featured Projects

#### 1. Hakame (Xakame) — Digital Wellbeing Application
*Repositories: `Hiigsade/Xakame` (Core App) · `Hiigsade/Xakame-policy` (Public Overview & Privacy Architecture)*

A local-first Android digital wellbeing and screen-time management application (`so.xakame.app`) engineered to help students and young professionals overcome compulsive social media usage and build intentional digital habits.
- **Technology Stack:** Flutter, Dart (`^3.10.7`), Native Android (Kotlin), Provider State Management, SharedPreferences, `fl_chart`, Android System APIs (`PACKAGE_USAGE_STATS`, `BIND_ACCESSIBILITY_SERVICE`, `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE_SPECIAL_USE`).
- **Key Verified Features:**
  - **Native App Interception Engine:** Integrates a custom Kotlin foreground service (`.BlockerService`) with Android's `UsageStatsManager` and `AccessibilityService` to detect restricted foreground package launches in real time without reading keystrokes or personal content.
  - **Mindful Friction & Focus Overlays:** Implements deliberate behavioral friction (`intercept_overlay.dart`, `friction_breath_overlay.dart`, `reality_check_screen.dart`) and strict Focus Mode sessions to turn automatic scrolling impulses into conscious decisions.
  - **100% On-Device Privacy & Analytics:** Processes and persists all screen-time metrics, 10-year time-cost projections, and daily limit rules locally on the device (`SharedPreferences`) with visual analytics powered by `fl_chart` and localized Af-Soomaali cultural reflections.
- **Current Status:** `v1.0.1+2` — Active in Google Play Console Closed Testing.

#### 2. Al-Siraaj Management System — Educational Operations Platform
*Repositories: `Hiigsade/siraaj` (Full-Stack Next.js + Supabase App) · `Hiigsade/simple-school-mngstm` (React Admin SPA Prototype)*

A full-stack educational management system developed for an institute director to replace manual paper records with real-time student admissions, daily shift attendance, and structured academic assessments.
- **Technology Stack:** Next.js 14 (App Router), React 18, TypeScript, SQL (PostgreSQL via Supabase), Tailwind CSS, Lucide Icons, Vercel.
- **Key Verified Features:**
  - **Relational SQL Database Architecture:** Built on four normalized PostgreSQL tables (`applications`, `students`, `attendance`, and `assessments`) tracking the complete student lifecycle from admission review through graduation.
  - **Role-Based Student & Teacher Portals:** Dedicated Next.js App Router views for teachers (`/teacher/dashboard`, `/teacher/students`, `/teacher/attendance`, `/teacher/assessments`) and students (`/student/dashboard`, `/student/grades`, `/student/profile`) authenticated via international phone validation and 4-digit PIN credentials (`/api/auth`).
  - **Multi-Shift Attendance & Weighted Grading:** Supports shift-based scheduling (`subax`, `casar`, `habeen`, `gaar`), custom halaqah grouping, daily roll-call enforcement (`UNIQUE(student_id, date, shift)`), and 100-point weighted oral exam grading (`Hifz` 0–50, `Tajweed` 0–30, `Voice` 0–20) with automated grade classification (`Mumtaaz` through `Daciif`).

#### 3. Hargeisa Business Hub 2030 (`Hiigsade/hargeisa-ideas`)
An interactive web platform curating actionable entrepreneurship concepts and local market opportunities in Hargeisa, built with semantic HTML5, modern dark-theme CSS3 custom properties, and vanilla JavaScript, deployed via GitHub Actions CI/CD.

---

### Current Focus & Interests

- **Practical Software Systems:** Designing full-stack management tools and operational platforms tailored for schools, institutes, and local businesses in emerging markets.
- **Human-Centered Digital Products:** Advancing **Xakame** toward public production release on Google Play to support healthier digital habits and focus among youth.
- **Business & Workflow Automation:** Building Node.js, Express, and AI-integrated messaging webhooks (WhatsApp Cloud API + LLM orchestration) for local commerce.

---

### Contact

- **Email:** gahayrsharmarke@gmail.com
- **Product Inquiries (Xakame):** xakame.app@gmail.com
- **Location:** Hargeisa, Somaliland
