# 🛡️ PhishGuard

**A phishing email detector that uses a Flagsmith A/B experiment to find out which explanation makes people actually report scams.**

Built for **Toggle Wars – the Flagsmith Experimentation Hackathon** · **Track 01: Test Something Real**

- 🔗 **Live demo:** https://muzammil-alii.github.io/PHISHGUARD/
- 🎥 **Demo video:** https://youtu.be/i2Xm92YMQaI
- 💻 **Repo:** https://github.com/Muzammil-alii/PHISHGUARD

## The problem

Phishing is still one of the most common ways accounts get stolen. Most detectors show a verdict ("dangerous") and nothing else. People ignore a bare warning because they cannot see *why* the email is risky, and a warning that gets ignored protects no one.

## What it does

Paste an email (sender, subject, body, headers). PhishGuard returns a risk score from 0 to 100 and one of three verdicts: **Likely genuine**, **Suspicious** or **Phishing**.

It checks for:

- A sender display name that does not match the sender domain (for example "PayPal" sending from `paypa1-secure.xyz`)
- Lookalike domains (digits swapped for letters) and suspicious domain endings
- Links pointing to raw IP addresses, URL shorteners, or non-HTTPS links
- Urgent or threatening language and reward or lottery bait
- Requests for passwords, OTPs or card details
- Risky attachment types (`.zip`, `.exe`, `.html`, and similar)
- Failed SPF / DKIM / DMARC lines when headers are pasted
- Generic greetings such as "Dear customer"

## The experiment

| | |
|---|---|
| **Hypothesis** | Showing *why* an email is risky makes users more likely to report it than showing the verdict alone. |
| **Flag** | `result_layout` (multivariate: `A` / `B`) |
| **Variant A (control)** | Verdict and risk score only |
| **Variant B** | Verdict, risk score and the list of red flags |
| **Metric** | `report_clicked` (occurrence, higher is better), fired when a user clicks "Report as phishing" on a Suspicious or Phishing result |
| **Traffic split** | 50 / 50 |
| **Analysis** | Flagsmith Experimentation (Bayesian engine) |

**Status:** The experiment is running on Flagsmith Experimentation. Final results will appear on the experiment page as traffic arrives; no results are claimed here.

The winning layout is then rolled out to everyone with the same flag, with no redeploy.

## How Flagsmith is used

| Flagsmith feature | How PhishGuard uses it |
|---|---|
| **Feature flags** | `result_layout` decides which result screen a user sees |
| **Experimentation (A/B tests)** | Experiment on `result_layout` with the metric `report_clicked`; exposures and conversion events are recorded with the JavaScript SDK |
| **Remote config** | The optional `risk_threshold` value, if present, tunes how sensitive the detector is without a redeploy (defaults to 50) |
| **Flagsmith Cloud** | Hosted project with the managed Flagsmith warehouse |

The flow in `index.html`:

1. `flagsmith.init({ environmentID, enableEvents: true })` and `identify(<anonymous random id>)`
2. The result screen renders variant A or B from the flag value
3. `trackExposureEvent` is recorded when the user actually sees the result
4. `trackEvent("report_clicked")` is sent when they click "Report as phishing"
5. Flagsmith computes the winner and the same flag ships it

If Flagsmith cannot be reached, the app falls back to local 50/50 bucketing so the demo still runs, and the page shows why.

## Privacy

PhishGuard analyzes emails **entirely in your browser**. Email content is never uploaded, logged, or stored. Flagsmith receives only an anonymous random user ID, the flag request, and event names such as `report_clicked`, never email text.

## Run it locally

```bash
git clone https://github.com/Muzammil-alii/PHISHGUARD.git
cd PHISHGUARD
npx serve .
```

Open the address it prints (usually http://localhost:3000). Open it from a local server or the live demo, not from inside a sandboxed preview, so the Flagsmith SDK can load.

To use your own Flagsmith project:

1. Create a multivariate flag `result_layout` with values `A` and `B`, 50 / 50.
2. Create a metric `report_clicked` (event name is case-sensitive) and an experiment on the flag.
3. Enable the managed warehouse under Environment Settings → Warehouse.
4. Put your **client-side** Environment ID in `ENV_ID` at the top of the script in `index.html`. Never put a server-side key in this file.

## Screenshots

![Phishing verdict (variant B)](docs/phishing-verdict.png)
![Genuine verdict](docs/genuine-verdict.png)
![Experiment panel](docs/experiment-panel.png)
![Flagsmith experiment](docs/flagsmith-experiment.png)

## Limitations

- Detection is rule-based, so it is a first line of defence and not a replacement for a mail provider's filters.
- The local table in the page is a preview on simulated data; the official results are on the Flagsmith experiment page.
- It analyzes pasted text and does not read your mailbox.

## Roadmap

- Browser extension that reads the open email
- An ML classifier trained on a phishing corpus, with the rules kept as explanations
- More experiments: warning wording, colour, and report-button placement

## Tech

HTML, CSS and vanilla JavaScript · Flagsmith feature flags and Experimentation (`@flagsmith/flagsmith` JavaScript SDK)

## Team: The Unstable

- Syed Muzammil Ali
- Tarun Austin P
- Manjunath MK
