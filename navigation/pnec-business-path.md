---
layout: post
title: PNEC Business Path
permalink: /pnec-business-path/
toc: false
---

# PNEC Business Path

**Project:** Poway Neighborhood Emergency Corps (PNEC)  
**Team:** PNEC capstone team  
**Mentor:** Mr. Mortensen  
**Links** — [Website](https://powaynec.opencodingsociety.com/) · [Kanban](https://github.com/users/samanviy17-crypto/projects/1) · [OCS Business Path](https://pages.opencodingsociety.com/capstone/ocs-in-a-kit/business-path/)

PNEC is a nonprofit that helps Poway residents prepare for emergencies. Our website provides preparedness resources, volunteer opportunities, community information, and events for residents and volunteers.

# 1. CPT (Individual)

I’m building a Personalized Emergency Preparedness Gap Analyzer and Action Planner. A family can check off water without knowing whether they have enough for everyone, and a household with pets has extra things to prepare. I want residents to see what they still need and what to do first.

| CPT requirement | Where I’ll use it |
|---|---|
| **Input** | I’ll reuse the resident’s saved household size and checklist. The resident adds pet count, hazards, evacuation support needs, how much water they have, and any missing completion details. |
| **List or collection** | I’ll keep one list of requirements with rules for when each applies, what counts as complete, and what to recommend. |
| **Procedure with parameters** | My JavaScript function, `generatePreparednessPlan(household, status)`, takes household information and current preparedness status. Both affect the result. |
| **Sequencing** | Load the requirements, check each one, then calculate progress and return the plan. |
| **Selection** | Check whether each requirement applies and whether the resident has completed it. Put open items in their priority groups. |
| **Iteration** | Loop through the requirement list so every applicable item is checked once. |
| **Procedure call** | **Generate plan** calls my function. The same function refreshes the plan after a confirmed update. |
| **Output** | The page shows a completion percentage and groups missing supplies and unfinished tasks by priority. Each recommendation explains why it applies. The percentage measures completed items in the plan. |

College Board asks me to use a list that makes my program easier to build or update. If I add another requirement, the same loop can check it, include it in the count when it applies, and display it if it’s still open. Otherwise, I’d have to add separate checks for the score and the plan every time.

[College Board Create task directions](https://apcentral.collegeboard.org/media/pdf/ap-csp-student-task-directions.pdf) · [My CPT plan in Issue #60](https://github.com/samanviy17-crypto/team-portfolio/issues/60)

## Feature ideas

| | Feature | What it does | CPT fit | PNEC value | Plan |
|---|---|---|---|---|---|
| 1 | **Preparedness gap analyzer** | Finds household gaps and groups them by priority | **Strong** | Helps residents decide what to do first | **My CPT** |
| 2 | **Emergency kit checklist** | Tracks supplies the resident already has | Supplies completion data | Saves residents from checking the same items twice | **Reuse the existing checklist** |
| 3 | **Household plan** | Saves household size, meeting point, and evacuation notes | Supplies household information | Keeps the plan tied to the resident’s account | **Reuse the existing form** |

## Personalized Emergency Preparedness Gap Analyzer and Action Planner – My Individual CPT

The checklist already tracks supplies, and the assessment scores ten Yes/No answers. My part is the procedure that uses the saved checklist and household information to work out which steps apply, what is missing, and why a resident should tackle each step. I’ll use official guidance for the recommendations. [Existing checklist](https://powaynec.opencodingsociety.com/pages/checklist.html) · [Existing assessment](https://github.com/samanviy17-crypto/team-portfolio/issues/29) · [Ready.gov kit checklist](https://www.ready.gov/sites/default/files/documents/files/checklist3.pdf#page=2)

### How the planner works

```mermaid
flowchart LR
    A["Open saved<br/>checklist"] --> B["Add household<br/>details"]
    B --> C["Generate a<br/>prioritized plan"]
    C --> D["Finish a step<br/>and refresh"]
```

1. **Open:** Sign in and use the household size and checklist items already saved.
2. **Add:** Enter pet count, select hazards, and fill in missing details such as gallons of water.
3. **Generate:** Review the percentage, missing supplies, and unfinished tasks. The reasons explain why each item applies.
4. **Update:** Finish a step and update its status. The plan recalculates from the new information.

### Parts of the CPT

| Part | What I’ll build | What I’ll build on |
|---|---|---|
| **Checklist page** | A small form for missing details and a place to show the plan | The existing checklist and household form |
| **Account** | Load the resident’s saved size and checklist. I’ll keep extra details in the current session for the first version. | The signed-in preparedness API |
| **Action plan** | Check what applies, find gaps, group them, and calculate progress | The existing checklist values and official preparedness guidance |

[Checklist source](https://github.com/samanviy17-crypto/pnec-frontend-review/blob/main/pages/checklist.html) · [Preparedness API](https://github.com/samanviy17-crypto/pnec-backend-review/blob/main/app/routes/preparedness.py) · [FEMA pet preparedness](https://www.fema.gov/sites/default/files/documents/fema_hm-prepare-your-pets-for-disasters_english.pdf#page=1)

<img src="https://raw.githubusercontent.com/samanviy17-crypto/pnec-frontend-review/96eff1d43872dee92d7e36e816d2659c387d86d9/docs/mortenson-final-review/checklist-1280.png" alt="Existing PNEC emergency preparedness checklist" width="520">

### My procedures

| Procedure | Parameters | List | Selection | Iteration | Result |
|---|---|---|---|---|---|
| **Generate preparedness plan** (main CPT procedure) | Household details and current preparedness status | Preparedness requirements | Does this apply? Has the resident completed it? | Check each requirement in the list | Completion count and percentage, plus prioritized gaps with reasons |

**Example.** I enter four people, one dog, eight gallons of water, and earthquake preparedness, with no evacuation support needed. The flashlight with spare batteries and the first-aid kit are complete. The plan shows **2 of 6 (33%)** and explains that I need four more gallons of water for the three-day target. It also flags the communication plan, pet supplies, and securing heavy furniture. Once I finish the communication plan, it shows **3 of 6 (50%)**.

The existing household form already saves to the preparedness API. I can use the saved response to refresh the plan when someone updates their household information. [Existing household form code](https://github.com/samanviy17-crypto/pnec-frontend-review/blob/main/assets/js/pages/community-tools.js)

```javascript
const saved = await api('/preparedness', 'PATCH', numberData(data, ['household_size']));
```

**One-minute video plan.** In the first 15 seconds, I’ll open the checklist and show the saved household size. By 30 seconds, I’ll enter the missing details and generate the plan. By 45 seconds, I’ll show the percentage and explain the water and pet supply gaps. In the last 15 seconds, I’ll mark the communication plan complete and show the updated result.

### Planned Algorithm

I’ll review this plan with Mr. Mortensen and write and test my own procedure. This is pseudocode for what I plan to build.

```text
generatePreparednessPlan(household, status):
  load the requirement list
  start applicable and complete counts at zero
  for each requirement in the list:
    if the requirement applies to household:
      add one to applicable
      if the requirement is complete based on household and status:
        add one to complete
      otherwise:
        put its supply or task in its priority group with a reason
  calculate the rounded percentage if any requirements apply
  return the counts, percentage, and grouped gaps
```

### Algorithm Breakdown

- **Input, parameters, and procedure call.** **Generate plan** calls my procedure with the household and status. Adding a pet can add an item. Completing an item can change the percentage.
- **List and data abstraction.** The same loop checks every requirement. I can add an item to the list without writing another version of the procedure.
- **Sequencing, selection, iteration, and output.** I load the list first, then check each item for applicability and completion. At the end I calculate the percentage and show the grouped gaps. If there are no applicable items, I show a message.

### Algorithm Trace

| Sample input | Decisions in order | Expected output |
|---|---|---|
| Four people, one dog, eight gallons, earthquake selected, no evacuation support | Six requirements apply. Flashlight and first aid count as complete. Water is four gallons short. | **2 of 6 (33%)**. Water and communication appear first. |
| Same household completes its communication plan | The same six requirements apply. The communication plan now counts as complete. | **3 of 6 (50%)**. The communication task drops out of the gaps. |

### Test Cases

I’ll try one person with no pets, general preparedness only, no evacuation support needed, and three gallons as the only completed item. I expect **1 of 4 (25%)**, with no pet step. I’ll also check that a saved water checkbox without a quantity prompts the resident to confirm how much they have.

### College Board Connection

Both parameters affect the result. Household size sets the water target, and the saved amount in the status tells me whether it’s met. I’ll follow College Board’s guidance on crediting any outside or AI-assisted code and independently preparing my video and reference. [College Board Create task directions](https://apcentral.collegeboard.org/media/pdf/ap-csp-student-task-directions.pdf)

# 2. PNEC Meeting Summary (Team)

PNEC’s board feedback asked for easier-to-find preparedness resources, better access on different devices, and more language support. Mr. Mortensen’s review also emphasized clearer homepage content and more consistent branding. [PNEC board notes](https://github.com/samanviy17-crypto/team-portfolio/issues/45) · [Design review and feedback](https://github.com/samanviy17-crypto/team-portfolio/issues/54)

## What we demoed

| Area | What I worked on |
|---|---|
| **Homepage and navigation** | I moved the headline beside the rotating photos, made key actions easier to find, and improved the phone layout. [Merged redesign](https://github.com/samanviy17-crypto/pnec-frontend-review/pull/4) |
| **Design and colors** | I updated the green color scheme and used shared OCS styles and UI Builder sections. [OCS Builder commit](https://github.com/samanviy17-crypto/pnec-frontend-review/commit/46eb76088971d6f470d306a86060624087093a00) |
| **Website release** | I tested the frontend changes and ran a successful Pages release. I also helped prepare backend changes for review. [Frontend release](https://github.com/samanviy17-crypto/pnec-frontend-review/actions/runs/47026532121) · [Backend release draft](https://github.com/samanviy17-crypto/pnec-backend-review/pull/1) |

| Earlier homepage | Redesigned homepage |
|---|---|
| <img src="https://raw.githubusercontent.com/samanviy17-crypto/team-portfolio/50abcee35b7a22b550e2a5983f00c6db3b717883/pnec-progress-2026-11-29/nov19-baseline-1440.png" alt="Earlier PNEC homepage with text over a photograph" width="400"> | <img src="https://raw.githubusercontent.com/samanviy17-crypto/team-portfolio/29ee6b37fbd57999977995c25b2ba78276bcd46a/pnec-frontend-review/home-1440.png" alt="Redesigned PNEC homepage with separate text and photo areas" width="400"> |

**Still in review.** I tested staff permissions in the backend draft. The team still needs to confirm who should get live administrator access. [Permissions commit](https://github.com/samanviy17-crypto/pnec-backend-review/commit/6e794228c0a9b506b60256e2071a9b6b5c603e26) · [Team updates](https://github.com/samanviy17-crypto/team-portfolio/issues/59) I also worked with the team’s theme customization drafts. [Live Settings](https://powaynec.opencodingsociety.com/pages/settings.html) · [Theme editor draft](https://github.com/samanviy17-crypto/pnec-frontend-review/pull/9) · [Account saving draft](https://github.com/samanviy17-crypto/pnec-backend-review/pull/3)

## Roadmap

```mermaid
flowchart LR
    A["Live site<br/>Checklist and household plan"] --> B["Plan rules<br/>and sources"]
    B --> C["My CPT<br/>Prioritize household gaps"]
    C --> D["Test and<br/>review"]
```

## Work items

- Map the saved checklist fields and write the planner procedure.
- Test a household with a pet and a household without pets.
- Complete a task on a test account and check that the plan updates with the right count.

## Needed from PNEC

- Feedback on whether the plan makes it easy for residents to see what to do first.
- Confirmation of which staff need administrator access before account setup.

## How this fits the OCS Business Path

| Sprint | Outcome for PNEC |
|---|---|
| **Discover** | Review the website and gather feedback on navigation and readability. |
| **Model** | Plan the requirement list and map it to the existing checklist and household data. |
| **Develop** | Build and test the planner on the preparedness checklist. |
| **Transition** | Show the working feature to Mr. Mortensen and review it before a release. |
