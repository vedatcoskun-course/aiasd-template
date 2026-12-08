# Week 10 Assignment: The UAT, and the Submission to the Store

## 1. Rules and grading

### 1.1 Rules

- **Use one unshared computer and one unshared GitHub account.** You must work in the lecture on a computer that is
  listed in your `student.json`, and after the lecture on the same computer. Lecture work that you do on a computer
  that is not listed in `student.json`, or under another person's Git identity, earns nothing for the lecture. If you
  arrive late and a significant part of the lecture work was already done before you arrived, your lecture work will
  earn 0 points.

- **From this week, your app is installed from your store.** The UAT, the submission and the defence use the app as
  your store delivers it. Expo Go or an APK was accepted only for the Week 9 beta test, and only when the store
  refused your test track for a reason that you cannot change.

- **List in every commit the work that it belongs to, and never 'force push'.** After the first line of the message,
  each commit must list the work that it belongs to, one line each, beginning with `- ` (§5.7). From this week, a
  commit without this list costs you the commit point of the week. A force push also costs you the commit point,
  whatever it changed.

- **You must make every commit yourself, from the terminal of your own computer.** An assistant may write code, but
  it must not commit or push for you. A commit made with a tool (by a coding agent, or on the GitHub website) costs
  you the commit point of the week. A commit made on a computer other than the computers in your `student.json` does
  not count (§5.7).

- **Open an issue before you move on to the Saturday work in the lecture.** If you finish the lecture work before
  the end of the lecture, you must first open an issue in your own repository that says you have finished it. Only
  after that may you start the Saturday work, so that I can tell your lecture work from your Saturday work.

- **Ask every question about your project in an issue.** So that every answer has a record that we can both find
  later, every question about your project must be asked in an issue in your own repository, and I will answer it
  there. In the lecture, too, write your question as an issue, and then tell me that you wrote it, so that I read it.
  A request about your project is valid only when you made it in an issue and I answered it there, even if I agreed
  to it in the lecture.

- **Fill in the AI log without any AI help. If an assistant helps you with the AI log in any way, your AI log earns
  0.** Do not use an assistant to write the log, to improve it, to translate it or to correct its language.

**Where an assistant helps this week, and where it cannot:**

From this week, the rule is the following. An assistant must not produce anything that reports what a real person
did or said: your testers, your users, the participants of your UAT, the people of your pitch, or the answers of
your store. It must not write your AI log either. It may help with everything else; you must check what it gives
you and write its help in your AI log. A decision, such as whether your users accepted a requirement, is always
yours: an assistant may help you word it, but it must not make it.

The UAT is the week of your users. What your users did and whether they accepted your product must come from them
and from you, not from an assistant.

**If an assistant writes a record of what a real person did or said, the item of that record will earn 0 points.**

| The work | The assistant |
|---|---|
| Fix a bug that the UAT found, and the code of the store build. | The assistant helps. You must check every change before you commit it. |
| Draw the deployment diagram. | The assistant helps. You must check that every node exists in your system. |
| Draft the description of your app for the store listing. | The assistant helps. You must decide the final text. |
| Draft the UAT scenarios from your acceptance criteria. | The assistant may propose a draft. You must choose and rewrite each scenario yourself, and write in your AI log what you took, what you changed and what you refused. |
| Run the UAT, and write `uat_runs.json` and `uat_participated.json`. | The assistant cannot help. |
| Write `uat_report_10.md`. | The results and the users' words come only from your runs, and the decision for each requirement is yours. The assistant may help you word your own sentences. |
| Make the screenshots of the store listing. | The assistant cannot help. They must be real screenshots of your app; an AI-generated picture of a screen is not allowed. |
| Fill in S5 in `week04/store.json`. | The assistant cannot help. |
| Write `ai_log_10.md`. | The assistant cannot help in any way. If an assistant helps you, your AI log earns 0. |

### 1.2 How your performance will be graded

Your performance in the lecture will be graded out of 5 points. I will read the last commit that you pushed by the
end of the lecture, and I will check the following:

- `week10/uat_scenarios.json` holds your UAT scenarios with their categories: exactly one `core`, at least one
  `account`, `chatbot` and `error`, and every functional `must` requirement checked by a scenario (§4.2). This item
  will earn you 2 points.
- A classmate ran the rehearsal of your UAT on your app, installed from your store: `UAT-01` and their two
  scenarios, each of the two with its screenshot in `week10/uat/`, and you wrote each run in `week10/uat_runs.json`
  (§4.3). This item will earn you 1 point.
- You took part in the rehearsal of a classmate's UAT, and you wrote it in `week10/uat_participated.json` (§4.4).
  This item will earn you 1 point.
- `week10/review_account.json` names the review account of your app and the link of your new build, in the form
  that your store needs (§4.5). This item will earn you 1 point.

Your performance before Saturday 23:59 will be graded out of 5 points. I will read the last commit that reached
GitHub by 23:59; a push that reaches GitHub within one minute after 23:59 still counts. GitHub's push time counts,
not the time on a commit.

- Green checks will earn you 2 points. They include the deployment diagram (§5.8).
- The AI log will earn you 2 points when it tells your real use of the whole week, matches your commits, shows how
  you checked the answers and names the commits. It will earn you 1 point when it is too general or when it does
  not show how you checked the answers. It will earn you 0 points when an assistant wrote it, when your commits
  contradict it, or when it is empty.
- Commit discipline will earn you 1 point (§5.7).

I will give you a warning first for a format error. If you repeat the same error in a later week, you will lose 1
point.

---

## 2. Semester plan at a glance

<table>
<tr><th width="10%" align="center">Week</th><th width="15%" align="center">Dates</th><th width="70%" align="left">What we do</th></tr>
<tr><td align="center">1</td><td align="center">22–23 Sep</td><td>You set up the tools, learned Git and GitHub, and took a first look at LLMs.</td></tr>
<tr><td align="center">2</td><td align="center">29–30 Sep</td><td>You wrote Proposal Part A, the requirements, and the SRS with its use cases.</td></tr>
<tr><td align="center">3</td><td align="center">6–7 Oct</td><td>You pitched your project in your group, wrote Proposal Part B and chose your store (S0).</td></tr>
<tr><td align="center">4</td><td align="center">13–14 Oct</td><td>You made the clickable prototype and wrote the test cases (S1).</td></tr>
<tr><td align="center">5</td><td align="center">20–21 Oct</td><td>You wrote the design and the API contract, and you started the server. Your requirements became your baseline.</td></tr>
<tr><td align="center">6</td><td align="center">27–28 Oct</td><td>Your feature worked end to end, on the server and on the web (S2).</td></tr>
<tr><td align="center">7</td><td align="center">3–4 Nov</td><td>Your app ran on the phone.</td></tr>
<tr><td align="center">–</td><td align="center">10–11 Nov</td><td>There was no lecture.</td></tr>
<tr><td align="center">8</td><td align="center">17–18 Nov</td><td>Your product got its chatbot, and your first build went to your testers (S3).</td></tr>
<tr><td align="center">9</td><td align="center">24–25 Nov</td><td>Your testers tested your app in the beta test, and you fixed the bugs (S4).</td></tr>
<tr><td align="center"><b>10</b></td><td align="center"><b>1–2 Dec</b></td><td><b>This week, your users will decide in the UAT whether your product does what they need. You will draw the deployment diagram and submit your app to the store (S5).</b></td></tr>
<tr><td align="center">11</td><td align="center">8–9 Dec</td><td>You will apply the review fixes, release your app on the store (S6), check your server with a static analyser and write the final README. <i>Start early: see the list below.</i></td></tr>
<tr><td align="center">12</td><td align="center">15–16 Dec</td><td>You will make the poster and rehearse the defence. <i>Start early: see the list below.</i></td></tr>
<tr><td align="center">13</td><td align="center">22–23 Dec</td><td>Students whose app is live on the store will present their projects.</td></tr>
<tr><td align="center">14</td><td align="center">29 Dec</td><td>The other students will present their projects.</td></tr>
</table>

**Start early.**

- **This week:** the review of your app by the store can take several days, and this time is your responsibility.
  The other 3 points of the presentation in Week 13 require that you submitted your app for review **by Saturday 5
  Dec 23:59** and that it is live on the store before the class starts on 22 Dec.
- **Week 11:** install **SonarQube for IDE**, the free VS Code extension, before the lecture; you will run it on your
  server.
- **Week 12:** you will need the screenshots of your app and your architecture diagram for your poster.

---

## 3. This week

### 3.1 This week at a glance

Your testers found the bugs in Week 9. This week, your users decide whether your product does what they need. A
User Acceptance Test (UAT) is not a search for bugs: each user receives a real task in their own words, such as
"book a room for tomorrow at 10", and tries to do it with your app, without your help. You then decide, for each
requirement, whether the users accepted it.

```text
your acceptance criteria → UAT scenarios (in the lecture)
  ↓    a classmate runs a rehearsal of your UAT; you run a classmate's (in the lecture)
  ↓    you fix the scenarios that the rehearsal showed to be unclear
  ↓    at least three real users of your pitch run the UAT on the app from your store (by Saturday)
  ↓    uat_report_10.md: which requirements your users accepted
  ↓    S5: your app is submitted to the store for review (by Saturday)
```

**What you do in the lecture**

<table>
<tr><th width="15%" align="left">Time</th><th width="75%" align="left">Your work</th><th width="10%" align="center">§</th></tr>
<tr><td>start of the lecture</td><td>Run the checker: it brings <code>week10/</code>. Commit the course files, and push. Then set up the review account and the Demo button, and start the build of your app.</td><td align="center">4.1, 4.5</td></tr>
<tr><td>until about 10:15</td><td>Write your UAT scenarios from your acceptance criteria.</td><td align="center">4.2</td></tr>
<tr><td>until about 11:15</td><td>The rehearsal: a classmate runs your UAT, and you run a classmate's. Right after each turn, write it down: the owner in <code>uat_runs.json</code>, the participant in <code>uat_participated.json</code>.</td><td align="center">4.3, 4.4</td></tr>
<tr><td>until 11:45</td><td>Write <code>week10/review_account.json</code> with the link of your new build, and push for the last time.</td><td align="center">4.5</td></tr>
</table>

Your lecture performance will be graded out of 5 points, and Saturday performance will be graded out of 5 points.
The details are in §1.2.

### 3.2 What you are going to learn this week

This week, you are going to learn:

- how a UAT differs from a test: the user receives a goal, not your steps, and decides whether your product is
  acceptable;
- how to turn acceptance criteria into tasks that a real user understands;
- how to draw where each part of your product runs;
- how to prepare a store listing and submit an app for review.

You will also use these new terms:

| Term | What it means |
|---|---|
| UAT | The User Acceptance Test is the test in which real users decide whether the product does what they need. Its result is a decision for each requirement: accepted, accepted with a change, or rejected. |
| UAT scenario | A UAT scenario is a task for a user, written in the user's words, with the condition under which you count it as done. It names the requirement whose acceptance criterion it checks. It does not tell the user which buttons to press. |
| Rehearsal | The rehearsal is a run of your UAT with a classmate before your real users run it, so that you can fix scenarios that nobody can follow. |
| Deployment diagram | A deployment diagram shows where each part of your product runs: the phone with the app, the store that delivers it, the host of your server, the database, the LLM API, the e-mail service. |
| Store listing | The store listing is the page of your app in the store: the name, the icon, the screenshots, the descriptions and the address of the privacy text. |
| S5 | S5 is the fifth store step. In S5, your app is submitted to the store for review. |

### 3.3 What the checker brings this week

When you run the checker at the start of the lecture (§4.1), it brings the new folder `week10/` into your
repository. The folder holds:

- `ASSIGNMENT_10_EN.md` and `ASSIGNMENT_10_TR.md`: this assignment, in English and in Turkish;
- `uat_scenarios.json`: your UAT scenarios (§4.2);
- `uat_runs.json`: the runs of your UAT, the rehearsal and the real one (§4.3, §5.1);
- `uat/`: the empty folder for the screenshots of the runs (§4.2);
- `uat_participated.json`: the rehearsal in which you took part (§4.4);
- `deployment_10.md`: the form of your deployment diagram (§5.8);
- `uat_report_10.md`: the form of your UAT report, which you will fill in on Saturday (§5.2);
- `review_account.json`: the review account of your app and the link of your Android build (§4.5);
- `ai_log_10.md`: the form of your AI log (§5.6).

The checker itself also gets new checks this week: the scenarios, the runs, the deployment diagram, the UAT report
and S5 in `week04/store.json`.

---

## 4. Your work in the lecture

### 4.1 The course files

Run the checker at the start of the lecture. It brings `week10/`. Then commit the course files and push, within
5 minutes after you run the checker:

```bash
python .github/check_deliverables.py
git add .
git commit -m "week10: course files"
git push
```

**From this week, this first push is a condition of the commit point (§5.7).** GitHub's push time counts: the push
must reach GitHub within 5 minutes after the checker brings the course files. The same holds if you come late: your
5 minutes start when you run the checker.

### 4.2 The UAT scenarios: `week10/uat_scenarios.json`

Write your scenarios from the acceptance criteria in `week02/requirements.json`. Each scenario has a category:

| Category | How many | What it is |
|---|---|---|
| `core` | exactly 1 | The main job of your product, from the login to the result. Every participant runs it. |
| `feature` | at least 1 for each functional `must` requirement that no other scenario checks | Another main feature of your product. |
| `account` | at least 1 | The login, the logout, or seeing one's own data. |
| `chatbot` | at least 1 | A real task with your chatbot. |
| `error` | at least 1 | Something goes wrong, for example a wrong login code or an empty form. |

```json
{ "id": "UAT-02", "category": "feature", "req": "REQ-004",
  "task": "You want to meet a friend in the library tomorrow at 10. Book a room for the two of you.",
  "done_when": "A room for two is booked for tomorrow at 10, and it appears in the user's bookings." }
```

- `id` is `UAT-` and a number. Give `UAT-01` to the `core` scenario.
- `req` is the requirement whose acceptance criterion the scenario checks. Every functional `must` requirement must be
  checked by at least one scenario.
- `task` is written in the user's words, as a goal. It must not name a screen, a button or a step.
- `done_when` is the condition, taken from the acceptance criterion, under which the scenario counts as done.

**Who runs what.** Every participant runs `UAT-01` (the `core` scenario) and two more scenarios. Number your
participants in the order in which they run your UAT: the classmate of the rehearsal is participant 1, and your real
users are participants 2, 3, 4 and so on. Then list your other scenarios in the order of their ids. Participant 1 runs
the first two of that list, participant 2 the next two, and so on; when the list ends, start again from its beginning.
In this way, each participant tests something different, and together they test all of your scenarios.

**The screenshots.** For each of their two scenarios (not for `UAT-01`), the participant takes a screenshot on their
own phone of the screen that shows the result: for example the booking that was saved, the answer of the chatbot, or
the error message. They send it to you, and you save it in the folder `week10/uat/`:

- the name is the participant, an underscore and the scenario: `123456789_UAT-03.png` for a classmate, and
  `outside-ayse-y_UAT-03.png` for a user outside the course (the first name and the first letter of the surname, in
  lowercase letters without Turkish characters, joined by hyphens);
- the file is `.png` or `.jpg`, at most 2 MB;
- cover any e-mail address or phone number on it before you save it;
- write its name in the `evidence` field of that run, for example `"evidence": "uat/123456789_UAT-03.png"`.

### 4.3 The rehearsal of your UAT: `week10/uat_runs.json`

A classmate who is in the lecture is your participant 1. They use your app as your store delivers it, on their own
phone, and they run `UAT-01` and their two scenarios (§4.2).

- Give them the task of each scenario, one at a time, in your own words. Do not show them the screens, and do not
  help. When a participant does not know what to do, that is a finding.
- Right after the turn, save their two screenshots in `week10/uat/`, and type each run into `week10/uat_runs.json`:

```json
{ "uat": "UAT-03", "participant": "123456789", "kind": "rehearsal", "device": "Samsung A52, Android 14",
  "version": "1.0.2 (4)", "result": "done", "minutes": 3,
  "note": "Found the booking screen only after opening the menu twice.", "evidence": "uat/123456789_UAT-03.png" }
```

- `participant` is the 9-digit student number of your classmate. `kind` is `rehearsal`.
- `version` is the version of your app on the participant's phone, as the store page or your app shows it, such as
  `1.0.2 (4)`.
- `result` is `done`, `done with help` or `not done`. `note` says in one full sentence what the participant did or
  said.
- `evidence` is the name of the screenshot (§4.2). It stays empty only for `UAT-01`.

**A run must match its screenshot.** If a screenshot does not show the result that the run claims, or shows something
else, for example an error under a run marked `done`, the run does not count, and both of you lose the point of the
rehearsal: you the point of §4.3, and your classmate the point of §4.4.

After the rehearsal, rewrite any task that your classmate did not understand. The real UAT is on Saturday (§5.1).

### 4.4 The UAT that you rehearsed: `week10/uat_participated.json`

Play the user in a classmate's rehearsal, in the way that §4.3 describes. Right after the turn, write it in your own
file:

```json
{ "owner": "234567891", "device": "Xiaomi Redmi Note 12, Android 14", "uats": ["UAT-01", "UAT-02", "UAT-03"],
  "note": "The task for the chatbot was clear, but I could not find where to see my bookings." }
```

The owner's `uat_runs.json` and your `uat_participated.json` must describe the same rehearsal. I will compare them.

### 4.5 The review account and the Demo button: `week10/review_account.json`

From this week, I test every app myself, during the lecture and after it, on test devices in the cloud and on my own phone. Your
store's reviewer must also be able to look inside your app. Neither can wait for an e-mail code, so your app gets a
review account and a **Demo** button. Do this first, at the start of the lecture, because the build of your app can wait
in the queue of EAS for a while.

1. **Where your server runs**, set two environment variables: `AIASD_REVIEW_EMAIL`, an address of your choice such
   as `review@yourapp.example`, and `AIASD_REVIEW_CODE`, 4 digits. If your server is on a host (Render, Railway and so
   on), set them there and deploy your server again. If your server still runs on your laptop, a tunnel is enough
   today: set the two variables on your laptop, start your server, and open a tunnel with a fixed address, for example
   with the free static domain of ngrok (`ngrok http --url=<your-domain>.ngrok-free.app 8000`). The course's login
   (`server/course_login.py`, which the checker brings) then lets that one address log in with that code, with no
   e-mail sent. Never write the two values in your code or in `.env.example`.

   Your build must use the address of your host or of your tunnel, never an address of your network such as
   `192.168.…`, `10.0.2.2` or `localhost`. I may test your build during the lecture, so keep your laptop, your server
   and the tunnel running until the end of the lecture. By Saturday your server must move to a host (§5.1).
2. **On your login screen**, add a button **Demo**. It logs in with the review account and opens your home screen.
   Your app reads the two values from its build settings: in `mobile/eas.json`, add them to the `"env"` of every
   profile that you build, as `EXPO_PUBLIC_REVIEW_EMAIL` and `EXPO_PUBLIC_REVIEW_CODE`. If your app is not built with
   Expo, use the way of your framework to give the app the two values. Your app stays one app: the store build has the
   same Demo button.

   Since Week 6 the login is the same in every project (`ASSIGNMENT_05`, `ASSIGNMENT_06`), so **the login of your app
   must work only with an e-mail address and the 4-digit code; there is no password.** An app that logs anyone in with
   a password, the reviewer of the store included, will lose 2 points this week.
3. **Build your app again, and give me the link of the build.** I test Android apps on test devices in the cloud,
   which install the build from its link, and Apple apps on my iPhone, through TestFlight:

   | Your app | What you do | `build` |
   |---|---|---|
   | Expo, store Google Play, Huawei AppGallery or Samsung Galaxy Store | Run `eas build -p android --profile preview` in `mobile/`. | the link that EAS prints at the end, `https://expo.dev/artifacts/eas/....apk` |
   | Not Expo (for example Flutter), the same stores | Build an APK (for Flutter: `flutter build apk`), and attach it to a release of your repository named `week10` (on GitHub: *Releases → Draft a new release*). | the link of that release, `https://github.com/<you>/<your repository>/releases/tag/week10` |
   | Store Apple App Store | Upload the build to TestFlight, add it to an external testing group, and turn on its public link. | the public link of TestFlight, `https://testflight.apple.com/join/....` |

   Apple reviews the first build of an external group before testers can install it. If the review is not finished by
   the end of the lecture, write the link anyway: it works once Apple approves the build.
4. **Write `week10/review_account.json`** by the end of the lecture (your repository is private):

   ```json
   { "email": "review@yourapp.example", "code": "2468",
     "build": "https://expo.dev/artifacts/eas/....apk" }
   ```

The review account sees only its own data, so give it a few example records that show your app well. Give the same
address and code to your store at S5, where it asks how a reviewer can log in (on Google Play: *App content → App
access*).

### 4.6 Push, and check the result on GitHub

Run the checker, commit and push. The lecture mark reads the last commit that you pushed by the end of the lecture.
A rehearsal that you missed in the lecture cannot be made up.

---

## 5. Your work by Saturday 23:59

### 5.1 The real UAT

**Your server on a host.** From now on, your server must run on a host that is always on, such as Render or Railway,
and your app must reach it over HTTPS. Your users and your store's reviewer log in whenever they want: a server on
your laptop, or a tunnel, cannot give them that. Set the two variables of the review account on the host (§4.5), build
your app with the address of the host, and check that your data is still there after the server restarts: on some free
plans, the disk of the server is emptied at each restart. Write the link of this build in `week10/review_account.json`.
After Saturday 23:59 I will test it: **if the build cannot reach its server, or if its address is a tunnel or an
address of your network, you will lose 1 point this week.**

At least three of the people of your pitch (`PITCH_03.md`, slide 3), or other real users of your app who are not in
this course, run your UAT by Saturday 23:59. Five is a good target. They install the app from your store, on their own
phones. Your users must be real people who really use your app, people whom you know or whom you reached yourself.
People found through a paid service do not count.

- Each user runs `UAT-01` and their two scenarios (§4.2: your users are participants 2, 3, 4 and so on). Give them the
  tasks, and watch without helping, in person or in a video call.
- Save their screenshots in `week10/uat/` as §4.2 says, and write each run in `week10/uat_runs.json` with
  `"kind": "uat"`, the `version` of your app on their phone, and the participant as `"outside: "` and their first name and the first letter of the surname, for
  example `"outside: Ayşe Y."`. Never write an e-mail address.
- **The second side of the record:** for each user, save also a screenshot of their message to you that says in their
  own words what they tried and whether they would use your app, as `week10/uat/outside-ayse-y_message.png`. Cover
  the e-mail address and the phone number.
- By Saturday, every scenario of `week10/uat_scenarios.json` must have been run by at least one of your real users.

### 5.2 The UAT report: `week10/uat_report_10.md`

Fill in the UAT report yourself:

1. **The participants.** Who took part (first names), and how they installed the app.
2. **The results.** A table with one row per scenario: how many users did it, did it with help, or did not do it.
3. **The decision for each requirement.** For each functional `must` requirement: accepted, accepted with a change,
   or rejected, and why, from what your users did and said.
4. **What you changed.** Each change that the UAT caused, with its commit, or why you did not change it.
5. **What the users said** in their own words: the one sentence that taught you the most.

A requirement that your users rejected, or accepted only with a change, may change your requirements: write the
change request (a `CR-` line in the Change log of `PROPOSAL.md`) if you change it.

### 5.3 The store listing and S5

Prepare the listing of your app in your store: the name, the icon, at least two real screenshots of your app, the
short and the long description, and the address of your privacy text. Then submit your app for review.

Fill in S5 in `week04/store.json` yourself:

```json
  "S5": {
    "date": "2026-12-05",
    "version": "1.0.2 (4)",
    "status": "in review",
    "screenshots": 3,
    "privacy_url": "https://gist.github.com/your-name/...",
    "evidence": "store_s5.png"
  }
```

- `status` is `in review`, `approved` or `rejected`. If the store rejects your app, fix what it asks and submit
  again; write the new date and the reason in S5.
- On Google Play, a personal developer account must first finish the closed test that Google requires (your
  testers enrolled for 14 days without a break) and apply for production access. Your submission is then that
  application; when Google grants access, send the production release for review and write its date in S5.
- `evidence` is a screenshot of your console that shows the submission, saved in `week04/`.
- The other 3 points of the presentation require that S5 reached the store by Saturday 5 Dec 23:59.

### 5.4 The fixes

Fix what the UAT and the beta test found, as in Week 9: each fix is a commit whose list names the bug or the UAT
scenario, for example `- UAT-03: the bookings screen is reachable from the home screen`.

### 5.5 Your documents: a checklist

- `week05/DESIGN.md` and `week10/deployment_10.md` describe the same parts.
- Every UAT scenario names an existing requirement, and every functional `must` requirement has a scenario.
- The Change log in `PROPOSAL.md` has a line for every change of the week, and a `CR-` line for each change request.
- S5 is in `week04/store.json`, with its screenshot in `week04/`.

### 5.6 The AI log: `week10/ai_log_10.md`

The form is the same as in Weeks 8 and 9. For 2 points, each row must say concretely how you checked the answer, and
each kept result must name its commit. Since you make every commit yourself (§5.7), the row must say in which commit
of yours you saved the code that the assistant wrote, and how you checked it. **You must write the AI log without any AI help. If an assistant helps you with the log in
any way, your AI log earns 0.**

### 5.7 Commits, and green checks

The commit point of the week asks for the following:

- **Each commit lists the work that it belongs to.** After the first line of the message, leave an empty line, and
  list the work that the commit belongs to, one line each, beginning with `- `: the bug, the UAT scenario, the
  requirement, the test case or the section of this assignment. A line such as `- fix` or `- update` does not
  count. **From this week, a commit without this list costs you the commit point.** The commit of the course files
  is the only exception.
- **The list matches the commit.** The lines must describe the files that the commit changes.
- **One commit for a piece of work is enough.**
- **You must make your first push at the start of the lecture.** You must commit and push the course files within 5 minutes
  after you run the checker (§4.1), also if you come late. A first push that reaches GitHub later than that costs
  you the commit point.
- **Never force push.** A force push costs you the commit point of the week.
- **You must make every commit yourself, from the terminal of your own computer.** An assistant may write code, but
  it must not commit or push for you. **A commit made with a tool (by a coding agent, or on the GitHub website) costs
  you the commit point of the week.** A commit made on a computer other than the computers in your `student.json`
  does not count.

**Advice (it costs no point):** a commit should add at most one new screen and at most one new route.

The ten course tests, and the tests of every test case with `"run": "server"`, must stay green on GitHub. Never change
`.github/workflows/check.yml` or `.github/check_deliverables.py`.

### 5.8 The deployment diagram: `week10/deployment_10.md`

Draw in Mermaid where each part of your product runs, with an arrow for each connection and its protocol:

```mermaid
flowchart LR
  phone["Phone: the app<br/>(from Google Play)"] -->|HTTPS, JSON| server["Server: FastAPI<br/>(Render)"]
  server --> db[("Database: SQLite<br/>on the server's disk")]
  server -->|HTTPS| llm["LLM API: Gemini"]
  server -->|SMTP| mail["E-mail service: Brevo"]
  store["Google Play"] -.->|installs| phone
```

Name the real host, database, LLM API and e-mail service that you use. Under the diagram, write in one sentence for
each node what runs there, and write where the key of the LLM API is kept.

---

© 2026 Prof. Dr. Vedat COŞKUN. All rights reserved. This document is course material of AIASD (Istanbul Atlas
University, Fall 2026), given to the enrolled students for use in the course only. It may not be copied, shared or
published without written permission. You may give it to your AI assistant for your work in this course. This notice
covers this document, not the work that you make.
