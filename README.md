# 5-Minute Lead System

A free, dead-simple lead tracker and follow-up system for small business owners. It shows you which leads to call right now, keeps every cold lead moving for 7 days, and shows what slow follow-up is costing you.

![5-Minute Lead System desktop preview](assets/preview-desktop.png)

## Never used GitHub? Start here

You do not need an account, and you do not need to install anything. Pick the option that fits you.

### Option 1: Open and use it right now (1 click)

- **Try it live in your browser:** [Open 5-Minute Lead System](https://guardian1076.github.io/5-minute-lead-system/) (your leads save privately on your own device)
- **Or download it for offline use:** Click [**index.html**](index.html) in the file list above, tap **Download raw file**, and double-click it from your Downloads folder.

Five sample leads are loaded so you can see how it works. Open **Save / Restore** and click **Clear All Leads** when you are ready to add your own.

### Option 2: Have ChatGPT, Claude, or Grok set it up for your business in 2 minutes

1. Open ChatGPT, Claude, or Grok and attach `index.html` (or paste the link to this repo).
2. Paste the prompt below and send it.
3. Answer its 5 questions, download the customized file it gives back, and double-click it.

Full instructions: [LLM-SETUP-PROMPT.md](LLM-SETUP-PROMPT.md)

```text
Hi! I'm a small business owner and I'm not technical. I have a free lead tracker called "5-Minute Lead System" (a single file named index.html). I want you to customize it for MY business. Please do not use coding jargon.

STEP 1. Ask me these 5 questions in one message, then wait for my answers:
1. What trade or service do you sell? (for example HVAC, roofing, plumbing, lawn care)
2. What city or area do you serve?
3. What is your average job value in dollars?
4. What is your name and your company name?
5. How do you get most of your leads today? (paid ads, website, referrals, other)

STEP 2. After I answer, customize the tracker:
- If I attached index.html, use that file. If I only gave a link, open it or ask me to attach the file.
- In index.html, find the block between "BUSINESS SETTINGS START" and "BUSINESS SETTINGS END" and fill in businessName, ownerName, trade, serviceArea, and averageJobValue with my answers.
- Find the block between "FOLLOW-UP SCRIPTS START" and "FOLLOW-UP SCRIPTS END" and rewrite the 7-day cold-lead call, voicemail, and text scripts so they sound natural for my trade and area. Keep the placeholders {first}, {job}, {owner}, {business}, and {area}. Keep all 5 steps: Min 1 Call + Text, Hour 4 Check-In Text, Day 2 Call + Voicemail, Day 4 Helpful Text, Day 7 Breakup Text. Keep texts short and friendly, with no pushy sales language.
- If my sales process uses different steps, you may rename the pipeline stages in the STAGES list, but keep exactly 6 stages and keep the first stage named "New Lead" and keep "Won" and "Lost", because the speed-to-lead alerts depend on them.
- Update the sample leads in the SAMPLE_LEADS list so the names, jobs, and values look like real jobs in my trade.
- Update the Lead Math Calculator defaults (monthly ad spend, cost per lead, average job value, close rates) to realistic numbers for my trade.
- Do not add outside links, fonts, or scripts. The file must keep working offline with a double-click. Do not change anything else.

STEP 3. Give me:
1. The full customized index.html as a downloadable file (preferred) or in one code block.
2. A short custom 7-day follow-up playbook for my business with the same scripts written out.
3. These 3 plain-English steps for saving and opening it:
   Step 1: Download the customized index.html file the AI gave you (on a phone, tap the file and choose Save or Download).
   Step 2: Find it in your Downloads folder.
   Step 3: Double-click it on a computer, or tap it on a phone and open it in your browser. It works offline and saves your leads on that device.
```

### Option 3: Want a spreadsheet?

Download [leads-template.csv](leads-template.csv) and open it in Excel or Google Sheets. It has the column headers and 3 example leads.

## What's included

| File | What it is |
|---|---|
| [`index.html`](index.html) | The lead tracker. One file, works offline, saves your leads in your browser. |
| [`PLAYBOOK.md`](PLAYBOOK.md) | The 7-Day Cold-Lead Speed-to-Lead & Follow-Up Playbook, with every call, voicemail, and text script. |
| [`LLM-SETUP-PROMPT.md`](LLM-SETUP-PROMPT.md) | The copy-paste prompt that gets an AI to customize the tracker for your business. |
| [`leads-template.csv`](leads-template.csv) | A spreadsheet template for Excel or Google Sheets. |

## What the tracker does

- **Pipeline at a glance.** Four summary cards: Active Leads, Needs Fast Action, Pipeline Value, and Won Revenue.
- **Card view or table view.** Track leads across six stages: New Lead, Contacted, Quoted, Follow-Up, Won, and Lost.
- **Speed-to-lead flags.** Any New Lead older than 5 minutes gets a red **Call Now** flag. Any active lead past its next follow-up time gets an **Overdue** flag.
- **Add and edit leads.** Name, phone, job or service, source, estimated value, stage, next follow-up date, and notes.
- **7-day cold-lead checklist.** Five steps (Min 1, Hour 4, Day 2, Day 4, Day 7), each with a **Copy Script** button that fills in the lead's first name and job.
- **Lead Math Calculator.** Enter your monthly ad spend, cost per lead, average job value, and close rates to see the monthly and yearly revenue you lose by calling cold leads late.
- **Your data stays yours.** Load sample leads, export a spreadsheet for Excel or Google Sheets, and use **Save / Restore** to save a backup file, restore one, or clear all leads. Everything is saved on your device.
- **Customize with AI.** One button copies the AI setup prompt so you can tailor the scripts to your trade.

## Your leads are private

The tracker stores leads in your browser on the device you use. Nothing is uploaded to a server. Use **Save / Restore**, then **Save Backup File**, to save a copy, and **Restore Backup File** to bring it back or move it to another computer.

## License

MIT License. Free to use, share, and change. See [LICENSE](LICENSE).

---

*A free tool from Rodney England, Inferno Growth: https://infernogrowth.com*
