# Week 11 Assignment: The Store Pre-Review

> **Your app is frozen this week.** The build that you submitted to your store on 5 December is the version that
> you will show in your video and that will be released.
>
> - Unless this week's pre-review finds a risk of rejection, you must not change the `mobile/` folder and you must
>   not make a new build. You must not send an over-the-air update (EAS Update) either.
> - Your server's address must not change. If you change your host, your app in the store will not reach your
>   server.
> - If the pre-review or the store finds a reason for rejection, you may fix your app and submit a new build. You
>   must report it in an issue with two screenshots of the new version (§5.1).
> - If you have not submitted your app to a store yet, you must submit it now. From the day you submit it, this box
>   applies to your app too.
> - If you want to make an improvement that is not a risk of rejection, you must first ask for permission in an
>   issue. If I approve it there, the rules of a new build apply (§5.1), and the time of the new review is your
>   responsibility.

## 1. Rules and grading

### 1.1 Rules

- **Use one computer and one GitHub account that you do not share.** In the lecture you must work on a computer
  that you listed in `student.json`, and after the lecture on the same computer. Lecture work done on a computer
  that is not listed in `student.json`, or with another person's Git identity, will earn no points for the lecture.
  If you come late and an important part of the lecture work was done before you arrived, your lecture work will
  earn 0 points.

- **Your app is installed from your store.** The pre-review, the video and the release use your app as your store
  gives it: from your store's test track if it is not live yet.

- **Your app must be in a store.** Only four stores count: Google Play, Apple App Store, Huawei AppGallery and
  Samsung Galaxy Store. A tool that is not a store, such as Firebase App Distribution, a shared APK, and an app that
  runs with Expo Go are not accepted. **If your app is not put in a store, your presentation mark will be zero, and
  your other related marks may also be lowered.** For a reasonable mark, your app must be in a store in a way that
  any end user can download it.

- **List the work of every commit, and never force push.** After the first line of the message, every commit must
  list the work it belongs to, each on its own line starting with `- ` (§5.5). A commit without this list will cost
  you the commit point of the week. A force push will also cost you the commit point.

- **You must make every commit yourself, from the terminal of your own computer.** An assistant may write code, but
  it must not commit or push for you. A commit made with a tool (a coding agent or the GitHub website) will cost you
  the commit point of the week. A commit from a computer that is not in your `student.json` does not count.

- **Open an issue before you move on to the Saturday work in the lecture.** If you finish the lecture work before
  the end of the lecture, you must first open an issue in your own repository that says you have finished it. Only
  after that may you start the Saturday work, so that I can tell your lecture work from your Saturday work.

- **Ask every question about your project in an issue, and mention me.** Every question about your project must be
  asked in an issue in your own repository, and I will answer it there. A request about your project is valid only
  when you made it in an issue and I answered it there, even if I agreed to it in the lecture. **You must write
  `@VedatCOSKUN` in every issue and comment that you write to me,** so that GitHub sends me an e-mail. Without it, I
  may not see your issue.

- **Your server must always be on.** Your users, your store's reviewer and I open your app at any hour. If the build
  that I test cannot reach its server, or its address is a tunnel or an address of your own network, you will lose
  1 point this week. I will wake a sleeping server first; a sleeping server will not count as "unreachable".

- **You may change your store.** You must tell me in an issue, write the new store in `week04/store.json` and in
  §12 of `PROPOSAL.md`, add a line to the Change log, and write the steps S1 to S3 of the new store in `store.json`.
  The marks of the past weeks do not change, and the dates of the store steps stay the same for everyone. The
  review time of the new store is your responsibility.

- **Publish your app in Turkey too.** Turkey must be selected in your store's console; otherwise your app is not
  visible to my account. If you use the App Store, you must not turn off the availability of your app on Mac
  computers with Apple silicon.

- **Fill in the AI log without any AI help. If an assistant helps you with the AI log in any way, your AI log will
  earn 0.**

**Where an assistant may and may not help this week:**

The rule is the same as in Week 10. An assistant must not produce anything that reports what a real person did or
said: this week, your classmates' pre-review findings and your store's answers. It must not write your AI log
either. It may help with every other job; you must check what it gives you and record its help in your AI log.

**If an assistant writes a record of what a real person did or said, the item of that record will earn 0 points.**

| Job | Assistant |
|---|---|
| Explain a rule of the checklist. | The assistant may help. You must read the rule itself on your store's page. |
| Check your app against the checklist. | The assistant may not help. You must open your app on your phone yourself and try every item yourself. |
| Find the reasons for rejection (the critical reviewer, §4.3). | The assistant is the tool of this job. You must compare every reason with your store's guideline page. |
| Review a classmate's app and write the issue (§4.4). | The assistant may not help. |
| Write `prereview_given.json` and `prereview_received.json`. | The assistant may not help. |
| Fix a risk of rejection (§5.1). | The assistant may help. You must check every change before you commit it. |
| Decide which finding to fix (§5.1). | The decision is yours. An assistant may help you word it. |
| Write the project report and the user manual (§5.6). | The assistant may help you word your own sentences. You must write parts 7 and 8 of the report yourself, and the screenshots must be real. |
| Write `ai_log_11.md`. | The assistant may not help in any way. If an assistant helps you, your AI log will earn 0. |

### 1.2 How your performance will be graded

Your lecture performance will be graded out of 5 points. I will read the last commit that you push by the end of
the lecture and check the following:

- In `week11/store_check_11.md`, every item of the checklist must have been tried on your own app, with its result
  written (§4.2). The three objections of the critical reviewer must be written too (§4.3). This item will earn you
  2 points.
- You must have reviewed two classmates' apps, opened an issue in each of their repositories, and written this in
  `week11/prereview_given.json` (§4.4). This item will earn you 1 point.
- A classmate must have reviewed your app, and you must have written their issue in `week11/prereview_received.json`
  (§4.4). This item will earn you 1 point.
- You must have opened your app on mobile data, logged in with Demo, and saved the screenshot as
  `week11/server_check.png`. The host part of `store_check_11.md` must be filled in too (§4.5). This item will earn
  you 1 point.

Your performance by Saturday 23:59 will be graded out of 5 points. I will read the last commit that reaches GitHub
by 23:59; a push that reaches GitHub within one minute after 23:59 will also count. GitHub's push time counts, not
the time on the commit.

- If the decisions table in `store_check_11.md` holds a decision for every finding, and every finding marked
  "fixed" names the version of the new build and its issue, it will earn you 2 points (§5.1).
- The AI log will earn you 2 points if it tells your real use over the whole week, agrees with your commits, shows
  how you checked the answers and names the commits. It will earn 1 point if it stays too general or does not show
  how you checked the answers. It will earn 0 if an assistant wrote it, if your commits contradict it, or if it is
  empty.
- Commit discipline will earn you 1 point (§5.5).

The project report and the user manual, due on Wednesday 23 December, will earn you up to 5 extra points (§5.6).

For a format error I will give you a warning first. If you repeat the same error in a later week, you will lose
1 point.

---

## 2. The term at a glance

<table>
<tr><th width="10%" align="center">Week</th><th width="15%" align="center">Date</th><th width="70%" align="left">What we do</th></tr>
<tr><td align="center">1–7</td><td align="center">22 Sep – 4 Nov</td><td>You set up the tools, wrote the SRS, the prototype, the design and the API contract; your feature worked on the server, on the web and on the phone (S0–S2).</td></tr>
<tr><td align="center">8</td><td align="center">17–18 Nov</td><td>Your product got its chatbot, and your first build went to your testers (S3).</td></tr>
<tr><td align="center">9</td><td align="center">24–25 Nov</td><td>Your testers tested your app in the beta test, and you fixed the bugs (S4).</td></tr>
<tr><td align="center">10</td><td align="center">1–2 Dec</td><td>Your users decided on your product in the UAT, you drew the deployment diagram, and you submitted your app to your store (S5).</td></tr>
<tr><td align="center"><b>11</b></td><td align="center"><b>8–9 Dec</b></td><td><b>This week you will find and fix what your store could reject, before the reviewer does. The last lecture in class.</b></td></tr>
<tr><td align="center">12</td><td align="center">15–16 Dec</td><td>The lecture is online at the same hours. The final video is due on Wednesday 16 Dec, 23:59.</td></tr>
<tr><td align="center">13</td><td align="center">17–23 Dec</td><td>Your app will be released (S6), and you will write the project report and the user manual. Both are due on Wednesday 23 Dec, 23:59. The lectures of 22 and 23 Dec will be held on GitHub.</td></tr>
<tr><td align="center">–</td><td align="center">from 28 Dec</td><td>The final exam week.</td></tr>
</table>

### 2.1 Day by day

<table>
<tr><th width="18%" align="left">Day</th><th width="64%" align="left">What you will do</th><th width="18%" align="center">Early bonus</th></tr>
<tr><td>Tuesday 8 Dec</td><td>Lecture (EN section): the pre-review (§4).</td><td></td></tr>
<tr><td>Wednesday 9 Dec</td><td>Lecture (TR section): the pre-review (§4).</td><td></td></tr>
<tr><td>Thursday 10 Dec</td><td>study: fix the risks of rejection and submit a new build if needed (§5.1).</td><td></td></tr>
<tr><td>Friday 11 Dec</td><td>study: the decisions table, the AI log.</td><td></td></tr>
<tr><td>Saturday 12 Dec</td><td>Week 11 is due, 23:59.</td><td></td></tr>
<tr><td>Sunday 13 Dec</td><td>study: set up Zoom and take a 20-second trial recording (`VIDEO_EN.md`).</td><td></td></tr>
<tr><td>Monday 14 Dec</td><td>study: record the final video and take the two screenshots of your version.</td><td></td></tr>
<tr><td>Tuesday 15 Dec</td><td>Online lecture (EN section). Reply to the notice issue (attendance).</td><td></td></tr>
<tr><td>Wednesday 16 Dec</td><td>Online lecture (TR section). Reply to the notice issue (attendance). <b>The final video is due, 23:59</b> (§5.2).</td><td></td></tr>
<tr><td>Thursday 17 Dec</td><td>On the day your app can be downloaded, open the "downloadable" issue (§5.3).</td><td align="center">3.0</td></tr>
<tr><td>Friday 18 Dec</td><td>〃</td><td align="center">2.5</td></tr>
<tr><td>Saturday 19 Dec</td><td>〃</td><td align="center">2.0</td></tr>
<tr><td>Sunday 20 Dec</td><td>〃</td><td align="center">1.5</td></tr>
<tr><td>Monday 21 Dec</td><td>〃</td><td align="center">1.0</td></tr>
<tr><td>Tuesday 22 Dec</td><td>〃 · Lecture (EN section) on GitHub: reply to the notice issue (attendance).</td><td align="center">0.5</td></tr>
<tr><td>Wednesday 23 Dec</td><td>Lecture (TR section) on GitHub: reply to the notice issue (attendance). <b>S6 is due, 23:59:</b> your app's store link in <code>week04/store.json</code> (§5.3). <b>The project report and the user manual are due, 23:59</b> (§5.6).</td><td align="center">0</td></tr>
<tr><td>Thursday 31 Dec</td><td><b>The last day, under any circumstances:</b> your app must be downloadable from one of the four stores, and the link of your final video must be in <code>week11/video.json</code>.</td><td></td></tr>
</table>

The early bonus will be counted by the day your app can be downloaded from your store. An app that can be
downloaded before 17 Dec will also earn 3.0 points. The presentation row is made of 12 points for the video and up
to 3 points of early bonus. The project report and the user manual will earn up to 5 extra points (§5.6).

---

## 3. This week

### 3.1 This week at a glance

You submitted your app to your store on 5 December. Before your store releases it, its reviewer will open it, log
in and compare it with the store's rules. A rejection, a fix and a new submission take days. This week you will
find the problems that the reviewer could find, before the reviewer does: first yourself with a checklist, then
with an assistant's objections, then through a classmate's eyes.

```text
checklist: check your own app (lecture)
  ↓    critical reviewer: ask an assistant for the three strongest reasons for rejection, compare them with the rules (lecture)
  ↓    peer pre-review: review two classmates' apps; one of them reviews yours (lecture)
  ↓    server check: Demo login on mobile data (lecture)
  ↓    decisions: for every finding, "fixed" or "not fixed, because" (by Saturday)
```

**What you do in the lecture**

<table>
<tr><th width="15%" align="left">Time</th><th width="75%" align="left">Your work</th><th width="10%" align="center">§</th></tr>
<tr><td>start of the lecture</td><td>Run the checker: it brings the <code>week11/</code> folder. Commit and push the course files within five minutes, before you do anything else.</td><td align="center">4.1</td></tr>
<tr><td>until about 10:00</td><td>Check your app against the checklist and write the results in <code>store_check_11.md</code>.</td><td align="center">4.2</td></tr>
<tr><td>until about 10:30</td><td>The critical reviewer: ask an assistant for the three strongest reasons for rejection, and compare each with your store's guideline page.</td><td align="center">4.3</td></tr>
<tr><td>until about 11:30</td><td>The peer pre-review: review two classmates' apps and write an issue to each. Record the issue of the classmate who reviewed your app.</td><td align="center">4.4</td></tr>
<tr><td>by 11:45</td><td>The server check and the host part. Push for the last time.</td><td align="center">4.5, 4.6</td></tr>
</table>

Your lecture performance will be graded out of 5 points, and your Saturday performance out of 5 points. The details
are in §1.2.

### 3.2 What you will learn this week

This week you will learn:

- for which reasons a store rejects an app, and how to find these rules on the store's own page;
- how to use an assistant as a critic, and how to check its objections;
- how to review an app through the eyes of someone who opens it for the first time;
- how to decide between fixing a finding now and waiting.

You will also use these new terms:

| Term | Meaning |
|---|---|
| Pre-review | A pre-review checks an app against the store's rules before the store's review. Its aim is to find a problem without waiting for a rejection. |
| Critical reviewer | The critical reviewer (AI_Doc5 §3) gives the assistant a role in which it objects to your work instead of praising it: this week, the store reviewer who wants to reject your app. You ask it for the three strongest objections, numbered; then you answer one, and you show with evidence that one is wrong. |
| Hallucination | A hallucination is a model stating something untrue in a confident voice: a rule that does not exist, a wrong date, an invented source. For this reason, you must not take a rule or the end date of a plan from an assistant; you must open the source's own page and write its link and the date of your check. |
| S6 | S6 is the store's sixth step. At S6 your app is released in the store, and anyone can download it. |

### 3.3 What the checker brings this week

When you run the checker at the start of the lecture (§4.1), it will bring the new `week11/` folder into your
repository. The folder holds:

- `ASSIGNMENT_11_EN.md` and `ASSIGNMENT_11_TR.md`: this assignment in English and Turkish;
- `store_check_11.md`: the form for the checklist, the critical reviewer, the host and the decisions (§4.2, §4.3,
  §4.5, §5.1);
- `prereview_given.json`: the two apps that you reviewed (§4.4);
- `prereview_received.json`: the classmate who reviewed your app (§4.4);
- `VIDEO_EN.md` and `VIDEO_TR.md`: how to record and upload the final video (§5.2);
- `video.json`: the link of your video (§5.2);
- `ai_log_11.md`: the form of your AI log (§5.4);
- `PROJECT_REPORT.md` and `USER_MANUAL.md`: the forms of your project report and of your user manual (§5.6).

---

## 4. Your work in the lecture

### 4.1 The course files

At the start of the lecture, run the checker. It brings the `week11/` folder. Then commit and push the course files:

```bash
python .github/check_deliverables.py
git add .
git commit -m "week11: course files"
git push
```

You must commit and push the course files within five minutes after you run the checker, before you do anything else.

### 4.2 The checklist: `week11/store_check_11.md` §A

Open your app on your phone, installed from your store's test track, and try every item below yourself. Write the
result of every item in the table of `store_check_11.md` §A: `ok`, `problem` or `n/a` (if the item does not apply
to your app or your store), with a one-sentence note. If you do not understand an item, read the rule itself on
your store's page.

| # | Item | The store's rule |
|---|---|---|
| 1 | **Launch and completeness.** The app opens without a crash after a clean install. Every screen works; there is no "coming soon", empty screen or placeholder text. | App Store 2.1; the functionality rules of Google Play, AppGallery and Galaxy Store |
| 2 | **Review account.** The Demo button logs in on a clean install. The review account is written for the reviewer in your store's console. | App Store 2.1; Google Play "App access"; Galaxy Store test account; AppGallery test account |
| 3 | **Account deletion.** If the app creates an account (the course's e-mail and code login does), the user can start deleting their account from inside the app. Google Play also asks for a web link, written in the Data safety form. | App Store 5.1.1(v); Google Play account deletion requirement |
| 4 | **Privacy policy.** Its link works on the store page and inside the app. The text describes the data that the app really collects. | App Store 5.1.1(i); Google Play User Data policy; AppGallery |
| 5 | **Data sent to AI.** If the chatbot sends the user's data to an LLM API, the app says clearly which data goes to whom, and asks the user's permission before sending it. | App Store 5.1.2(i) |
| 6 | **Reporting AI content.** The user can report or flag an offensive answer of the chatbot without leaving the app. | Google Play AI-Generated Content policy |
| 7 | **Privacy forms.** The store's privacy form (Google Play Data safety, App Store App Privacy, AppGallery privacy tags) matches what the app collects: the e-mail address, the chat content, the data sent to the LLM. | All four stores |
| 8 | **Store page.** The name, the description and the screenshots show the app as it really is. There is no other brand's name or logo. The app will be published in Turkey too. | All four stores |
| 9 | **Permissions.** The app asks only for the permissions that it uses (camera, location, notifications…). | All four stores |
| 10 | **Technical condition.** Google Play: the app targets Android 16 (API level 36). Galaxy Store: the build is an APK (Galaxy Store does not accept an App Bundle). | Google Play target API level policy; Galaxy Store |

Items 3, 5 and 6 need a change to the app itself in most apps. If you find such a problem, fix it according to
§5.1.

### 4.3 The critical reviewer: `week11/store_check_11.md` §B

This week's technique is the critical reviewer (AI_Doc5 §3). Give the assistant your app, your store page and the
name of your store, and give it this role: the store reviewer who wants to reject your app. Ask it for the three
strongest reasons for rejection, numbered. Paste the assistant's answer into §B word for word.

Then compare every reason with your store's own guideline page and write its link. **Answer** one of the reasons
(write how you fixed the problem, or why it is not a problem), and show with evidence that one is **wrong**. The
assistant may name a rule that does not exist or a wrong rule number; catching this is part of the technique.

### 4.4 The peer pre-review: `week11/prereview_given.json` and `prereview_received.json`

Review the apps of two of the classmates who added you as a tester, as your store's reviewer would:

1. Install the app from the store's test track.
2. Log in with Demo and move through the app like someone who uses it for the first time.
3. Apply the checklist of §4.2 to that app.
4. Write what you found as an issue in the app owner's repository. Title: `Pre-review: <name of the app>`. For
   every finding, write the item number of the checklist and what you saw. If you found nothing, write that too.
   The other way is also accepted: you tell the owner what you saw, and the owner writes the issue from your notes
   in their own repository, with your student number in it.
5. Write the review in your own `week11/prereview_given.json`: the owner's student number, your phone, the version
   of the app, the issue number and the number of findings.

Also write the issue of the classmate who reviewed your app in your own `week11/prereview_received.json`: the
reviewer's student number, the issue number and the number of findings. I will compare the two files; a record that
the other side does not confirm will not be counted.

The reviewer or the owner must write the issue, and each of you must write your own file, in the lecture, right after the review. If an assistant writes
them, that item will earn 0 points.

### 4.5 The server check: `week11/server_check.png` and `store_check_11.md` §C

Turn off your phone's Wi-Fi and open your app on mobile data. Log in with Demo and save a screenshot of the
logged-in screen as `week11/server_check.png`.

Then fill in `store_check_11.md` §C: the host of your server and of your database, the plan that you use, and the
end date of each. Some free offers end after a number of days. Your host and your database must not end before
23 December. **Do not take the end date from an assistant.** Open your host's own page, read the date there, and
write the link of the page and the day you checked it.

Restart your server on the host and check that the data is not lost. If the data is lost at a restart, you must
keep it in a database service, not in a file on the server.

Some free hosts block the e-mail ports; for example, Render's free plan blocks ports 587 and 465. On such a host,
you must use port 2525 of your e-mail service, so that your real users receive their login code (for example with
Brevo, `SMTP_HOST=smtp-relay.brevo.com` and `SMTP_PORT=2525`). You must check it by asking for a code with your own
e-mail address.

### 4.6 Push and check the result on GitHub

Run the checker, commit and push. The lecture mark reads the last commit that you push by the end of the lecture. A
peer pre-review that you miss in the lecture cannot be made up later.

---

## 5. Your work by Saturday 23:59

### 5.1 Decisions and fixes: `week11/store_check_11.md` §D

For every finding of the checklist, of the critical reviewer and of your classmates, write a decision in the table
of §D:

- **fixed:** you fixed the problem, made a new build and submitted it to your store. Write the version of the new
  build and the number of the issue in which you reported it.
- **not fixed:** write in one sentence why you did not fix it.

If you change your app, you must do the following:

1. Make the change in a commit whose list names the finding, for example `- store check 3: account deletion from the profile screen`.
2. Make a new build and submit it to your store. A new build starts the review again, so collect your fixes in one
   build.
3. Open an issue in your own repository: what changed and the number of the new version. Add two screenshots: the
   number of the new version in your store's console, and the same number inside the app. Write `@VedatCOSKUN` in
   the text.
4. Write the new date and version in S5 of `week04/store.json`.

Do the same if your store rejects your app, and write the reason for the rejection in the issue.

### 5.2 The final video: due Wednesday 16 Dec, 23:59

The final video is your defence. `week11/VIDEO_EN.md` explains step by step how to record it, what to say and what
to be careful about. The video is recorded with the last version that you submitted to your store; if your app is
not live yet, it is installed from your store's test track. You must write the link in the `final_url` field of
`week11/video.json`.

Record the video after you finish this week's work, between 13 and 16 December. If you submitted a new build, you
must record the video with that build.

### 5.3 The release (S6): due Wednesday 23 Dec, 23:59

On the day your app is released in your store and anyone can download it, open an issue in your own repository.
Title: `Downloadable: <name of the app>`. Write the store link in the issue and add `@VedatCOSKUN` to the text. The
early bonus will be counted by the day this issue is opened (§2.1).

**Before you open the issue, you must open the link in a private (incognito) browser window and check that your app
appears in the store.** A newly released app can take a few hours to appear. I will check the link of every issue.
**If you open a "downloadable" issue for an app that is not live, you will lose 5 points.**

By 23 December 23:59, fill in S6 in `week04/store.json`: the date, the version, the store link, and as `evidence` a
screenshot of the store page (in `week04/`).

### 5.4 The AI log: `week11/ai_log_11.md`

The format is the same as in Weeks 8 to 10. For 2 points, every row must say concretely how you checked the answer,
and every result that you kept must name its commit. You must write the critical reviewer (§4.3) as a row: what the
assistant objected, which objection you confirmed with the rule, and which one turned out to be wrong. **You must
write the AI log without any AI help. If an assistant helps you with the log in any way, your AI log will earn 0.**

### 5.5 Commits

The commit point of the week asks for the following:

- **Every commit lists the work it belongs to.** After the first line of the message, leave an empty line and list
  the work of the commit, each on its own line starting with `- `: name the item of the checklist, the issue or the
  section of this assignment. A line such as `- fix` or `- update` does not count. The only exception is the commit
  of the course files.
- **The list agrees with the commit.** The lines must describe the files that the commit changes.
- **Never force push.** A force push will cost you the commit point of that week.
- **You must make every commit yourself, from the terminal of your own computer.** A commit made with a tool will
  cost you the commit point of the week.

The ten course tests and the tests of every test case with `"run": "server"` must stay green on GitHub. Never change
`.github/workflows/check.yml` or `.github/check_deliverables.py`.

**Your own packages.** On GitHub, the checker installs only `week11/requirements.txt`. If your server uses a package that is not in it, for example the package of your LLM API (`requests`, `httpx`, `google-genai`, `openai`), you must add it to `week11/requirements.txt`. Without it your server cannot start on GitHub, and every test fails there, even if the tests pass on your computer.


### 5.6 The project report and the user manual: due Wednesday 23 Dec, 23:59

You must write two documents about your project. Together they will earn you up to 5 extra points: the project
report 3 points, and the user manual 2 points. The checker brings both forms into `week11/`.

**The project report: `week11/PROJECT_REPORT.md`.** The report tells what you built in this course and how. Its
reader is a person who did not follow your project. It has eight parts, and most of them summarize documents that
you already wrote:

| Part | What you must write | Where it comes from |
|---|---|---|
| 1. The product | The name, the problem that it solves, its users, and the link of your app in your store. | `PROPOSAL.md`, S6 |
| 2. The requirements | Which requirements you built, which ones you changed, and why. | `week02/requirements.json`, the Change log |
| 3. The architecture | Your deployment diagram, and the host, the database, the LLM API and the e-mail service that you use. | `week05/DESIGN.md`, `week10/deployment_10.md` |
| 4. The tests | Your test cases, the bugs that the beta test found, and what you fixed. | Weeks 4 and 9 |
| 5. The user acceptance | The results of your UAT, and your decision for each requirement. | `week10/uat_report_10.md` |
| 6. The store | What happened from S0 to S6: the dates, the refusals and the delays. | `week04/store.json` |
| 7. My use of AI assistants | Where an assistant helped you, how you checked its answers, and one case in which it was wrong. | Your AI logs |
| 8. What I learned | What you would do differently if you started again, and what your app still cannot do. | You |

The report must be between 800 and 1,500 words long (2 to 4 pages). Every number and date in it must match the
records in your repository.

**The user manual: `week11/USER_MANUAL.md`.** The manual is written for a user who has never seen your app. It must
tell:

- how to install your app from your store;
- how to log in, with the e-mail address and the code, and with the Demo button;
- each main feature of your app, as a short list of steps with one real screenshot;
- what your chatbot can do, and what it cannot do;
- the errors that a user can see, and what to do about each of them.

Save the screenshots in the folder `week11/manual/`. They must be real screenshots of your app as your store gives
it; an AI-generated picture of a screen is not allowed. Cover any e-mail address or phone number on them.

**`README.md`.** Keep the `README.md` in the root of your repository short: the name of your app, one paragraph
about it, the link of your app in your store, and the links to `week11/PROJECT_REPORT.md` and
`week11/USER_MANUAL.md`.

**Where an assistant may help.** An assistant may help you word your own sentences in parts 1 to 6 of the report
and in the manual; you must check every fact against your records. You must write parts 7 and 8 of the report
yourself, without any AI help.

**How these documents will be graded.**

- The project report will earn 3 points if all eight parts are filled in, if they agree with the records in your
  repository, and if parts 7 and 8 are your own, concrete sentences. It will earn fewer points if a part is missing
  or too general, and 0 points if it contradicts your records.
- The user manual will earn 2 points if a new user can install your app, log in and use each main feature only by
  following it, with a real screenshot for each feature. It will earn 1 point if a part or the screenshots are
  missing.
- If your app is not in a store, you may still write both documents, but the manual cannot earn its 2 points,
  because its first part cannot be written.

I will read the last commit that reaches GitHub by Wednesday 23 December, 23:59.

---

© 2026 Prof. Dr. Vedat COŞKUN. All rights reserved. This document is course material of AIASD (Istanbul Atlas
University, Fall 2026), given to the enrolled students for use in the course only. It may not be copied, shared or
published without written permission. You may give it to your AI assistant for your work in this course. This notice
covers this document, not the work that you make.
