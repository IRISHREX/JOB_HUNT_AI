# SKILLS.md — Continuous-Improvement Playbook (Sohel Islam Job Hunt)

> Living engineering playbook updated **every daily run**. Read this **before** starting applications so we never repeat old mistakes and get faster, cleaner, and higher-signal every day.

---

## 1. Core Automation Playbook (Verified Patterns)

### Browser & Auth Setup (Windows Local Chrome)
- Always check `http://127.0.0.1:9222/json/version` first.
- Launch command (dedicated persistent profile outside the Git repo — preserves Bayt, Naukri, Google cookies):
  ```powershell
  & "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --remote-debugging-address=127.0.0.1 --user-data-dir="$env:LOCALAPPDATA\Google\Chrome\JobHuntProfile"
  ```
- Note: Modern Chrome blocks `--remote-debugging-port` on the default `User Data` dir — **always** use `JobHuntProfile`.
- Note: For **unauthenticated discovery** (scanning public ATS boards), `chromium.launch({ executablePath, headless: true })` is faster and won't disturb the user's visible tabs. Use `connectOverCDP('http://127.0.0.1:9222')` for signed-in portals (`naukri.com`, `bayt.com`, `naukrigulf.com`).

### Portal-Specific Selectors & Traps Learned
1. **Ashby (`jobs.ashbyhq.com`)**
   - **UUID ID trap:** IDs starting with a digit (e.g., `27ce31e6-...`) fail in `#27ce31e6-...`. Always use `[id="27ce31e6-..."]` or look up by `<label for="...">`.
   - **Location autocomplete trap:** Typing `Hyderabad` shows **`Hyderabad, Sindh, Pakistan`** first! Always type **`Kolkata, India`** or **`West Bengal, India`** and click `.ashby-application-form-input-autocomplete-popup-result` matching `/India/i`.
   - **Proof of submission:** Listen to `response` for `ApiSubmitSingleApplicationFormAction` / `ApiSubmitMultipleFormsAction` containing **`"FormSubmitSuccess"`** (do NOT rely solely on a short fixed timeout — wait 12–18s or poll for `"Success"`).
   - **Upload settle time:** Wait **2–3 seconds** after `setInputFiles` so Ashby finishes `ApiSetFormValueToFile` before submitting.
   - **Number fields:** Always fill plain digits (`3202`), never `"$3,202/month"`, and send `Tab` to blur.

2. **Workable (`apply.workable.com`)**
   - **CRITICAL Radio Bug Lesson (CoverGo Day 1):** Never auto-answer YES/NO radios by loose substring checks (matching `"sponsorship"` answered `NO` to *"legally permitted to work ... without sponsorship?"*!). Always match the **full exact question phrase** before clicking.
   - **File input selector:** Some Workable forms don't mark the resume `<input type="file">` with `required` (e.g., AJAIA). Use `page.locator('input[type="file"]').last()` when only 1–2 file inputs exist (verify photo vs resume).
   - **Proof of submission:** Wait via `waitForFunction(() => /thank you|submitted/i.test(document.body.innerText), { timeout: 25000 })` and verify URL ends with **`?success`**.
   - **Wrapper trap (`jobs.workable.com/view/...`):** Avoid grabbing footer links containing `apply.workable.com` (that caught `gdpr_policy`). Match `/covergo\/j\//` or click the real Apply button.

3. **Lever (`jobs.lever.co`)**
   - Frequently triggers **visible hCaptcha/reCAPTCHA** on Submit. Pre-fill all fields + upload PDF + answer custom screening radios truthfully, then **leave the tab open** in `JobHuntProfile` Chrome for Sohel to solve CAPTCHA & click Submit.
   - **Proof of submission:** URL transitions to **`/thanks`** with text **`"Application submitted!"`**.

4. **Naukri.com (`naukri.com`)**
   - Search with `?wfhType=2&experience=5` for **Remote** India listings.
   - 3 outcomes when clicking `Apply`:
     1. **Internal 1-click apply** → redirects to `myapply/saveApply?...` with `"Applied to ..."` (**Confirmed `Applied`**).
     2. **Screening chatbot drawer** → leave tab open with drawer triggered for Sohel to answer custom CTC/skill questions cleanly.
     3. **`"Apply on company site"`** → **ALLOWED!** Follow redirect (capture new tab via `context.waitForEvent('page')`) and apply directly on the employer's ATS (often Workable/Ashby — yielded **Delta Exchange** & **AJAIA** on Day 2!).

5. **Bayt.com (`bayt.com`)**
   - **Strict filter trap:** `?filters[remote_working_type][]=2` hides valid remote jobs! Search slug URLs instead (e.g., `/en/international/jobs/remote-application-security-jobs/`, `/remote-devsecops-jobs/`, `/remote-security-engineer-jobs/`, `/remote-cloud-security-jobs/`) and filter cards by `/remote|work from home|wfh/i`.
   - `"Apply on company site"` opens an interstitial with `<a href="">Skip CV download and apply</a>` (no `href` attribute, so `getByRole('link')` times out — use `page.locator('a', { hasText: /Skip CV download and apply/i })`).
   - Follow that link straight to the real employer ATS (yielded **Duncan & Ross** on `careers-page.com` and **Insider One** on `jobs.lever.co`!).

6. **Naukrigulf.com (`naukrigulf.com`)**
   - High density of **Dubai / Abu Dhabi / Riyadh** AppSec/DevSecOps roles (`Capital.com`, `Dicetek`, `Deepsource`, `Ninja`). Note most listings default to On-site/Hybrid unless explicitly marked Remote — always check & flag work mode honestly.

7. **Greenhouse (`job-boards.greenhouse.io`)**
   - Almost always includes reCAPTCHA/hCaptcha (`hasCaptcha: true`). Pre-fill fields accurately and hand off to Sohel to solve CAPTCHA + submit.

---

## 2. Quality & Targeting Filters (Non-Negotiable)

- **Strictly NO Sales roles:** Regex exclude `\b(sales|account executive|pre-?sales|bdr|sdr|business development|marketing|growth|commercial)\b`.
- **Strong Resume Alignment:** Prioritize AppSec, DevSecOps, Product Security, Cloud Security, Vulnerability Remediation, Release-Gate Compliance, AI Security Checks, HashiCorp Vault / Achilles migrations, Spring Security, AWS (`EC2`/`IAM`/`S3`/`ECS`), Splunk, GitLab CI/CD, Java/Spring Boot/Node.js/Python.
- **No fabricated answers:** CompTIA Security+ = **In Progress**; Arabic = **Learning / Basic**; ISO 27001 / GDPR / KVKK = **No** (unless Sohel updates resume); US/KSA/UAE work auth = **No** (remote from India doesn't need visa); India work auth = **Yes**.
- **Recruiter Email Outreach:** On **every** job page & career site, scan DOM text + `mailto:` links for hiring/recruiter emails (`[\w.-]+@[\w.-]+\.\w+`, excluding `noreply`/`privacy`/`support`/`gdpr`/`accessibility`). Email them a concise, tailored note **even after applying on the ATS**.
- **Daily Mail Check:** Check `sohelislambackup@gmail.com` daily after applying (via Gmail plugin once connected) for confirmations, recruiter replies, assessments, and bounces.
- **No LinkedIn • Ignore Wellfound** (unless user asks).

---

## 3. Daily Self-Improvement Log

| Date | Key Lesson Learned | Improvement Applied |
|---|---|---|
| **2026-12-31 (Day 1)** | CoverGo radio bug clicked `NO` on work-auth due to naive keyword matching. | Replaced with exact question-phrase matching; never guess YES/NO. |
| **2026-12-31 (Day 1)** | Remote browser couldn't upload PDFs; local `JobHuntProfile` CDP solved logins + uploads cleanly. | Standardized `JobHuntProfile` CDP (`127.0.0.1:9222`) + Open-in-Browser login handoff. |
| **2027-01-01 (Day 2)** | Ashby autocomplete for `Hyderabad` picked `Hyderabad, Sindh, Pakistan`. | Always type `Kolkata, India` / `West Bengal, India` and verify `/India/i`. |
| **2027-01-01 (Day 2)** | Bayt `remote_working_type=2` hid valid remote roles; Naukri external redirects hid direct Workable ATS gems. | Broadened Bayt slug search + enabled following all external redirects (yielded Delta Exchange & AJAIA). |
| **2027-01-01 (Day 2)** | User corrected: no Sales Engineer roles; Arabic = Learning; must check Naukri/Bayt/Naukrigulf. | Added strict non-sales regex filter + mandatory portal checklist in `agent.md`. |
| **2027-01-02 (Day 3)** | Need recruiter email extraction + daily email check + structured learning loop. | Created `SKILLS.md`, added recruiter-email regex scanning & daily mail-check step to `agent.md`. |
| **2027-01-02 (Day 3)** | Cold global Ashby/Workable forms without `JobHuntProfile` CDP had higher required-field friction (`Phantom`, `Cape`, `Perplexity` take-home, `BETBY`, `Deblock`, `Sun King` react-select). Always filter out `g-recaptcha-response` textarea when iterating textareas. | Added `name !== 'g-recaptcha-response'` rule + prioritize signed-in `JobHuntProfile` (`naukri.com`, `bayt.com`, `naukrigulf.com` + external ATS redirects) first for highest daily conversion. |
| **2027-01-02 (Day 3)** | Running `JobHuntProfile` Naukri hunt + following external redirects yielded **5 instant confirms**, **4 pre-filled Lever/Greenhouse tabs**, and **4 real recruiter/HR emails** in under 4 minutes! | Always run `JobHuntProfile` Naukri keyword sweep (AppSec, DevSecOps, CloudSec, ProductSec, Vuln Mgmt, InfoSec, SOC) + regex email scan (`vgayakwad@firstam.com`, `Mishra.Neha@net2source.co.in`, `AskHR@vertexinc.com`, `hr@dominodatalab.com`). |
| **2027-01-02 (Day 3)** | User feedback: fill **ALL known fields** (age `29`, marital status `Married`, education, total/tech yrs). Gmail IS already signed in inside `JobHuntProfile` Chrome (`mail.google.com`)! | Added **Fill-Every-Field & Technology-Years Rule** to `agent.md` (same yrs as role for resume techs; ask Sohel for non-resume techs). Audited Gmail directly via CDP (`17` unique confirmation emails found, **0** for CoverGo confirming it never finished submitting). |
