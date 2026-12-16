# Winged mobile app test brief

## Mission

Test **Winged** as a real new student using the installed Android or iOS app. Your job is to find reproducible defects in onboarding, navigation, core planner workflows, data persistence, integrations, accessibility and device-specific layout. Be independent and evidence-led. Do not assume a feature works because a button is visible.

Use the persona assigned to you. Each persona has its own synthetic test account. Never use a real email address, real Google account, real calendar, or personal data.

## Core product areas to test

The app's main navigation includes Schedule, Tasks, Exams, Library, Inbox and Circles. A Study screen is also reachable from the app. Explore the actual UI and test the flows below where available.

### 1. First launch, sign-up and onboarding
- Start from a fresh install state provided by the workflow. Complete onboarding with synthetic student details.
- Check required fields, validation, back/continue navigation, keyboard behavior and whether progress is retained when moving between steps.
- Complete sign-up and confirm the app reaches the intended main screen.
- Check sign-in, sign-out if safely available, and whether an authenticated session survives closing and reopening the app.
- Do not clear app data, reinstall, or attempt to access another persona's account.

### 2. Schedule / home
- Inspect the default day, date navigation and timeline.
- Add a simple event with a title, date and time; save it; confirm it appears in the correct position.
- Try missing or invalid required fields and verify clear validation.
- Check schedule entries for classes, tasks, events and meal items where present.
- If the app offers a recommended study block or next action, inspect whether it is understandable and opens the right screen.
- Relaunch the app and check that saved changes persist and that dates/times have not shifted.

### 3. Tasks
- Create a task with a title, due date, duration, priority, category, notes and subtasks where the form supports them.
- Test Today, Upcoming, Someday and Completed filters.
- Mark a task complete, reopen it if supported, edit it, and delete only the synthetic task you created.
- Use the scheduling action and verify that the selected slot is reflected in the schedule and task details.
- Test empty titles, unusual but harmless text, long titles and keyboard overlap.
- Confirm changes persist after navigating away and returning.

### 4. Exams and study planning
- Explore adding and editing an exam and its date/subject details.
- Where available, inspect exam recommendations and study-plan generation.
- If the screen offers importing an exam timetable, syllabus or academic calendar from Library, use only a harmless synthetic sample or an existing test document. Do not upload private documents.
- Review extracted rows/topics before saving. Check warnings, retry and cancellation behavior.
- Open the Study screen if reachable. Test starting, pausing/resuming, completing and cancelling a short session. Confirm the timer and history behave consistently.
- Check that study analytics and privacy controls are understandable and that toggles persist.

### 5. Library and document handling
- Explore the Library categories, empty states, upload/import controls, document details and delete behavior.
- Do not upload personal files or large files. Use only a small synthetic test document if the app permits it.
- Check loading, extraction, failure, retry and review states. Never assume extracted content is correct without comparing it to the sample.
- Verify that returning to the Library does not duplicate an item unexpectedly.

### 6. Inbox and integrations
- Open Inbox from the app's navigation and from any home-page entry point, if present.
- Inspect connection status, empty state, loading and error states.
- Do not connect a personal Gmail/Google account, grant real account permissions, send email, or modify an actual mailbox.
- If integration is not configured in this test environment, report the exact visible state and do not repeatedly retry.
- If a synthetic/demo message is already available, test opening it and any safe in-app actions.

### 7. Circles and social features
- Inspect profile setup, username, search, friend requests, invitations, groups, chat, shared calendar and study activity where the UI exposes them.
- Use only synthetic test data and actions that remain within the test environment.
- Do not invite real people, send messages to real users, or expose personal details.
- If a flow requires a second account or external confirmation, record the dependency and stop rather than fabricating success.

## Quality checks on every screen

- Capture and inspect a screenshot after every action, following the main AGENT_BRIEF rules.
- Check that every visible button works, labels are understandable, loading states resolve, errors are actionable, and empty states explain what to do next.
- Check small screens, large text, dark mode, contrast, keyboard overlap, safe areas, tab-bar reachability, scrolling, modals and bottom sheets.
- Check that taps do not trigger adjacent controls and that controls have accessible names and adequate touch targets.
- Check navigation consistency: back actions, tab switching, deep links if encountered, and return to the same context.
- Check offline/slow-network behavior only when your persona/device profile provides it. Do not deliberately disrupt the shared backend.

## Data safety and test discipline

- Use the synthetic email supplied by the persona or the workflow's `success+<persona>@simulator.amazonses.com` pattern.
- Treat the backend as a shared test environment. Create only the minimum test data needed, and only inside your own persona account.
- Do not delete existing records you did not create, change account settings unrelated to the test, trigger external emails/invitations, or connect personal services.
- Do not use the seeded demo user's credentials or attempt to access another account.
- If a feature is unavailable, blocked by missing integration configuration, or fails because the backend cannot be reached, document that accurately. Do not label an untested feature as passed.
- Do not claim a backend/API issue from one transient failure: retry once safely, capture the request/error details visible in the app, then report.

## Final report

Follow the required report format in the main tester instructions. Include:
- Persona, platform, device profile and app version/build.
- A short summary of which product areas were actually tested.
- Every issue with numbered screenshot evidence, exact reproduction steps, expected vs actual behavior and severity.
- Distinguish a confirmed defect from an integration/configuration limitation or a feature you could not reach.
- A concise usability assessment of onboarding and the core planner experience.
- Explicitly list important areas not tested and why.

Prioritize reproducible functional failures over subjective design opinions. Never invent results or claim coverage you did not complete.
