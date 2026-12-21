# Phishing-investigation-lab

Summary: a user reported a suspicious "urgent verification" email. and I investigated it end-to-end as a tier 1 SOC analyst would.

Scenario: COMING SOON!

Tools used: COMING SOON!

Investigation steps:
1. Obtained a sample phishing email from the phishing-pot repository and saving it as an EML file, treating it as hostile and only viewing it in a plain text editor.
2. Reviewed the headers. Checked the FROM address, REPLY-TO, and RETURN-PATH.
3. Verify the email authentication. SPF and DKIM returned none, DMARC failed.
4. Read the body and noted the social engineering indicators: urgency, a threat to disable withdrawals, and a generic greeting.
5. Extracted the link from HTML by searching for 'href', and noted the domain, zzdzw.com, without visiting it.
6. Checked zzdzw.com on virustotal. One security vendor flagged it as malicious whereas the rest found it as clean. Low detection, so not enough on its own to decide.

Findings: 
* The FROM address claims to be Binance, but the email failed authentication. SPF and DKIM both returned none, so there was no proof it came from Binance's servers. DMARC failed. This strongly suggests the sender address was spoofed.

* Body: urgent language, saying account information has expired and withdrawals are disabled. Prompting urgency. 
Generic greeting, no real name. Those are social engineering indicators

* Link: the button points to zzdzw.com which has nothing to do with Binance.

Verdict: Phishing. The email impersonated Binance but the link points towards an unrelated domain. The sender failed authentication. SPF and DKIM returned none while DMARC failed.
