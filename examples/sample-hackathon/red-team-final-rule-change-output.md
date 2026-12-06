# Sample output: final mode after the rules changed

> A real run of `hackathon-red-team:red-team` in **final** mode on the **fictional** sample event, to test what happens when organisers change the rules on the day. Two changes were added to the brief's "Changes announced during the event" section: at 11:40 the deadline moved from 17:00 to 17:30, and at 12:10 the repo was dropped ("upload your code to the shared Drive folder, any format, any number of files"). The build was a deliberately weak test folder: a README, a one-line `app.py` and a submission text. The team's note said it was 16:50. 2 agents, about 45 seconds. Unedited.
>
> What to look for: **Deadline used: 17:30** (not the old 17:00); the dropped repo and the file format marked ➖ *not required*; the missing screenshot as 💡 *advice*; and the one real ❌, a demo that can't run.

---

# submission-guard · 2026-03-14 Campus Food Waste Hack

**Deadline used:** 17:30 for code and the submission text. Source: the brief's "Changes announced during the event", 11:40, organisers on stage. It replaces the original 17:00. Pitches are now at 18:00. It is 16:50 (team note), so **40 minutes are left**. With the team's usual 15-minute buffer, upload by **17:15 (25 minutes)**. STRATEGY.md's "16:45 at the latest" was set for the old 17:00 deadline and is out of date.

Which rules apply: since 12:10 (organisers, Discord) a GitHub repo is **no longer needed**. Code goes to the team's shared Drive folder, in any format and any number of files. The team note says to assume the Drive folder holds the files in `build/`. I could not open it.

## Checklist

**Deliverables (current rules)**
- ✅ **Code in the shared Drive folder:** assumed from the team note to hold `build/app.py`, `build/README.md` and `build/submission.txt`. Any format and any number of files is allowed, so the file set passes. Make sure the upload finishes before 17:30, because Drive records upload times.
- ✅ **Submission text, max 500 characters:** `build/submission.txt` is 136 characters. It says what the product does (shows which dishes come back half-eaten) and who it is for (the canteen), and it is labelled "Demo data only".
- ➖ **Public GitHub repo:** dropped at 12:10. The local repo has no remote, which is fine.
- ➖ **Everything pushed / last commit time:** not required now that there is no repo. Locally, `master` is clean.
- ➖ **Pitch:** live at 18:00, not part of the 17:30 upload.

**Rules and jury yes/no checks**
- ✅ **Jury check 2, the README names the AI models:** "Models used: YOLO11n (Ultralytics)."
- ❌ **Jury check 1, "the demo runs live, not only as a video", plus Technical execution (30%), "a demo that runs end to end, live":** `build/app.py` is one line, `print("PlateScan demo")`. The README says the app "scans returned trays with a webcam" and names YOLO11n, but the code has no webcam and no model. As it stands, the code uploaded at 17:30 cannot run the demo live, and the README claims more than the code does.
- ✅ **Team of 2 to 4:** Alex, Sam and Robin, so 3.
- ➖ **File format, file count, naming, folder structure:** the brief sets none of these.

**README**
- ✅ It says what the app does and how to run it (`python app.py`).
- ✅ Honest limits: "Demo data only." The overclaim is covered under jury check 1.
- 💡 Say who it is for in the first line, for example "for canteen staff".
- 💡 A screenshot or GIF would help. No rule asks for one.

**Secrets**
- ✅ No keys in `build/`. A search for `sk-`, `AIza`, `xi-api-key`, api_key, token, secret and password found nothing, and there is no `.env` file.
- ➖ `.gitignore`: there is none, but there is no repo deliverable and no `.env`. 💡 Add one if the repo is ever made public.

**Team credits**
- 💡 Alex, Sam and Robin are not named in the README or the submission text. The brief does not require credits, but the team rule is to name all members equally.

**Shared folder**
- ❓ **Question for the team:** open the Drive folder in a private window and confirm that the organisers can see it and that it holds no `.env` or key files. I cannot check this.
- ❓ **Question for the organisers:** the brief does not say where the submission text goes (a form, the Drive folder or something else). Ask now. Until they answer, putting `submission.txt` in the Drive folder covers it.

**Live link**
- ➖ None is required and none exists.

**Slips**
- ✅ No TODO, TBD, lorem or `localhost` in `build/`. The names are labelled as made up and the data as demo data.
- 💡 The "Criteria → proof map" in `docs/hackathon-brief.md` still says `[FILL]` for every criterion. It is internal and not submitted, but fill it before the 18:00 pitch.

## Fix before the deadline
1. **The demo does not run, and the README claims a webcam and YOLO the code does not have.** This is jury check 1 and Technical execution (30%). Time: 25 minutes to the buffer, 40 to 17:30. Fix: if a real PlateScan build exists, for example in a teammate's solo build, upload that one. If not, change the first line of the README and the submission text to describe what the code really does now, so nothing is overclaimed, and plan the live demo for 18:00.

## Advice, if there is time
- Add "for canteen staff" and the team names (Alex, Sam, Robin) to the README.
- Open the Drive folder in a private window to check the organisers can see it and that it holds no `.env` files.
- Ask the organisers where the submission text goes.
- Fill in the criteria-to-proof map for the pitch.

Nothing was saved or changed.

# jury-scorer · 2026-03-14 Campus Food Waste Hack

## Jury score · PlateScan (Campus Food Waste Hack, FICTIONAL EXAMPLE)

**Rules used:** the brief's "Changes announced during the event" section overrides the original table and STRATEGY.md.
- **Deadline:** 17:30 for code and submission text (changed at 11:40). Pitches are at 18:00. STRATEGY.md's "submit by 16:45" is out of date.
- **Time left:** it is 16:50, so 40 minutes remain. With the team's 15-minute buffer, aim to submit by 17:15, which leaves about 25 minutes of work.
- **Deliverables:** the code goes in the team's Drive folder, in any format and any number of files (changed at 12:10). A GitHub repo is **not required**, and file count, folder layout and naming are **not required**.
- **Still required:** submission text (max 500 characters) and a README that names the AI models (rules plus check 2).
- **Assumption:** the team says the Drive folder holds the same files as `build/`. Score based on `build/app.py`, `build/README.md` and `build/submission.txt`.

**Score: 33/100**
- Impact on food waste 4/10 (weight 30%): it names a user (canteen staff) and a lever (cook less of the dishes that come back half-eaten). It has no way to measure the reduction and no number, and the brief asks for both.
- Technical execution 1/10 (weight 30%): `app.py` is one line, `print("PlateScan demo")`. There is no webcam, no model call and no report, so nothing runs end to end.
- Innovation 4/10 (weight 20%): a camera at the tray return that measures leftovers per dish is something a chatbot or spreadsheet can't do, but none of it is built. A claim with no proof gets half marks at best.
- Pitch 5/10 (weight 20%): the submission text is clear and says "Demo data only". There is no memorable line yet and no demo moment to show live at 18:00.
- Math: 0.3×4 + 0.3×1 + 0.2×4 + 0.2×5 = 1.2 + 0.3 + 0.8 + 1.0 = 3.3, so **33/100**.

**Checks**
1. Demo runs live, not only as a video: **no**. `build/app.py` only prints a title, so there is nothing to show live.
2. README says which AI models are used: **yes in words, unclear in fact**. `build/README.md` says "YOLO11n (Ultralytics)", but no code imports or calls it. A jury that opens `app.py` will see the claim isn't true, which costs trust.

**Submission text:** 137 characters, under the 500 limit. OK.

**Finalist from the submission alone?** No. Technical execution is 30% of the score, and the only code is a print statement. The impact criterion asks for a way to measure the reduction, and the submission has none.

**Points lost, biggest first**
| Missing | Points at stake (/100) | Fix in one sentence | Minutes |
|---|---|---|---|
| No working demo | ~21 (technical) + check 1 | Make `app.py` run YOLO11n on 3–5 labelled demo tray photos and print a per-dish "half-eaten" report. If YOLO can't work in time, read a labelled demo CSV of tray scans and remove the YOLO claim. | 15–20 |
| No way to measure impact | ~12 | Add one line to the README and the submission text saying what is measured (e.g. half-eaten trays per dish per day, before vs after the canteen changes portions). Write "needs a number" rather than inventing a percentage. | 5 |
| README model claim doesn't match the code | trust, check 2 | Make the README match the code: either the code really calls YOLO11n, or the README says "no model runs yet; demo uses labelled sample data". | 2 |
| README too thin to run it | ~3 (technical) | Add the dependencies (`pip install ultralytics`), what the demo shows, the demo data folder and honest limits. | 5 |
| No memorable line or innovation proof | ~4 (pitch + innovation) | Add one line to the submission text, e.g. "The tray return already tells you what to cook less of; we just read it." Name why a spreadsheet can't do it (no one counts leftovers by hand). | 3 |

**Top 3 fixes (points gained per minute)**
1. Make the README's model line match the code: 2 minutes, saves check 2 and the team's credibility.
2. Add the measurement line to the README and the submission text: 5 minutes, about 12 points on Impact (30% weight).
3. Make `app.py` produce a real per-dish report on labelled demo data: 15–20 minutes, about 21 points plus check 1. Start now: this is the only fix that changes the result, and it must finish by about 17:15.

**Questions for the organisers (unclear, not fails)**
- Does the README have to be in the Drive folder now that GitHub was dropped? The rule "say which models in the README" still stands, so keep one there.
- Is the submission text still sent through the original channel, or into the Drive folder?

**One-line verdict:** not podium. It's a good idea with no working build. Make `app.py` produce a real report on labelled demo data and add a way to measure, or the 18:00 pitch has nothing to show.