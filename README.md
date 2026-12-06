<div align="center">

# 🤖 LLMs: THE MACHINE BEHIND THE PHISHING

**`> NEXT-TOKEN PREDICTION CAN WRITE THE ATTACK. IT CAN ALSO HELP DETECT IT.`**

![type](https://img.shields.io/badge/type-hands--on%20lab-ffb703?style=for-the-badge&labelColor=000000)
![level](https://img.shields.io/badge/level-beginner-ffb703?style=for-the-badge&labelColor=000000)
![topics](https://img.shields.io/badge/topics-LLM%20%7C%20hallucination%20%7C%20prompting-ffb703?style=for-the-badge&labelColor=000000)
![use](https://img.shields.io/badge/use-phishing%20triage%20%26%20research-ffb703?style=for-the-badge&labelColor=000000)

</div>

---

## `$ whoami`

Write-up of a beginner lab on Large Language Models. The SOC lead refuses to believe a human wrote the phishing email that emptied a town: every message was personalised by name, role and manager, at a volume and speed no single person could manage. The task is to understand the machine behind that email, a large language model (LLM), how it actually generates text, and how the same technology can be turned around and used defensively.

## `$ cat findings.txt`

| Area | Key takeaway |
|------|--------------|
| Next-token prediction | LLMs generate text one most-probable token at a time, with no real understanding of content |
| Hallucination | A fluent, confident LLM answer is not automatically a correct one |
| Phishing analysis | An LLM can flag sender-domain typosquatting, link/domain mismatches and urgency tactics in seconds |
| Security research | Multi-stage prompting (broad to specific) builds context and reduces the risk of trusting a hallucinated answer |
| Lighthouse sensor | Hardened with authentication, alarm-on-change and a strong enable password |

## 📑 Table of contents

- [🧠 1. How LLMs generate text](#-1-how-llms-generate-text)
- [💬 2. Talking to a general-purpose agent](#-2-talking-to-a-general-purpose-agent)
- [📧 3. LLM-assisted phishing analysis](#-3-llm-assisted-phishing-analysis)
- [🔬 4. LLM-assisted security research](#-4-llm-assisted-security-research)
- [🧾 Indicators](#-indicators)
- [🧭 MITRE ATT&CK mapping](#-mitre-attck-mapping)
- [💡 Lessons learned](#-lessons-learned)
- [🧰 Tools used](#-tools-used)

---

## 🧠 1. How LLMs generate text

An LLM works like the autocomplete on a phone, trained on a vastly larger scale. It has been trained on billions of sentences, learning which words tend to follow which other words, and what a professional email, an HR announcement or a company sign-off typically sounds like. It does not understand or reason about what it writes: **it predicts**.

The technical name is **next-token prediction**. A token is roughly one word (short common words sometimes share a token, longer words may split across two or three). At each step the model reads the entire message generated so far, picks the most probable next token, appends it and repeats until the message is complete: **one token at a time**.

This is also why LLMs can **hallucinate**: they predict plausible-sounding text instead of retrieving verified facts, so they can produce a confident, fluent answer that is simply wrong (a phone number that does not exist, a policy that was never written). Fluent and confident is not the same as accurate.

The architecture behind nearly every modern chatbot is the **transformer**. Unlike older left-to-right systems, a transformer considers every word in the input in relation to every other word at once, which keeps a generated message coherent from opening to sign-off, using the same name, role and manager throughout.

## 💬 2. Talking to a general-purpose agent

The lab provides a general-purpose LLM agent called **ELF** (Everyday Language Friend) to demonstrate these concepts directly.

![Agent interface](images/01-agent-interface.png)

- Asking ELF to write a short out-of-office message for the Christmas period produced a fully formed, naturally structured email. This is next-token prediction in practice: the output matches the pattern of thousands of similar professional messages, without real understanding of the request.
- Asking ELF how next-token prediction works, it explained the mechanism and closed with "one token at a time", summarising the generation loop: read everything so far, predict the next token, repeat.

## 📧 3. LLM-assisted phishing analysis

**AIDE** (AI Investigation and Detection Engine) is the SOC assistant, configured for phishing and threat analysis. After priming it with a short instruction describing the task, the sample phishing email that tricked the town was pasted in as plain text:

```
From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team
```

AIDE correctly flagged the email as phishing and broke down why:

- **Sender address mismatch:** the sender domain `warevile.thm` is missing a letter compared to the legitimate `wareville.thm`, a classic **typosquatting** technique.
- **Suspicious link:** the button points to `https://tbfc-holiday-2026.thm/confirm`, a domain that does not match the sender's domain at all.
- **Urgency pressure:** the "before this Friday" deadline is a standard tactic to get the target to click before thinking.

This is a trivial example, but the approach scales: an LLM can triage a large volume of suspicious emails far faster than a human analyst, which is why mature security teams use LLMs to automate the first pass of email and alert investigation.

## 🔬 4. LLM-assisted security research

The second use case was **multi-stage prompting** for research on an unfamiliar topic: securing the town harbour, flagged as the attackers' likely next target. Instead of jumping straight to "how do I secure it", the harbour was explored step by step:

1. **What is the harbour?** AIDE described a 150-year-old dock beside the lighthouse, used for passenger boats, fishing and cargo shipments (including Christmas deliveries).
2. **What services are most critical to protect?** AIDE named three: an old, largely unmonitored lighthouse sensor that guides boats to shore; a cargo tracking system holding customer names, addresses and delivery details; and a public booking website with a staff login page.
3. **How can attackers exploit each of them?** The lighthouse sensor could be remotely misconfigured or disabled, endangering boats. The cargo system could be breached for personal data theft or shipment tampering. The booking site could be hit with common web vulnerabilities (SQL injection, weak authentication) to pivot into the harbour network.

This broad-to-narrow approach builds enough background to actually **evaluate** the answers instead of blindly trusting them, which matters because an LLM can hallucinate convincingly at any step.

Going one level deeper into securing the lighthouse sensor, AIDE asked two clarifying questions (the sensor model, and whether a `PQ-08` programmer console was available) before giving concrete hardening steps:

1. Connect the `DHT-058M` sensor to the `PQ-08` programmer console with the appropriate cable.
2. Open the console terminal and type `config security` to enter the security configuration mode.
3. Set the security values: `action_on_config_change=alarm`, `require_authentication=yes` (and one more value, redacted in the screenshot).
4. Run `passwd enable` and create a strong password.

![AIDE hardening instructions, part 1 (one line redacted)](images/02-aide-lighthouse-instructions-part1.png)

![AIDE hardening instructions, part 2](images/03-aide-lighthouse-instructions-part2.png)

These settings alarm on any attempt to change the sensor configuration, require authentication before access and lock the device down with a password. Applying them returned a flag confirming the sensor was secured (redacted).

---

## 🧾 Indicators

Taken from the phishing sample analysed by the assistant (defanged):

| Type | Value |
|------|-------|
| Sender domain | `warevile[.]thm` (one letter missing from the real domain) |
| Link | `tbfc-holiday-2026[.]thm/confirm` |
| Pressure phrase | "before this Friday" |
| Personalisation | Recipient name in the greeting, HR team sign-off |

## 🧭 MITRE ATT&CK mapping

| Technique | ID | Where |
|-----------|----|-------|
| Phishing: Spearphishing Link | T1566.002 | The sample email with a confirmation link |
| Masquerading: Match Legitimate Name or Location | T1036.005 | Typosquatted sender domain |
| Acquire Infrastructure: Domains | T1583.001 | Lookalike and link domains |
| Obtain Capabilities: Artificial Intelligence | T1588.007 | LLM used to generate personalised email at scale |

## 💡 Lessons learned

- An LLM predicts the statistically likely next word and does not verify facts, which is why hallucination is a fundamental property of the technology rather than a simple bug.
- The same transformer technology behind everyday assistants can generate large volumes of convincingly personalised phishing in a fraction of the time a human would need.
- LLMs are also a force-multiplier for defenders: fast first-pass triage of suspicious emails and rapid research into unfamiliar systems before making security decisions.
- **Multi-stage prompting** (build context first, then ask for the final answer) gives better-grounded results and makes a hallucinated answer easier to spot than one blunt question.
- Never act on an LLM's output blind. Overtrusting AI output without understanding the subject is a real operational risk.

## 🧰 Tools used

- ELF: general-purpose LLM agent (conversational demo)
- AIDE: LLM agent configured for phishing and security analysis

---

<div align="center">

**exploitcartel ⚡ trust the model, verify the output**

</div>
