# Phishing Email Analysis

## Project overview
A defensive learning project demonstrating a repeatable workflow for reviewing a suspicious email, inspecting its headers and URLs, and documenting indicators that require further validation.

**Lab notice:** This repository contains a fictional training scenario. The sample sender, domains, URLs, and IP addresses are reserved examples and are not evidence of a real phishing campaign.

## Objectives
- Review sender and reply-to information.
- Understand SPF, DKIM, and DMARC authentication results.
- Inspect URLs safely without opening suspicious links.
- Record indicators of compromise (IOCs) and analyst observations.
- Recommend safe reporting and escalation steps.

## Tools and concepts
- Email message headers
- MXToolbox (for authorized, safe domain checks)
- VirusTotal (for reputation checks; do not submit confidential files)
- urlscan.io (for safe URL investigation; consider privacy before submitting)
- SPF, DKIM, DMARC

## Repository structure
```text
Phishing-Email-Analysis/
├── README.md
├── Sample-Email/
│   └── sample_phishing_email.txt
├── IOC-Analysis/
│   └── analyst_report.md
└── Screenshots/
    └── README.md
```

## Investigation workflow
1. Preserve the original message and note when and where it was received.
2. Compare the display name, From address, Reply-To address, and sending domain.
3. Review the Received chain and authentication results.
4. Inspect links by extracting the URL text; do not click unknown links.
5. Check domain and URL reputation using approved tools and safe handling procedures.
6. Assess context, urgency, unexpected attachments, and requests for credentials or payment.
7. Document evidence, confidence, and recommended response; escalate according to policy.

## Important limitations
- A failed SPF, DKIM, or DMARC result is not by itself proof of phishing.
- A clean reputation result does not prove a URL or sender is safe.
- Never upload confidential email, personal data, or internal attachments to public analysis services without authorization.

## Disclaimer
For defensive education only. Do not interact with live malicious infrastructure.
