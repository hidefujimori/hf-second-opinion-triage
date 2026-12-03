# HF Decision Model Triage and Second Opinion App

Version 1.2.2 · App ID `second_opinion_triage` · License: Apache 2.0 (see `LICENSE` and `NOTICE`)

A second opinion for Splunk® Enterprise Security findings. For each finding the app collects the surrounding facts
with SPL and asks a decision model — TypeSafe Jev by default — for a suggested disposition (True Positive, False
Positive, Benign or Undetermined) and a suggested urgency (Critical, High, Medium or Low). An LLM of your choice can
explain the suggestion in plain language. Suggestions only: the app never changes a finding or an investigation;
analysts make the final decision in Enterprise Security.

## Requirements

- Splunk Enterprise 10.x or Splunk Cloud Platform, with Splunk Enterprise Security 8.7 or later
- An API key for the decision model (TypeSafe Jev by default); optionally an LLM API key (Anthropic, Amazon Bedrock,
  Google Gemini or any OpenAI-compatible endpoint, including local models)
- The search head must reach the decision model and LLM endpoints (an HTTPS proxy can be set on Setup)

## Install

1. Install the app on the search head where Enterprise Security runs (Splunk Cloud: Apps > Upload app, or from
   Splunkbase). Restart if Splunk asks.
2. As an admin, open the app's **Setup** page: enter the decision model key and, optionally, the LLM provider, model
   and key. Save, then **Test connection**. Keys are stored in Splunk's credential store and readable by admins only.
3. Point the enrichment macros (`jev_cloudtrail`, `jev_endpoint`, `jev_guardduty`) at your indexes on Setup; the
   default `index=*` works but is slow.
4. Give analysts the role `jev_triage_user` (plus their ES role). To see and summarize ES investigations they need an
   ES role that can read and edit investigations, for example `ess_analyst`.

Upgrade: install the new package with *Upgrade app*. Settings and results are kept.

## Use

- **Triage page** (app menu > Triage): findings with the suggested disposition and urgency, filters, agreement with
  the analysts' decisions, and a detail pane with the facts sent to the model, the ES AI SOC Analyst result side by
  side, a decision guide, the LLM explanation, analyst statements for re-triage, and the ES investigations of the
  finding.
- **From ES**: *Run Second Opinion Triage* or *Open in Second Opinion Triage* in the menu of a finding.
- **Response action** *Second Opinion Triage*: on one finding, or on every finding of a detection (with daily limits).
- **Search commands**: `jevtriage`, `jevexplain`, `jevnote`, `jevguide`, `jevinvestigation`, `jevtranslate`,
  `jevstatements`, `jevcheck`. Example: `` `jev_findings` | head 3 | jevtriage dryrun=true | table event_id jev_state ``

## Data sent outside Splunk

- To the decision model: short English facts about the finding (up to 12) and its related findings. Raw events are
  not sent.
- To the LLM, only when an explanation, guide, translation or investigation summary is requested: the finding
  summary, the stored facts and the model's result; for translations, the ES AI SOC Analyst text.
- You use your own API keys, billed by those providers.

## Documentation and support

- Documentation (English and Japanese): https://github.com/hidefujimori/hf-second-opinion-triage
  (Install guide, Quick start, User guide, Reference, How it works)
- Release notes: https://github.com/hidefujimori/hf-second-opinion-triage/releases
- Questions and bug reports: https://github.com/hidefujimori/hf-second-opinion-triage/issues (best effort). Please
  attach the diagnostics file from Setup > Support; it never contains API keys.

Not affiliated with or supported by Splunk Inc. or TypeSafe.
