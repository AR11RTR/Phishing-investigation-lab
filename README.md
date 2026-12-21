# Phishing-investigation-lab

Summary: a user reported a suspicious "urgent verification" email. and I investigated it end-to-end as a tier 1 SOC analyst would.

Scenario: COMING SOON!

Tools used: COMING SOON!

Investigation steps: COMING SOON!

Findings: 
The FROM address claims to be Binance, but the email failed authentication. SPF and DKIM both returned none, so there was no proof it came from Binance's servers. DMARC failed. This strongly suggests the sender address was spoofed.

Verdict: COMING SOON!
