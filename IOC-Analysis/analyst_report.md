# Analyst Report — Fictional Phishing Training Email

## Case details
- Case type: Email security review (training exercise)
- Message: `Sample-Email/sample_phishing_email.txt`
- Data source: Synthetic sample created for this portfolio
- Assessment: Suspicious training scenario; not a real-world incident

## Observable indicators
| Indicator | Observation | Analyst note |
|---|---|---|
| Sender | `notice@example.invalid` | Reserved example domain |
| Reply-To | `support@example.invalid` | Compare with sender and expected organization |
| URL | `hxxps://account-review.example.invalid/login` | Defanged fictional URL; do not visit |
| Subject | Urgent account review | Urgency can be a social-engineering signal |

## Authentication review checklist
The sample does not contain real authentication results. In an actual investigation, record:
- SPF: pass / fail / softfail / neutral / none
- DKIM: pass / fail / none
- DMARC: pass / fail / none
- Header alignment and sending infrastructure observations

Do not invent authentication outcomes when the original headers are unavailable.

## Investigation steps
1. Obtain the original email as an `.eml` file from an authorized source.
2. Review From, Reply-To, Return-Path, and Received headers.
3. Record SPF, DKIM, and DMARC results exactly as reported.
4. Defang and inspect URLs using approved reputation tools.
5. Check whether the message was expected and whether other recipients received it.
6. Preserve evidence and escalate according to the organization's process.

## Recommended handling
Do not click the link or reply to the sender. Report the message through the organization's phishing-reporting process. If a recipient entered credentials, promptly notify the security team and follow the organization's account-compromise procedure.

## Analyst conclusion
This fictional sample demonstrates suspicious characteristics for practice. It is not sufficient to claim a confirmed phishing incident.
