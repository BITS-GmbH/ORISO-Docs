# ADR-039: The registration as one flowchart, answers on the profile, routing by answers

- **Status:** Proposed for product and engineering review, 30 November 2026 (BITS GmbH, DigiSucht).
- **Decision owners:** Björn and Christine (technical product owners); reviewed with Frank Gerhardt (development). Proposed by Florian Wenzel and Karl Lober (BITS GmbH).
- **Amends:** [ADR-036](ADR-036-configurable-conversation-modules-and-one-question-model.md) part E (journeys), decisions 11, 18, 29, 30, 36, 37 and 41, for the check-in of Mailberatung (`AGENCY_COUNSELLING`).
- **Issues:** epic [ORISO-Admin#1565](https://github.com/OpenResilienceInitiative/ORISO-Admin/issues/1565), [ORISO-Frontend#2333](https://github.com/OpenResilienceInitiative/ORISO-Frontend/issues/2333), [ORISO-UserService#1789](https://github.com/OpenResilienceInitiative/ORISO-UserService/issues/1789), [ORISO-Frontend#2526](https://github.com/OpenResilienceInitiative/ORISO-Frontend/issues/2526), [ORISO-Frontend#2527](https://github.com/OpenResilienceInitiative/ORISO-Frontend/issues/2527).

## Context

ADR-036 part E describes journeys with three phases (check-in, on board, arrival), routes, destinations, layers for Träger and Beratungsstelle, triggers, ratings, translation states and keywords. The storage in UserService and the Admin editor exist. Nothing of it runs for advice seekers yet:

- The registration in the Frontend does not follow the check-in (ORISO-Frontend#2333).
- Answers are not stored and never reach a counsellor (ORISO-UserService#1789).
- Answers cannot influence which Beratungsstelle is matched (ADR-036 decision 30).

So the editor configures questions whose answers are thrown away. On the test instance (DigiSucht, ORISO 2.0.18) we walked through the editor with the platform admin and found more problems:

- The travel metaphor (Reisen, Check-in, An Bord, Ankunft, Ziele) has to be translated back into plain words on every screen; admins think in "registration", "during" and "after the counselling".
- The editor sits inside a tile of Funktionszugriff, which is about permissions, not content.
- Most topics share one registration, but the editor shows them one by one, and "one question per screen" (decision 41) makes even a short registration a long wizard.
- DigiSucht's live registration (suchtberatung.digital) asks age, gender, the reason for the enquiry and every problem that applies before it asks for the main problem. "Topic first" (decision 36) cannot express that, and there is no way to ask relatives something else than people affected themselves.

## Decision

### Naming and place

1. **Plain words, one registration.** The Admin shows **the registration**: one flowchart of pages and the conditions between them, for every topic. There is no list of processes; what used to need a process of its own per topic is a branch on the topic. Links are entry points into the same flowchart with a preselected topic or Beratungsstelle. On board and arrival are "during" and "after the counselling" and stay hidden until something consumes them. The storage model (journeys) and its API are unchanged: the registration is the first Mailberatung journey, and older processes hand their topics and links to it on the next save.
2. **Own place.** The registration gets its own settings tab **Registrierung**, next to Themen and Begrüßung. The journeys block leaves the Funktionszugriff tiles.

### Pages

3. **The registration is a list of pages; a page holds blocks.** Blocks are platform steps and own questions. The admin decides how many pages there are, their headings, and which blocks sit on which page; blocks move between pages by drag and drop. This **replaces decision 41** (one question per screen) for the check-in: a page shows all its blocks at once. Username, password, consent and e-mail always form the last page.
4. **Pages are stored beside the steps.** A journey gets an optional `pages` list: `[{ id, title, stepIds, when? }]`. The order of `phases.departure` follows the pages. A journey without `pages` shows every check-in step as a page of its own, so stored journeys stay valid.
5. **Platform blocks fill the session's own fields.** Besides topic choice, postcode, Beratungsstelle and the account, the registration can hold:
    - **Sprache**: the language of the counselling, see decision 13.
    - **Alter in Jahren**: a number, stored as the session's age.
    - **Geschlecht**: Männlich, Weiblich, Divers, Keine Angabe, stored as the session's gender.
    - **Weitere Themen**: the person ticks every topic that fits; they are stored as the session's topics.
6. **Every offered topic runs the registration.** Switched-off topics are not offered. A link names its topics and, optionally, its Beratungsstelle; the pages they answer are skipped.
7. **The topic may come later** (amends decision 36). The topic choice can sit on any page; before it, the registration can ask age, gender, the reason and the problems. When Weitere Themen comes before the topic choice, the topic choice offers only the ticked topics. The server still refuses a second registration journey that holds topics while one asks for the topic later, so stored data cannot split the registration again.
8. **Platform level first, nothing layered.** Only the platform admin edits the registration in this cut. Layers of Träger and Beratungsstelle (decisions 29 and 37) are not used for the check-in. The registration is per installation, not per tenant: two Träger on one installation share it until it gets a tenant scope.

### Branches

9. **A page can be conditional.** `when` holds rules and whether **all** or **any** of them must hold. A rule reads something asked on an **earlier page**: the main topic, the ticked topics, or the chosen options of a single or multiple choice question. Pages with topic choice, postcode, Beratungsstelle or the account are always shown, so a registration can never end without them.
10. **The registration follows the answers live.** A page whose condition fails is skipped; the stepper, "Weiter" and "Zurück" only know the shown pages, and what the current page holds already counts. Answers of hidden pages are dropped by the Frontend and ignored again by the server.
11. **Edited on a canvas.** Each page is a box showing what it asks; arrows show the way through. A conditional page sits to the side with its condition on top, the arrow branching to it and rejoining the main line after it. A page opens in a dialog to edit its blocks; pages are inserted (plain or as a branch), moved and removed on the canvas, and the routing rules sit below it. The layout follows the page order, so the registration stays a wizard the person can walk back through; boxes are not placed freely. The preview follows the branches with the answers the admin gives in it.

### Answers

12. **Answers are kept with the conversation** (amends decisions 11 and 18). When the registration creates a session, UserService stores one frozen record for it (`registration_answers`): the registration's name, and per answer the question in all languages as it was at that moment and the chosen answer in all languages. Own questions, age, gender and the ticked topics are kept; hidden pages are not. Later edits to a question never change a stored record. Counsellors who may see the case read it in the profile as "Angaben aus der Registrierung". No new role, no new permission. The record is deleted with the session.

### Routing

13. **Language narrows by data that exists.** The languages of a Beratungsstelle are the languages of its counsellors (`consultant_language`). Nobody maintains a second list. If no Beratungsstelle near the postcode covers the chosen language, all nearby ones are offered with a note.
14. **Routing rules by answers** (replaces the former "no free routing rules"). The registration can hold `agencyRules: [{ id, when, agencyIds }]`: while a rule's condition holds, only its Beratungsstellen are offered. The condition uses the same rules as branches and may only read what is asked before the Beratungsstelle is chosen. Several holding rules narrow together. If they leave no Beratungsstelle near the postcode, all nearby ones are offered. The rule names Beratungsstellen directly; **Merkmale** on Beratungsstellen (for example "Angebot: Glücksspiel") remain the better model once lists grow, and are a separate decision.

### Finding the Beratungsstelle and the postcode

16. **Three blocks instead of the postcode and centre pair** (ORISO-Frontend#2526, amends ADR-036 decisions 24, 30 and 36):
    - **Beratungsstelle finden**: the person enters the postcode and chooses one of the matching centres, in one block. A stored registration with the old pair turns into this block.
    - **Postleitzahl (Statistik)**: asks only the person's postcode; it finds and filters nothing. Where "Beratungsstelle finden" asks the postcode already, it is left out.
    - **Beratungsstellen-Liste**: the topic's centres without a postcode, either all of them or only those without a postcode (nationwide, online); with exactly one centre it can choose it at once. Without a postcode block, the chosen centre's postcode is stored, or the person is asked when the centre has none.
    The fixed pair rule goes; saving shows hints instead: no block fixes a centre, both centre blocks are present, no "Postleitzahl (Statistik)".
17. **A centre's own link asks the person's postcode.** On a link with a preselected centre, including old `?aid=` links, the centre blocks are left out and "Postleitzahl (Statistik)" is asked, required, with "Wo wohnen Sie? Ihre Beratungsstelle bleibt {centre}." If the registration has no such block, a standard page asks it. The enquiry always stays with the link's centre. The postcode is stored with the session as today and shown in the case info for every consulting type; `00000` stays reserved for the anonymous Live Chat guest.

### Opting in

15. **Nothing changes until an installation opts in.** Without a stored registration the Frontend keeps today's registration. The Frontend gets a switch like the Admin's `JOURNEYS_ENABLED`, and both become Helm values, so an installation turns the feature on deliberately. When older stored processes fold into the one registration on the next save, the Admin says so before saving.

## Consequences

- The Admin, Frontend and UserService parts run on the BITS test instance (branches `feat/registration-view` of BITS-GmbH/ORISO-Admin, `feat/registration-process` of BITS-GmbH/ORISO-Frontend, `feat/public-journey-pages` of BITS-GmbH/ORISO-UserService). The journeys editor in Funktionszugriff goes away.
- The Frontend renders the registration page by page (ORISO-Frontend#2333). `JourneyQuestionPager` (ORISO-Frontend#2417) can stay for the in-chat surveys.
- UserService gains the `registration_answers` table, an endpoint for the counsellor view, a public journey endpoint without topic, and checks for pages, branches and routing rules. The journey storage needs no migration: `pages`, `when` and `agencyRules` are extra fields of the stored JSON.
- Routing rules are applied by the Frontend. The server does not yet refuse a Beratungsstelle outside them, because the fallback depends on what is nearby.
- Before the upstream pull requests: the switch and Helm values (decision 15), a check that installations without a stored registration register exactly as today, removal of what the several-processes phase and the old journeys editor leave behind, and stories for the new components. Tracked in BITS-GmbH/ORISO-Admin#2.
- The ADR-036 parts that nothing consumes (layers for the check-in, triggers, ratings, translation states, keywords, block profiles) stay in the code but are not shown in the registration editor.
- DigiSucht's own registration (age, gender, reason, problems, main problem, postcode) runs as the registration flowchart on the test instance; its override in the DigiSucht frontend can go.

## How we check it

- Unit tests in Admin, Frontend and UserService cover the page model, the order rules, topic later, conditions (all and any, earlier pages only, pages that must show), copies of a registration with their conditions, routing rules, hidden answers and the frozen record.
- On the test instance: the DigiSucht registration asks age, gender, reason, problems and the main problem on page 1; the main problem offers only the ticked problems; the counsellor of the matched Beratungsstelle sees all answers in the profile.
- Branch: a page "Für Angehörige" with the condition "reason is Angehörige/r or Elternteil" appears and disappears live with the answer, "Weiter" skips it otherwise, and its answer is not stored when it was hidden.
- Routing: a rule "if Glücksspiele is ticked, only Beratungsstelle X" offers only X near the postcode, and all nearby ones when X is not nearby. Choosing Turkish matches a Beratungsstelle with a Turkish-speaking counsellor; a language nobody covers matches without language and shows the note.
