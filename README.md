# lead-catcher-agent

A lead qualification agent for local service businesses, agencies, and clinics. It takes a raw inbound enquiry and turns it into a scored, routed lead with a reply ready to send.

Built with LangGraph by Saif Ullah, Agentic AI Engineer at TechAurah. Version 0.1.0, Python 3.10 or newer.

![Demo](assets/demo.png)

The screenshot shows the real demo output: three sample enquiries scored and routed as hot (90/100), warm (60/100), and cold (0/100), each with its reasons, booking slot, and draft reply.

## What it does

A customer writes in, on WhatsApp, the web, or the phone. The agent runs five steps:

1. **Intake**: cleans up the raw enquiry.
2. **Qualify**: scores it 0 to 100 and explains the score in plain words.
3. **Route**: hot (70 or more), warm (40 to 69), or cold (under 40).
4. **Book**: proposes the next weekday slot for hot and warm leads. Cold leads get no slot.
5. **Reply**: drafts a reply matched to the route, with the name and the slot filled in.

The point is simple: hot leads get answered fast, warm leads get asked one good question, and cold leads do not eat the team's time.

## 30 second demo

The demo runs locally. There is no hosted demo, and you do not need one: it runs with no API key, no network, and no cost.

```bash
git clone https://github.com/saifullah-ai-engineer/lead-catcher-agent.git
cd lead-catcher-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python examples/demo.py
```

That runs three sample enquiries from `examples/sample_enquiries.json`. The demo uses a fixed time, so the output is the same every time you run it. You will see this:

```text
============================================================
Enquiry from Ayesha Khan via whatsapp
  Message: Hi, I need a dentist appointment this week for a toothache. How much does a checkup cost? Please call me today.
  Score: 90/100 (hot)
  Reasons: Detailed message (20 or more words).; Clear intent: appointment, call me, checkup.; Shows urgency: this week, today.; Mentions budget or price, so this is a buying signal.; Customer gave their name.; Came through a direct channel (phone or WhatsApp).
  Booking slot: 2026-11-10 at 10:00
  Reply: Hi Ayesha Khan, thanks for getting in touch. You sound ready to go, so let us get you booked in. I can book you in for 2026-11-10 at 10:00. Reply YES to confirm, or tell me another time that suits you.
============================================================
Enquiry from Bilal Ahmed via web
  Message: Do you offer cleaning services for a small office? I would like a quote.
  Score: 60/100 (warm)
  Reasons: Message has enough detail to understand the need.; Clear intent: clean, quote, service.; Mentions budget or price, so this is a buying signal.; Customer gave their name.
  Booking slot: 2026-11-10 at 10:00
  Reply: Hi Bilal Ahmed, thanks for your message. That sounds like something we can help with. Could you tell me a bit more about what you need and when you would like it done? If it helps, I have 2026-11-10 at 10:00 free.
============================================================
Enquiry from (no name) via web
  Message: hi
  Score: 0/100 (cold)
  Reasons: Very short message, little detail.; No name given.
  Booking slot: none, too cold to book
  Reply: Hi there, thanks for reaching out. Could you share a little more about what you need, and when you would like it done? That way I can point you to the right person.
============================================================
```

## Use it from your own code

The package lives under `src/`, so point Python at it with `PYTHONPATH=src`, or install the project into your environment first.

```python
from lead_catcher_agent import Enquiry, run_enquiry

result = run_enquiry(Enquiry(
    name="Ayesha Khan",
    channel="WhatsApp",
    message="I need a dentist appointment this week. How much does a checkup cost?",
))
print(result.score, result.route)
print(result.reply)
```

Or qualify a whole JSON file from the command line:

```bash
PYTHONPATH=src python -m lead_catcher_agent examples/sample_enquiries.json
```

## How it works

```mermaid
flowchart TD
    A["A customer sends an enquiry"] --> B["The agent reads the message"]
    B --> C["It gives the enquiry a score from 0 to 100"]
    C --> D{"How ready is this customer?"}
    D -->|"Hot: ready to book"| E["Suggest the next free weekday time"]
    D -->|"Warm: interested, needs more detail"| E
    D -->|"Cold: vague or spammy"| F["Ask for a little more detail"]
    E --> G["Draft a friendly reply for the business to send"]
    F --> G
```

In plain words: every enquiry gets read, scored, and sorted, and the business gets a ready reply instead of a messy inbox.

The graph is a real LangGraph `StateGraph` in `src/lead_catcher_agent/graph.py`. Each node is a small function, and the state is a plain dict, so the flow is easy to read and easy to change.

Scoring is deterministic rules, in `src/lead_catcher_agent/scoring.py`. It looks for clear intent, urgency, budget or price mentions, detail, a name, and a direct channel. It caps the score for spammy messages and messages with links. The same enquiry always gets the same score.

Replies are templates in `src/lead_catcher_agent/tools.py`. The business edits the templates, and the agent fills in the name, the route, and the slot.

## LLM use, optional and off by default

By default this project calls no LLM and no paid API. Scoring and replies are rules and templates, so the demo costs nothing.

If you want an LLM to rewrite the reply, pass a callable to `draft_reply`:

```python
from lead_catcher_agent.tools import draft_reply
reply = draft_reply(result, llm=my_llm_function)
```

Your function takes a prompt string and returns a string. No API key is read from anywhere in this repo, and no key should ever be committed here.

## Tests

```bash
pip install pytest
PYTHONPATH=src python -m pytest -q
```

12 tests cover scoring, routing, reply drafting, booking slots, spam, empty messages, the optional LLM hook, and the full graph end to end.

## Honest limits

- The qualifier is keyword rules, not understanding. A well written enquiry in unusual wording can score low, and a pushy message can score high.
- Booking slots are proposed, not real calendar bookings. There is no calendar integration yet.
- There are no measured results behind this project. No stars, users, client results, or revenue are claimed here, because none have been measured.
- It is built for English enquiries from small service businesses. Other languages and long conversations are not handled yet.

## Project layout

```text
src/lead_catcher_agent/
  models.py    Enquiry and LeadResult
  scoring.py   deterministic scoring and routing
  tools.py     reply templates and booking slots
  graph.py     the LangGraph state graph
  __main__.py  command line entry point
tests/         12 tests
examples/      demo.py and sample_enquiries.json
assets/        demo screenshot used in this README
```

## License

MIT. See LICENSE.
