# Sample output: ideas mode

> A real run of `hackathon-red-team:red-team` in **ideas** mode on the **fictional** sample event in `docs/` (Campus Food Waste Hack). 8 agents, about 2.5 minutes. The event, team and ideas are made up; the output is unedited. Competitor names the agents found are not checked here; check sources before you quote them.

---

# Idea pick: Campus Food Waste Hack (FICTIONAL EXAMPLE)

Times from STRATEGY.md: solo builds 10:30–13:30, feature freeze 15:30, submit by 16:45 at the latest (the brief's deadline is 17:00), pitch 17:30. Team: Alex (pitch), Sam (back end), Robin (front end and demo).

## 1. Ranking

| Idea | Score /100 | One line | Runs end to end before the 15:30 freeze? | Biggest hole |
|---|---|---|---|---|
| **PlateScan** | **59** | A webcam or phone with a vision model scans returned trays and turns them into a per-dish waste report for canteen staff. | Yes, if a webcam over a table replaces the missing belt and camera rig. | The impact is indirect and there is no way to measure it. "Cook less" is the wrong lever for plate waste. (Impact 30%, 12 pts) |
| LeftoverBot | 50 | A chatbot tells students what food is left after lunch and offers it at a discount. | Yes | **Fatal:** it is a plain chatbot over a form, which the Innovation criterion rules out. (Innovation 20%, 16 pts) |

The holes add up as follows (figures from the verdicts): LeftoverBot loses 59 pts and needs about 240 min of fixes. PlateScan loses 51 pts and needs about 170 min.

## 2. Pick: PlateScan

PlateScan has the higher score and no fatal hole. It already passes the brief's Innovation test ("something a plain chatbot or a spreadsheet could not do"). LeftoverBot's fatal fix (105 min) is to add a vision step that counts trays from a photo, which would turn it into a weaker PlateScan. PlateScan's fixes are cheaper and fit before the 15:30 freeze. It was not a tie, so the tie rule was not needed.

## 3. Graft these (no scope growth)

1. **LeftoverBot's concrete opening line, adapted.** Open with a time and a place: "Every weekday after lunch, the trays come back half full, and nobody counts what's left." Then show the live tray. This costs only pitch time.
2. **LeftoverBot's habit of counting everything and labelling demo data.** Show a live "trays scanned today" counter and a "% of portion returned per dish" counter. Only today's live trays count as real. Any history is labelled "demo data" on screen. Time the staff steps live in the demo and claim a time only after measuring it.

Leave out the chatbot, the discount and the reservation flow. They add scope and none of them scores on Innovation.

## 4. Scope for the happy path

- **Trigger:** a real lunch tray is put under a webcam or phone that points straight down at the return table. This happens live on stage.
- **Step 1, setup:** staff enter today's menu once in the morning. The vision model may only use these dishes as labels.
- **Step 2, capture:** the image is cropped to the tray, scored and then deleted. Only numbers are stored (the GDPR answer).
- **Step 3, vision model:** it returns the % left per dish. A tray it cannot read is flagged "unclear" instead of guessed.
- **Step 4, add up:** the dashboard sums results per dish across trays, and that dish's bar moves within seconds. Fallback tray photos from the repo run through the same live pipeline.
- **Step 5, suggest:** the report proposes one action per dish: a smaller default portion, a recipe change, or cook fewer, but only for dishes that come back mostly untouched.
- **Approval step:** the chef approves or rejects each suggested action. Nothing changes without the chef's OK, because the report only advises.
- **Result:** the chef has a per-dish report and an approved list of actions for tomorrow, measured as % of portion returned.

## 5. Criteria map

| Criterion (weight) | Slide | Demo moment |
|---|---|---|
| Impact on food waste (30%) | "Who and how we measure": the named users are the canteen chef and staff, on behalf of students. The unit is % of portion returned per dish. The plan compares a baseline week with a change week and is labelled "not run yet". Kitchen leftovers are out of scope. | The chef approves one per-dish action on the dashboard. |
| Technical execution (30%) | The pipeline (camera, crop, model, numbers only) with the models named. Accuracy is shown against a kitchen scale if trays were weighed; otherwise the slide says "accuracy not measured yet". | A real tray under the webcam makes a bar move live. One "unclear" tray shows the model does not guess. |
| Innovation (20%) | Competitors named on one slide: Leanpath, Winnow, UGA, Clean Plate (check the sources before quoting). Our narrower difference: no special station, any webcam or phone, only today's menu, many trays added up per dish, one decision for the chef the next day. | A batch of fallback photos is added up per dish and matched to the menu, live. |
| Pitch (20%) | Problem with a time and place. One line: "Every tray tells the chef what to change tomorrow." Use a sourced canteen-waste figure or say "not estimated yet". Timed rehearsal under 3 minutes. | The live tray moment is the centre of the 3 minutes. |
| Check 1: demo runs live | Not applicable | A live webcam tray, not a video. The fallback photos also run through the live pipeline. |
| Check 2: README names the AI models | README "Models used" line from the first commit | Not applicable |

## 6. The 5 hardest jury questions

1. **"Leanpath and Winnow already put cameras at tray returns and are sold to universities. What's new?"**
   "They prove canteens want this. We need no dedicated station, only a webcam or phone. We recognise only today's menu, and the output is one decision for the chef tomorrow." This holds only if the demo shows it.
2. **"How accurate is 'half-eaten'? Did you check it?"**
   If trays were weighed: "We weighed N trays on a kitchen scale and the estimate was within X of the weight." Both numbers must be measured. If not: "Not measured yet. We would check it against a kitchen scale, before and after eating."
3. **"Couldn't I just send the tray photo to ChatGPT?"**
   "For one tray, yes. The product is all the day's trays matched to today's menu, added up per dish and turned into one change for the chef each morning. A chatbot doesn't do that."
4. **"How do you measure the waste you cut?"**
   "% of portion returned per dish, a baseline week against a change week. It has not been run yet. Today's numbers come from the live trays only, and any history is demo data." Give no kg or % saving figure.
5. **"Your camera sees students' hands, faces and cards. What about GDPR?"**
   "The camera points straight down and the image is cropped to the tray, scored and deleted. We store only numbers per dish." This holds only if it is built that way.

## Before 10:30

- Ask the organisers whether they have real canteen data and real trays. This is open question 1 in the brief.
- Sam: vision pipeline and database.
- Robin: webcam setup, dashboard, fallback photos.
- Alex: competitor slide (sources checked), the one line, a sourced waste figure or "not estimated yet".
- Weigh the team's own lunch trays if a kitchen scale is available.
