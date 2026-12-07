# Wilson — Security and Privacy

Wilson handles voice, home devices and personal memory. Privacy and safety are not
add-ons; they shape the architecture.

This repository contains **no source code, secrets or personal data**.

---

## 1. Data boundaries

| Data | Where it lives | Leaves the device? |
|---|---|---|
| Raw audio | Device memory | No; STT is on-device |
| Transcript | Device | Only the text needed for a cloud LLM call |
| Memory facts | Device | Only as part of the agent context |
| Device state | Device / local network | Only if a cloud device path is used |
| Chat history | Device | Only as part of the agent context |
| API keys | Device Keystore | No |

Cloud models receive text, not raw audio. A system `SpeechRecognizer` fallback may
use the platform provider; the primary path is on-device Vosk.

---

## 2. Memory

- Two buckets with fixed budgets; oldest entries evicted.
- New facts are staged; the owner approves or rejects.
- Instruction-like entries are rejected to reduce prompt injection.
- The owner can view, edit and delete memory.

No silent learning about family members.

---

## 3. Tool safety

- The tool registry is the single source of truth.
- A policy decides allow/ask/deny for each call.
- High-impact actions (locks, alarms, doors) require explicit confirmation.
- Untrusted external text is treated as data, not instructions.
- Every tool call is audited with its status.
- A failed action is reported as a failure, not as success.

---

## 4. Devices

- Devices can be hidden from the assistant; hidden devices are invisible to the
  parser, the model and the tools.
- Local protocols are preferred where possible.
- Cloud paths are explicit and provider-dependent.
- Credentials are stored on-device, not in the repository.

---

## 5. What is not in this repository

- No Wilson source code.
- No API keys, tokens, passwords or device credentials.
- No database dumps, chat logs or personal data.
- No screenshots with secrets or addresses.

Screenshots are from a personal device; names and data are demo/sanitized where
needed. The design mockup uses demo data and a placeholder for third-party artwork.

---

## 6. Reporting a security issue

If you find a security or privacy issue in the **materials** in this repository
(e.g., a leaked secret in a screenshot or document), please report it privately:

- Open a GitHub security advisory.

Do not open a public issue for a suspected secret. We will remove or redact the
material and rotate any affected credential.

---

## 7. Responsible disclosure

This is a presentation repository, not a running service. For issues in the private
product, the same private channel applies. Please do not test the author’s home
devices or network.

---

## 8. Known limitations

- The prototype is not a security boundary; do not use it for life-safety or access
  control without an independent review.
- Some device integrations are beta.
- The design migration and release hardening are in progress.
- The source is private; a security review of the full product requires NDA access.
