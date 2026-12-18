# Doctor Trevichko: speaker notes

**Total 10:00 · 11 slides**

**Presenter view.** Open the deck’s index.html. Press **N** to show or hide these notes beside the slide, and **T** to start or pause the 10:00 timer (**Shift+T** resets it). Arrow keys change slides.

Every script below is word for word the one in the deck. Pace is checked at about 130 words per minute.

---

## 1 · Title (0:00–0:15)

On screen: “A plant doctor in your pocket.” · “Created with worca”

Who here has a houseplant at home they cannot name? Hands up. We have been there too. Meet Doctor Trevichko — a plant doctor in your pocket. We created it with worca.

*31 words · 124 wpm over 15 s · needs about 14 s at 130 wpm*

## 2 · Promo video (0:15–0:50)

On screen: “Snap it. Get the prescription.”

Watch first.

**[play the video, 29 s]** (Click the video or press Space. It runs 29 seconds, with sound.)

That’s what we fix: guessing what you grow, and whether it’s safe.

*14 spoken words · 24 wpm over 35 s · about 6 s of talk + 29 s of video*

## 3 · Solution: 3 modes (0:50–1:30)

On screen: “Snap it. Treat it. Gift it.”

So what do we build? One installable web app, a PWA, in Bulgarian and English, with light and dark themes, and three modes. Identify and Care takes one to three photos and returns the genus, the common name, a confidence level and a plain-language care guide, with toxicity for kids and pets always first. Check Illness gives a plant-aware diagnosis with step-by-step, home-safe treatment, such as neem oil or insecticidal soap, and sends you to a professional when unsure. Suggest a Flower is text only.

*85 words · 128 wpm over 40 s · needs about 40 s at 130 wpm*

## 4 · What’s different (1:30–2:10)

On screen: “A doctor, not a search engine.”

What makes it different? Toxicity always comes first, as a warning. An illness result is a doctor’s prescription with a stamp, and Doctor Trevichko stays wilted until every step is ticked, then he recovers. It knows the culture: in Bulgaria chrysanthemums are for graves, so a flower suggestion is always an odd number, with nothing funeral-related. And answers are generated directly in English or Bulgarian, not translated.

*67 words · 100 wpm over 40 s · needs about 31 s at 130 wpm*

## 5 · LIVE DEMO (2:10–5:40)

On screen: “Let’s treat a plant, live.”

Enough slides — let’s meet the doctor. We’re switching to the app now, and we’ll treat a plant together, live.

**Run-sheet.**

| Time | Step |
|---|---|
| 2:10–3:05 | **Identify a plant.** We upload a photo. We point at the toxicity warning, which is shown first, then the confidence and the care guide. |
| 3:05–4:10 | **Check an illness.** We show the prescription with its stamp and the wilted mascot, then tick each step until he recovers. |
| 4:10–5:05 | **Suggest a flower in Bulgarian.** We point out the odd number of flowers, and that no funeral flowers are suggested. |
| 5:05–5:30 | **Switch the language,** and the theme. |
| 5:30–5:40 | **Return to the deck.** |

> **Fallback:** if Wi-Fi fails, we replay the promo video from slide 2, or open the backup screenshots, and narrate the same four steps.

*133 words of notes (19 spoken before the switch) · 38 wpm over 3:30 · the live demo fills the rest*

## 6 · Architecture (5:40–6:25)

On screen: “Architecture”

The app is a React and Vite PWA on Azure Static Web Apps. Its functions cut a request at 45 seconds, so AI calls go to a separate Function App, our AI proxy. It calls Anthropic Claude vision and checks every reply against a JSON schema. The model is one app setting: Haiku by default for speed and cost, Sonnet or Opus without code changes. A ViT classifier on Container Apps gives only a genus hint. It knows 47 houseplants but is confidently wrong outside them. A session counter in Table Storage limits usage.

*94 words · 125 wpm over 45 s · needs about 44 s at 130 wpm*

## 7 · How we built it (6:25–7:05)

On screen: “From spec to a working app in an hour.”

How did we build it? We started from a detailed specification: a spec, a plan and a task list, written with speckit. We gave that specification to worca and asked it to generate a workflow. Then each phase of the task list became a worca run that planned, implemented and reviewed the change, and opened a pull request. Four runs on the morning of December sixteenth, about an hour, and we had a first working app.

*76 words · 114 wpm over 40 s · needs about 36 s at 130 wpm*

## 8 · Kept improving (7:05–7:45)

On screen: “Then we kept improving it.”

After the first version, we kept improving it, the same day. Some passes were worca runs, some were our own edits. It went live on Azure with auto-deploy. It got the doctor’s look and his prescriptions. The illness check learned the plant’s genus first. A classifier gives a genus hint. Flowers got a price and a picture. And CI checks every pull request. In total, nineteen worca runs and nineteen hand commits, all in one day.

*76 words · 114 wpm over 40 s · needs about 36 s at 130 wpm*

## 9 · Responsible AI (7:45–8:30)

On screen: “Doctor’s orders: no photos kept.”

We guard every AI call. Photos are discarded after processing, and a privacy note tells users so. An access code is checked before any AI call, and it is the main gate. Each session also has a usage limit, tracked in Table Storage. When the AI is unavailable or something goes wrong, the user sees a clear message and can retry. Images that are not plants are rejected. When the model is unsure, it shows candidates and tips for a better photo instead of guessing. For uncertain illness cases, we tell people to see a professional.

*96 words · 128 wpm over 45 s · needs about 45 s at 130 wpm*

## 10 · Impact + next (8:30–9:15)

On screen: “Today: safer plants. Next: very Bulgarian.”

Today, any home-plant owner gets a name, care and treatment in plain language. Parents and pet owners see toxicity first. Bulgarian speakers get native answers that respect local customs, installed from the browser. The honest limit: the classifier knows only 47 houseplants. Next, for Bulgaria: a calendar of name days and holidays like Gergyovden, Tsvetnitsa, 8 March and 1 September, with odd-number flower suggestions; a safe-foraging check for toxic look-alikes, such as wild garlic versus lily of the valley; and a garden doctor for peppers, tomatoes and grapes, with local remedies.

*91 words · 121 wpm over 45 s · needs about 42 s at 130 wpm*

## 11 · Close (9:15–10:00)

On screen: “Your plants can’t talk. Now they have a doctor.”

So that is Doctor Trevichko. We identify the plant with safety first, so toxicity comes before anything else. We treat it with a prescription you can tick off, step by step. We suggest flowers that respect local custom. And we built it with guardrails, so it admits when it is unsure. Judges, please scan the code on screen and try it on your own plants. Type the access code shown beside it to get in. Thank you, and remember: your plants can’t talk, but now they have a doctor.

*89 words · 119 wpm over 45 s · needs about 42 s at 130 wpm*

---

## Timing check at about 130 words per minute

| # | Slide | Time range | Length | Words | Needs | Fits the time |
|---|---|---|---:|---:|---:|---|
| 1 | Title | 0:00–0:15 | 15 s | 31 | 14 s | Yes |
| 2 | Promo video | 0:15–0:50 | 35 s | 14 | 6 s + 29 s video | Yes, tight |
| 3 | Solution: 3 modes | 0:50–1:30 | 40 s | 85 | 40 s | Yes |
| 4 | What’s different | 1:30–2:10 | 40 s | 67 | 31 s | Yes |
| 5 | LIVE DEMO | 2:10–5:40 | 3:30 | 133 | run-sheet | Yes |
| 6 | Architecture | 5:40–6:25 | 45 s | 94 | 44 s | Yes |
| 7 | How we built it | 6:25–7:05 | 40 s | 76 | 36 s | Yes |
| 8 | Kept improving | 7:05–7:45 | 40 s | 76 | 36 s | Yes |
| 9 | Responsible AI | 7:45–8:30 | 45 s | 96 | 45 s | Yes |
| 10 | Impact + next | 8:30–9:15 | 45 s | 91 | 42 s | Yes |
| 11 | Close | 9:15–10:00 | 45 s | 89 | 42 s | Yes |
| | **Total** | **0:00–10:00** | **10:00** | **852** | | **No slide over** |

The time ranges run back to back and add up to exactly 10:00. No script runs over its range at about 130 words per minute, and four scripts were shortened to fit the new ranges.
