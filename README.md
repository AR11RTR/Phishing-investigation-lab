# Phishing-investigation-lab

## Summary: 
A user reported a suspicious "urgent verification" email. and I investigated it end-to-end as a tier 1 SOC analyst would.

## Scenario: 
A user reported a suspicious email claiming to be from Binance, saying their account information had expired and withdrawals were disabled. I investigated it end to end as a tier one SOC analyst would, to decide whether it was phishing and what to recommend.

## Tools used:
* Visual Studio Code and Notepad - to inspect the raw email.
* jimwangzx/email/sample_003.eml - phishing pot repository for the sample phishing email
* VirusTotal, Whois.com, URLscan.io - OSINT tools for domain and URL analysis

## Investigation steps:
1. Obtained a sample phishing email from the phishing-pot repository and saving it as an EML file, treating it as hostile and only viewing it in a plain text editor.
2. Reviewed the headers. Checked the FROM address, REPLY-TO, and RETURN-PATH.
3. Verified the email authentication. SPF and DKIM returned none, DMARC failed.
4. Read the body and noted the social engineering indicators: urgency, a threat to disable withdrawals, and a generic greeting.
5. Extracted the link from HTML by searching for 'href', and noted the domain, zzdzw.com, without visiting it.
6. Checked zzdzw.com on virustotal. One security vendor flagged it as malicious whereas the rest found it as clean. Low detection, so not enough on its own to decide.
7. Ran a whois.com lookup on zzdzw.com. The domain was registered on 25 May 2025 through the registrar Gname. The registrant's country is listed as China but owner details are otherwise hidden.
8. Conduct a URL scan using urlscan.io. This URL scan showed the landing page hosting adult content, unrelated to Binance, which further supports the phishing verdict.

## Findings: 
* The FROM address claims to be Binance, but the email failed authentication. SPF and DKIM both returned none, so there was no proof it came from Binance's servers. DMARC failed. This strongly suggests the sender address was spoofed.

* Body: urgent language, saying account information has expired and withdrawals are disabled. Prompting urgency. 
Generic greeting, no real name. Those are social engineering indicators

* Link: the button points to zzdzw.com which has nothing to do with Binance.

* Domain Reputation: VirusTotal showed one vendor flagging the domain as malicious with most others clean. Low detection, so not conclusive on its own

* Domain age and ownership: WHOIS shows the domain was registered on 25 May 2026 through Gname. The registrant country is listed as China.

* Observation: The registrant country is China, while the web server is hosted in the United States. This is common and doesn't point to who is behind this phishing attempt.

* Landing page: URLScan showed the page loading adult content with no connection to Binance, which supports the phishing verdict.


## Verdict: 
Phishing. The email impersonated Binance but the link points towards an unrelated domain. The sender failed authentication. SPF and DKIM returned none while DMARC failed.

## Recommendations: 
Delete the email and tell the user not to click anything. Block the sender and the domain zzdzw.com at the email gateway and web filer. Verify if anyone else received it or clicked it and remind staff to report suspicious emails and check sender's domain before trusting a message.
