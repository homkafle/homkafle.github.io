---
layout: post
title: "The Attacker Arrived: What the Late-2026 AI Attack Wave Means for Your Business"
categories: [Artificial Intelligence, Security]
tags: [ai-security, llm-security, agentic-ai, attacker, arrived, what, october, december, attack, wave]
fullview: false
description: "National agencies say the late-2026 AI attack wave uses old weaknesses at new speed. Here is what a small business should do in the next week and in the next 30 days."
comments: false
---

National cyber agencies in the United States, the United Kingdom and the European Union published advisories about AI-assisted attacks this winter [\[1\]](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)[\[2\]](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)[\[3\]](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union)[\[4\]](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks). The techniques are not new [\[5\]](https://cert.europa.eu/blog/close-the-doors-before-the-break)[\[1\]](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)[\[6\]](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks). The speed is new [\[5\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). That difference should shape how you spend the next ninety days.

An internet-facing system is any machine your business exposes to the open internet, such as a web login page. That phrase shows up in almost every incident report I read.

The US Cybersecurity and Infrastructure Security Agency (CISA) published an advisory. The European Union Agency for Cybersecurity (ENISA) and the UK National Cyber Security Centre (NCSC) also published advisories [\[1\]](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)[\[3\]](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union)[\[4\]](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks). US authorities date their advisory from at least October, but the British agency saw the rise in September [\[7\]](https://www.ic3.gov/PSA/2026/PSA261205)[\[4\]](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks). The European Union's cyber response team says it has handled rising AI-driven incidents since October [\[8\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). So 'October-December wave' is shorthand. It is not a clean start.

One vendor, Group-IB, tracked 54 organisations from August 2026 [\[9\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/). That count rests on attacker infrastructure, not victim-confirmed breaches [\[9\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/).

## What the advisories say

The NCSC says the weaknesses attackers use are neither new nor novel [\[6\]](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks). The European Union's cyber response team says the techniques are not new, and only the speed and scale are [\[5\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). CISA says AI attack frameworks do not change attacker tactics, and they do add speed and reach [\[1\]](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks). Unit 42 at Palo Alto Networks reports that these frameworks exploit the same gaps in basic security practices, just faster [\[10\]](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/). Rapid7 describes the change as more throughput per operator, not new technique [\[11\]](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/).

The European Union's response team lists what analysts find: a default password, a forgotten internet-facing application, an unused account that still works [\[12\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). The same list includes misplaced access tokens. It also includes a misconfigured data interface and an internal application that someone exposed by mistake [\[12\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). Misconfiguration is not the whole story.

Verizon's 2025 report put credential abuse at 22% of breaches; its 2026 report put vulnerability exploitation first at 31% and cut credentials to 13% [\[13\]](https://research.empiricalsecurity.com/research/dbir-confirms-the-new-bottleneck-in-security)[\[14\]](https://blog.qualys.com/qualys-insights/2025/04/22/the-verizon-2025-data-breach-investigations-report-dbir-six-trends-you-cant-ignore). Mandiant's incident work puts exploitation at 32% of intrusions [\[15\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026). Unit 42 says vulnerable web applications opened the door in nearly 1 in 10 campaigns it tracked [\[10\]](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/).

ENISA says AI now finds vulnerabilities at scale [\[16\]](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union). It turns published patches into working exploits [\[16\]](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union). Speed is where the numbers turn sharp. The European Union's response team describes thousands of actions in a matter of hours [\[17\]](https://cert.europa.eu/blog/close-the-doors-before-the-break). CrowdStrike's monitoring data shows the fastest tasks finding a high- or critical-severity flaw within **11 minutes** to 2.5 hours of task creation [\[18\]](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/). A password spray tries one common password across many accounts; one 11-minute spray locked 129 of 135 accounts at a single organisation [\[19\]](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/).

Group-IB recovered logs of an AI agent, which is software that can take actions on its own, inside a financial company [\[20\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/). The agent spent 54 hours there [\[20\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/). It reached 15.6 million records [\[20\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/). Group-IB says most evidence comes from attacker infrastructure and the agent's own logs, not victim-confirmed records [\[21\]](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/).

CrowdStrike counted about **290 organisations** in almost 60 countries as targets of one campaign [\[22\]](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/). That is one campaign's target list, not a count of broken businesses [\[22\]](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/). Orange Cyberdefense says small and medium-sized businesses were 48% of known extortion victims in the year to September 2026 [\[23\]](https://newsroom.orange.com/security-navigator-2027-ai-makes-cybercrime-cheaper-and-faster-business-extortion-victims-surge-and-trust-becomes-the-new-target/?lang=eng). That is the share of known extortion victims on extortion websites, not a victim count for this wave [\[23\]](https://newsroom.orange.com/security-navigator-2027-ai-makes-cybercrime-cheaper-and-faster-business-extortion-victims-surge-and-trust-becomes-the-new-target/?lang=eng).

Reporters found precise victim counts near impossible [\[24\]](https://www.aol.com/articles/lot-more-break-ins-responders-111739000.html). One independent timeline found published counts for a single tool differing by a factor of eight [\[25\]](https://arxiv.org/abs/2612.11607). Microsoft's 12,551 figure counts publicly reachable servers, and the company warns those counts are not victims [\[26\]](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/)[\[27\]](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/).

Reco scanned about 20,000 addresses over 14 weeks [\[28\]](https://www.reco.ai/blog/hunting-artex-what-reco-found). It found zero confirmed compromises [\[28\]](https://www.reco.ai/blog/hunting-artex-what-reco-found). Unit 42's scan data shows a 113% rise in detectable attack-framework servers, which is also not a victim count [\[29\]](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/).

So how smart are these attackers? Less than the headlines imply. Rapid7's review of one operator's working files describes a human-directed, automation-heavy operation [\[30\]](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/). Unit 42 tells defenders not to assume that all attacks are fully autonomous [\[31\]](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/). Microsoft recovered chat logs that show agents misunderstand instructions, fabricate results and miss the outcomes their operators expect [\[32\]](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/).

Mandiant declines to call 2025 the year breaches were a direct result of AI [\[33\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026). The Cloud Security Alliance warns against crediting AI alone for the compression [\[34\]](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-compressed-attack-timeline-capability-d/). Orange Cyberdefense counted 18 cases where AI decided and carried out steps, up from one a year earlier [\[35\]](https://newsroom.orange.com/security-navigator-2027-ai-makes-cybercrime-cheaper-and-faster-business-extortion-victims-surge-and-trust-becomes-the-new-target/?lang=eng).

## The gaps attackers count on

The uncomfortable finding is how far ordinary firms sit from even basic security practices [\[36\]](https://secureframe.com/blog/2026-verizon-dbir-insights)[\[37\]](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks). Verizon's 2026 Data Breach Investigations Report puts the median patch time for a known-exploited flaw at **43 days** [\[36\]](https://secureframe.com/blog/2026-verizon-dbir-insights). That is far too long.

Only 26% receive a full fix within the measured window, down from 38% [\[36\]](https://secureframe.com/blog/2026-verizon-dbir-insights). Even the best close only 30-40% in week one [\[38\]](https://secureframe.com/blog/2026-verizon-dbir-insights). Sophos puts the median gap from advisory or patch to real exploitation at 322 days [\[39\]](https://www.sophos.com/en-gb/blog/stopping-real-world-attacks-lessons-for-business-leaders-from-the-2026-cyber-frontline). Mandiant's M-Trends 2026 report estimates a mean of -7 days for 2025 investigations, a different measure and period [\[40\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026).

An independent re-analysis measured flaw publication to CISA known-exploited listing: medians of 21.5, 26 and 15 days for 2024 to 2026 [\[41\]](https://brandefense.io/blog/kev-days-from-cve-publication-to-listing/). That measures listing lag, not time to exploitation. The same analysis declines to claim a trend from those medians [\[42\]](https://brandefense.io/blog/kev-days-from-cve-publication-to-listing/). One figure is a median from Sophos incident cases; the other is an estimated mean from a different report and period [\[40\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)[\[39\]](https://www.sophos.com/en-gb/blog/stopping-real-world-attacks-lessons-for-business-leaders-from-the-2026-cyber-frontline). The wave hunts the fast tail. A 322-day median hides that tail.

Multi-factor authentication (MFA) asks for a second proof beyond the password, such as a code or a hardware key. Rapid7's incident caseload found valid accounts without MFA behind 43.9% of incidents [\[43\]](https://www.rapid7.com/blog/post/tr-accelerating-attack-cycle-2026-global-threat-landscape-report/). Sophos saw no MFA at all in 59% of the cases it handled [\[44\]](https://www.sophos.com/en-us/press/press-releases/sophos-active-adversary-report-2026-identity-attacks-dominate-as-threat-groups-proliferate). Microsoft puts 97% of identity attacks down to password guessing, and a joint university study measured MFA cutting compromise risk by **99.22%** [\[45\]](https://expertinsights.com/news/97-of-identity-attacks-involve-passwords-says-microsoft)[\[46\]](https://arxiv.org/abs/2305.00945).

CISA's small-business guidance tells firms to aim for a phishing-resistant method [\[47\]](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/require-multifactor-authentication). Phishing-resistant means a hardware key or passkey. Some MFA forms fall to a fake login page [\[48\]](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-278a). Use hardware keys instead [\[48\]](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-278a).

Stale accounts are common: Varonis found them in **88%** of surveyed organisations [\[49\]](https://www.varonis.com/blog/state-of-data-security-report). That is prevalence, not proof of causation. GitGuardian counted 28.65 million new passwords, keys and tokens that developers left in public code last year [\[50\]](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/). Over 64% of secrets that worked in 2022 still worked in January 2026 [\[50\]](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/). CISA and the US National Security Agency (NSA) recommend time-bound access instead of standing administrator rights [\[51\]](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-237a)[\[52\]](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-237a).

Endpoint detection is software on each laptop and server that flags hostile activity. N-able's monitoring data shows **50%** of attacks reaching critical stages without triggering endpoint controls [\[53\]](https://www.n-able.com/blog/where-modern-cyberattacks-actually-start). Only 41% of surveyed US small businesses use endpoint protection [\[54\]](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks). Mandiant notes that routers and other network devices usually lack this monitoring data [\[55\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026).

Logging records who signed in, what they changed and when. Mandiant could not determine the entry point in **34%** of the 2024 intrusions it handled, and it links that to logging gaps [\[56\]](https://www.helpnetsecurity.com/2025/04/24/understanding-2024-cyber-attack-trends/)[\[57\]](https://www.helpnetsecurity.com/2025/04/24/understanding-2024-cyber-attack-trends/). CISA calls logging and monitoring critical for spotting intrusions in time [\[58\]](https://www.cisa.gov/audiences/state-local-tribal-and-territorial-government/secure-us-sltt/use-logging-government-systems). The NCSC says you must analyse your logs [\[59\]](https://www.ncsc.gov.uk/collection/10-steps/logging-and-monitoring). Storing them is not enough [\[59\]](https://www.ncsc.gov.uk/collection/10-steps/logging-and-monitoring). The NCSC advises keeping the most important logs for at least six months [\[60\]](https://www.ncsc.gov.uk/collection/10-steps/logging-and-monitoring).

CISA's ransomware guide argues for a year [\[61\]](https://www.cisa.gov/stopransomware/ransomware-guide). A second framework asks for 90 days [\[62\]](https://cas.docs.cisecurity.org/en/latest/source/Controls8/). Mandiant says 90-day retention leaves firms blind to long intrusions [\[63\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026). Some intrusions last **nearly 400 days** [\[63\]](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026).

Cloud data-access logs often stay off by default [\[64\]](https://labs.cloudsecurityalliance.org/research/csa-research-note-cloud-logging-defense-evasion-20260610-csa/). Auditing must be on before the attack [\[65\]](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants). Otherwise, the record will not exist [\[65\]](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants). The NCSC also tells you to protect logs from deletion [\[66\]](https://www.ncsc.gov.uk/collection/cloud/using-cloud-services-securely/using-a-cloud-platform-securely). Cloud providers commonly keep audit logs for 90 days or less by default, and some audit logs sit in higher-tier subscriptions [\[67\]](https://labs.cloudsecurityalliance.org/research/csa-research-note-cloud-logging-defense-evasion-20260610-csa/)[\[68\]](https://securityboulevard.com/2025/04/mandiants-2025-m-trends-report-highlights-saas-security-as-a-significant-source-of-risk/).

The power to contain an attack is the weakest-evidenced item on my list. Practitioner guidance says to decide in advance who may isolate a machine and revoke a password [\[69\]](https://www.jefflawler.net/post/ir-policies-when-considering-cia)[\[70\]](https://www.csoonline.com/article/4200141/the-containment-paradox-why-your-ransomware-playbook-has-the-wrong-people-in-charge.html). Waiting for the owner's confirmation lets damage grow [\[71\]](https://www.csoonline.com/article/4200141/the-containment-paradox-why-your-ransomware-playbook-has-the-wrong-people-in-charge.html). A vendor blog gives the example of detecting an intrusion in five minutes and taking an hour to approve containment [\[72\]](https://threatscene.com/blog-update/the-first-hour-of-a-cyber-incident-who-authorises-the-response/). It cites a survey in which legal and communications involvement slows decisions, so treat this as an illustration, not a measured finding [\[72\]](https://threatscene.com/blog-update/the-first-hour-of-a-cyber-incident-who-authorises-the-response/).

In its latest binding directive, CISA sets deadlines of **3, 14 or 60 days**, or deferral to the next upgrade [\[73\]](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)[\[74\]](https://labs.cloudsecurityalliance.org/research/csa-research-note-cisa-bod-26-04-risk-based-vulnerability-re/). The 3-day tier covers only exposed flaws that an attacker can exploit automatically and that would cause total loss [\[75\]](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk). CISA revoked its older 15-day and 30-day rules for internet-accessible systems [\[76\]](https://www.cisa.gov/news-events/directives/bod-19-02-vulnerability-remediation-requirements-internet-accessible-systems-revoked). Australia's Essential Eight framework asks for 48 hours on critical flaws in online services, or where a working exploit exists [\[77\]](https://learn.microsoft.com/en-us/compliance/anz/e8-patch-app). That is a benchmark. I treat it as an aim, not a rule for a firm with one IT person.

Half of small firms rely on an untrained staff member or the owner for security [\[37\]](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks). Only 34% of surveyed small-business owners have a formal incident response plan [\[54\]](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks).

## The newest door is the one your staff opened

<!-- IMAGE_PROMPT id="IMG-001" generator="ideogram4|dalle3"
Technical attack flow diagram for a security/AI practitioner blog post about late-2026 AI-assisted attacks and the business security gaps they exploit.

Attack flow of a staff-used AI tool reaching company accounts: a staff member connects an unapproved third-party AI tool, the tool holds an app permission that keeps working after a password reset, and that permission reads company email and files; only revoking the permission stops it. depicting Staff Member (neutral), Third-Party AI Tool (malicious), App Permission (malicious), Password Reset (neutral), Company Email (trusted), Company Files (trusted), Revoke Permission (trusted, amber highlight).
Three horizontal zones stacked top to bottom: Staff Workspace (top) containing Staff Member on the left, AI Tool in the center, Password Reset on the right; Permission Layer (middle) containing App Permission in the center; Company Accounts (bottom) containing Company Email on the left, Company Files in the center, Revoke Permission on the right highlighted with a thick amber outline.
Solid dark navy arrow from Staff Member to AI Tool labeled "Uses tool". Red dashed arrow from AI Tool to App Permission labeled "Grants access". Red dashed arrow from App Permission to Company Email labeled "Reads data". Red dashed arrow from App Permission to Company Files labeled "Reads data". Red dashed arrow from App Permission to Password Reset labeled "Survives reset". Solid dark navy arrow from Revoke Permission to App Permission labeled "Stops access".
Label each node with short 1–4 word text: "Staff Member", "AI Tool", "Password Reset", "App Permission", "Company Email", "Company Files", "Revoke Permission".

Flat design vector illustration, clean educational technical diagram, crisp geometric shapes,
editorial minimalist design, uniform line weight, no decorative elements, no texture, no noise.

Uniform flat lighting. No shadows, no highlights, no gradients, no glows, no bevels.

4:3 composition (1200x900px). Generous white space on all margins.
3 clearly labeled zones arranged top to bottom: "Staff Workspace", "Permission Layer", "Company Accounts".

Diagram background #F4F7FA off-white.
Trusted/safe zone fills #E3F8F5 pale teal with border #00ACC1 teal.
Attacker/malicious zone fills #FFF0F0 pale red with border #F44336 red.
Neutral node fills #EEF2F6 light gray with border #263547 dark navy.
Normal flow arrows #1A2B3C dark navy solid lines.
Attack/malicious flow arrows #F44336 red dashed lines.
Critical highlight #FFB300 amber.
All text labels #1A2B3C dark navy, clean sans-serif, 1–4 words per label.

Negative prompt: photorealistic, realistic photography, camera photo, film grain,
3D CGI render, volumetric lighting, ray tracing, lens flare,
bokeh, depth of field blur, cluttered background,
decorative pattern, watermark, gradient fills, bevel, emboss,
drop shadow, glossy texture, noise, distorted shapes,
blurry, pixelated, low quality,
human faces, human hands, anime, cartoon, comic style,
rough sketch, hand-drawn lines
-->
![Diagram showing how an unapproved AI tool used by a staff member holds an app permission that survives a password reset and reads company email and files, with revoking the permission as the only stop.](/assets/media/shadow-ai-app-permission-flow.jpeg)
*An unapproved AI tool can hold a permission that survives a password reset and keeps reading company email and files*


Shadow AI means AI tools that staff use without approval and outside IT oversight [\[78\]](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai). Survey figures run from **31% to 80%** [\[79\]](https://www.upguard.com/press/new-research-from-upguard-reveals-68-of-security-leaders-admit-to-unauthorized-ai-usage)[\[80\]](https://www.blackfog.com/blackfog-research-shadow-ai-threat-grows/)[\[78\]](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai)[\[81\]](https://www.deloitte.com/uk/en/about/press-room/british-workers-spend-one-billion-pounds-of-their-own-money-on-gen-ai-for-work.html). They mix populations and question wordings, not one clean uncertainty range. The 31% counts AI users who say they use it without their employer's knowledge [\[81\]](https://www.deloitte.com/uk/en/about/press-room/british-workers-spend-one-billion-pounds-of-their-own-money-on-gen-ai-for-work.html). A vendor press release supplies the 80%, from 8 out of 10 employees [\[79\]](https://www.upguard.com/press/new-research-from-upguard-reveals-68-of-security-leaders-admit-to-unauthorized-ai-usage). Several of those surveys come from vendors, so treat the range as a signal, not a census [\[79\]](https://www.upguard.com/press/new-research-from-upguard-reveals-68-of-security-leaders-admit-to-unauthorized-ai-usage)[\[80\]](https://www.blackfog.com/blackfog-research-shadow-ai-threat-grows/).

In April 2026, an employee at Vercel used a third-party AI tool, and Vercel's own bulletin names that tool as the incident's origin [\[82\]](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident.md). Reporting describes the tool as a consumer browser extension that the employee adopted himself [\[83\]](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html).

That tool held an Open Authorization (OAuth) token, a permission slip that lets an app read data without a password [\[83\]](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html). A token like that keeps working after a password reset or MFA change [\[84\]](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)[\[85\]](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html)[\[86\]](https://proton.me/business/blog/infostealers-business-ai-logins). Revoking the app's permission cuts that access [\[85\]](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html). Resetting a password alone leaves an attacker's session live [\[86\]](https://proton.me/business/blog/infostealers-business-ai-logins). Microsoft tells administrators to search consent records for these grants [\[87\]](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants). It calls weekly review best practice for organisations with many apps and a large user base [\[88\]](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants).

A 2025 industry study found one in five organisations reporting a breach tied to shadow AI, and only 37% with policies [\[89\]](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls). Among organisations with an AI-related breach, **97%** lacked AI access controls [\[90\]](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls). Only 34% audit for unsanctioned AI use [\[91\]](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls).

Blocking links to company email will not stop this, because staff can paste company data into a browser tool directly [\[83\]](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html)[\[92\]](https://www.abc.net.au/news/2025-10-06/data-breach-northern-rivers-resilient-homes-program-chatgpt/105855284). In one 2025 case, a former contractor uploaded flood victims' data to ChatGPT, a leak rather than an intrusion [\[92\]](https://www.abc.net.au/news/2025-10-06/data-breach-northern-rivers-resilient-homes-program-chatgpt/105855284). Inventory first. The NCSC says you cannot manage what you do not know [\[93\]](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai). The US National Institute of Standards and Technology's AI Risk Management Framework calls for mechanisms to inventory AI systems [\[94\]](https://www.stigviewer.com/controls/ai-rmf/GOVERN%201.6).

A card-industry security council asks for an AI inventory, a bill of materials and a policy on shadow AI [\[95\]](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/). A bill of materials lists the software parts in each AI tool. A widely used AI risk list recommends a central registry of models in production [\[96\]](https://raw.githubusercontent.com/OWASP/www-project-top-10-for-large-language-model-applications/main/2_0_vulns/LLM10_UnboundedConsumption.md). None of these guides argues for buying an AI security product first; that is my advice, not a finding [\[93\]](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai)[\[94\]](https://www.stigviewer.com/controls/ai-rmf/GOVERN%201.6)[\[95\]](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/).

## Do this next week

- Write down every web address and login page your business exposes to the internet.
- Ask your IT provider or an outside scanner for an external list of exposed systems.
- Require login pages, remote access, remote desktop, appliances and cloud portals on that list.
- Compare it against the list from memory.
- Shut down test servers, demo systems and old applications that nobody still owns.
- Change default passwords on cameras, routers, printers and published software today.

- Ask your IT provider to list every patch it has deferred, and why.
- Turn on MFA for email, remote access and every administrator account.
- Ask your IT provider which old email sign-in methods skip MFA.
- Block those methods.
- Confirm smart lockout is on so one spray cannot lock out all staff.
- Remove standing administrator rights from daily accounts.

- Give each admin a separate admin account they never use for email.
- Ask your IT provider about just-in-time admin tools or Windows Local Administrator Password Solution.
- Disable accounts for former staff and contractors on their last day.
- Remove app permissions, email forwarding rules and active sessions for a leaver.
- Turn on sign-in logs and administrator action logs.

- Check the default retention for your email and cloud logs.
- Ask your provider to forward those logs to separate storage.
- Keep those logs for six months.
- Test that you can find sign-in logs and blocked logins from last week.

- Sign the user out everywhere after removing an app.
- Reset the password and review other apps the user approved.
- Review which apps can reach your email and file accounts each week.
- List every AI tool staff use, the accounts it can reach and the data it holds.
- Give two named people the right to isolate a machine.
- Let them disable an account without asking.

## Your first 30 days

- Ask staff which AI tools they use and which tasks they need them for.
- Add an AI use policy that names approved tools, banned data and a reporting contact.
- State in that policy which data must never go into any AI tool.
- Turn off staff self-approval of third-party apps.
- Search your email admin log for staff who gave an app mailbox access last year.

- Delete accounts that no one can justify.
- Review stale accounts each quarter.
- Replace text-message codes with hardware keys for email and administrator logins.
- Publish a one-page list of systems you will patch within one day.
- Ask your internet provider to patch the router you rent from them.

- Ask your IT provider which systems have endpoint detection.
- Ask who reviews alerts at night.
- Arrange managed monitoring if nobody reviews alerts outside office hours.
- Confirm a copy of critical data stays offline or immutable.
- Restore one file to prove it works.
- Check a compromised account cannot delete it.

- Move long-term logs to storage that staff cannot delete or change.
- Write an incident card with names, phone numbers and the order of calls.
- Rehearse one 30-minute drill to stop an attack on a machine with the owner present.
- Agree in advance who may call your bank, lawyer and insurer after an incident.

## What to expect next

Do not expect a clean ending. Expect more advisories and vendor reports that outrun independent confirmation. Reco's 14-week scan found zero confirmed compromises, and Rapid7 states plainly that unvalidated claims do not prove success [\[28\]](https://www.reco.ai/blog/hunting-artex-what-reco-found)[\[97\]](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/). A researcher who tracks this says the few tests of agent claims find many unfounded [\[98\]](https://arxiv.org/abs/2612.11607). So build your defence around the clock you do control: how fast you find a mistake and how fast you close it.

Open a browser and list every login page your business exposes. Shut down the ones you cannot explain. More than five unowned entries? Then the attackers found the same gap.

Fix that list this week. Patch what you find and give two people the authority to act. Buy nothing new until you can answer three questions. Which login pages do we expose, who can isolate a machine without asking, and when did we last restore from a backup?

---

## References

- \[1\] [Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
- \[2\] [Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
- \[3\] [Joint statement on the increased level of cyber threat activities across the Union](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union)
- \[4\] [Familiar weaknesses, exploited faster: defending against agentic cyber attacks](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
- \[5\] [AI-driven attacks are here. Close the doors before the break](https://cert.europa.eu/blog/close-the-doors-before-the-break)
- \[6\] [Familiar weaknesses, exploited faster: defending against agentic cyber attacks](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
- \[7\] [FBI Public Service Announcement I-120526-PSA (5 December 2026)](https://www.ic3.gov/PSA/2026/PSA261205)
- \[8\] [AI-driven attacks are here. Close the doors before the break](https://cert.europa.eu/blog/close-the-doors-before-the-break)
- \[9\] [Group-IB recovers logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/)
- \[10\] [Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/)
- \[11\] [Inside an ARTEX Operator Workflow: How Automation Scales Credential Theft and Follow-on Access](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/)
- \[12\] [AI-driven attacks are here. Close the doors before the break](https://cert.europa.eu/blog/close-the-doors-before-the-break)
- \[13\] [The DBIR Confirms the New Bottleneck in Security: Not Pointing, but Prioritizing - Empirical Security](https://research.empiricalsecurity.com/research/dbir-confirms-the-new-bottleneck-in-security)
- \[14\] [The Verizon 2025 Data Breach Investigations Report (DBIR): Six Trends You Can't Ignore - Qualys](https://blog.qualys.com/qualys-insights/2025/04/22/the-verizon-2025-data-breach-investigations-report-dbir-six-trends-you-cant-ignore)
- \[15\] [M-Trends 2026: Data, Insights, and Strategies From the Frontlines - Google Cloud Blog](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
- \[16\] [Joint statement on the increased level of cyber threat activities across the Union](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union)
- \[17\] [AI-driven attacks are here. Close the doors before the break](https://cert.europa.eu/blog/close-the-doors-before-the-break)
- \[18\] [New Details on VAPOR PANDA's Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- \[19\] [New Details on VAPOR PANDA's Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- \[20\] [Group-IB recovers logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/)
- \[21\] [Group-IB recovers logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records](https://web.archive.org/web/20261221060107/https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/)
- \[22\] [New Details on VAPOR PANDA's Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- \[23\] [Security Navigator 2027: AI makes cybercrime cheaper and faster, business extortion victims surge and trust becomes the new target](https://newsroom.orange.com/security-navigator-2027-ai-makes-cybercrime-cheaper-and-faster-business-extortion-victims-surge-and-trust-becomes-the-new-target/?lang=eng)
- \[24\] [Scoop: Hidden AI hacking wave hits thousands, far exceeding public disclosures (syndicated via AOL)](https://www.aol.com/articles/lot-more-break-ins-responders-111739000.html)
- \[25\] [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](https://arxiv.org/abs/2612.11607)
- \[26\] [Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/)
- \[27\] [Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/)
- \[28\] [Hunting ARTEX: What Reco Found](https://www.reco.ai/blog/hunting-artex-what-reco-found)
- \[29\] [Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/)
- \[30\] [Inside an ARTEX Operator Workflow: How Automation Scales Credential Theft and Follow-on Access](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/)
- \[31\] [Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/)
- \[32\] [Behind the prompts: What agentic attackers' own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)
- \[33\] [M-Trends 2026: Data, Insights, and Strategies From the Frontlines](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
- \[34\] [The Narrowing Moat: AI Compresses Attacks, Diffuses Capability](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-compressed-attack-timeline-capability-d/)
- \[35\] [Security Navigator 2027: AI makes cybercrime cheaper and faster, business extortion victims surge and trust becomes the new target](https://newsroom.orange.com/security-navigator-2027-ai-makes-cybercrime-cheaper-and-faster-business-extortion-victims-surge-and-trust-becomes-the-new-target/?lang=eng)
- \[36\] [2026 Verizon DBIR Reveals New Attack Vectors + 8 Ways Organizations Can Protect Themselves - Secureframe](https://secureframe.com/blog/2026-verizon-dbir-insights)
- \[37\] [US small businesses are fighting off a wave of cyber attacks - ITPro](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks)
- \[38\] [2026 Verizon DBIR Reveals New Attack Vectors + 8 Ways Organizations Can Protect Themselves - Secureframe](https://secureframe.com/blog/2026-verizon-dbir-insights)
- \[39\] [Stopping real-world attacks: Lessons for business leaders from the 2026 cyber frontline - Sophos](https://www.sophos.com/en-gb/blog/stopping-real-world-attacks-lessons-for-business-leaders-from-the-2026-cyber-frontline)
- \[40\] [M-Trends 2026: Data, Insights, and Strategies From the Frontlines](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
- \[41\] [KEV: days from CVE to listing, 2024 to 2026](https://brandefense.io/blog/kev-days-from-cve-publication-to-listing/)
- \[42\] [KEV: days from CVE to listing, 2024 to 2026](https://brandefense.io/blog/kev-days-from-cve-publication-to-listing/)
- \[43\] [The Attack Cycle is Accelerating: Announcing the Rapid7 2026 Global Threat Landscape Report - Rapid7 Blog](https://www.rapid7.com/blog/post/tr-accelerating-attack-cycle-2026-global-threat-landscape-report/)
- \[44\] [Sophos Active Adversary Report 2026: Identity Attacks Dominate as Threat Groups Proliferate - Sophos](https://www.sophos.com/en-us/press/press-releases/sophos-active-adversary-report-2026-identity-attacks-dominate-as-threat-groups-proliferate)
- \[45\] [97% Of Identity Attacks Involve Passwords, Says Microsoft - Expert Insights](https://expertinsights.com/news/97-of-identity-attacks-involve-passwords-says-microsoft)
- \[46\] [How effective is multifactor authentication at deterring cyberattacks? - arXiv](https://arxiv.org/abs/2305.00945)
- \[47\] [Require Multifactor Authentication - CISA](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/require-multifactor-authentication)
- \[48\] [NSA and CISA Release Top Ten Cybersecurity Misconfigurations - CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-278a)
- \[49\] [2025 State of Data Security Report - Varonis](https://www.varonis.com/blog/state-of-data-security-report)
- \[50\] [The State of Secrets Sprawl 2026: AI-Service Leaks Surge 81% and 29M Secrets Hit Public GitHub - GitGuardian Blog](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/)
- \[51\] [A Tale of Two SOCs: Insights From Two Red Team Assessments - CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-237a)
- \[52\] [A Tale of Two SOCs: Insights From Two Red Team Assessments - CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-237a)
- \[53\] [Where Modern Cyberattacks Actually Start (And Why It Matters) - N-able](https://www.n-able.com/blog/where-modern-cyberattacks-actually-start)
- \[54\] [US small businesses are fighting off a wave of cyber attacks - ITPro](https://web.archive.org/web/20251229084519/https://www.itpro.com/security/us-small-businesses-are-fighting-off-a-wave-of-cyber-attacks)
- \[55\] [M-Trends 2026: Data, Insights, and Strategies From the Frontlines - Google Cloud Blog](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
- \[56\] [Understanding 2024 cyber attack trends - Help Net Security](https://www.helpnetsecurity.com/2025/04/24/understanding-2024-cyber-attack-trends/)
- \[57\] [Understanding 2024 cyber attack trends - Help Net Security](https://www.helpnetsecurity.com/2025/04/24/understanding-2024-cyber-attack-trends/)
- \[58\] [Use Logging on Government Systems - CISA](https://www.cisa.gov/audiences/state-local-tribal-and-territorial-government/secure-us-sltt/use-logging-government-systems)
- \[59\] [Logging and monitoring (10 Steps to Cyber Security) - NCSC.GOV.UK](https://www.ncsc.gov.uk/collection/10-steps/logging-and-monitoring)
- \[60\] [Logging and monitoring (10 Steps to Cyber Security) - NCSC.GOV.UK](https://www.ncsc.gov.uk/collection/10-steps/logging-and-monitoring)
- \[61\] [#StopRansomware Guide - CISA](https://www.cisa.gov/stopransomware/ransomware-guide)
- \[62\] [CIS Control 8: Audit Log Management (CIS Controls v8.1) - CIS](https://cas.docs.cisecurity.org/en/latest/source/Controls8/)
- \[63\] [M-Trends 2026: Data, Insights, and Strategies From the Frontlines - Google Cloud Blog](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)
- \[64\] [Blinding the Watchmen: Cloud Logging as an Attack Surface - CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-cloud-logging-defense-evasion-20260610-csa/)
- \[65\] [Detect and remediate illicit consent grants - Microsoft Defender for Office 365 - Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)
- \[66\] [Using a cloud platform securely (cloud security guidance) - NCSC](https://www.ncsc.gov.uk/collection/cloud/using-cloud-services-securely/using-a-cloud-platform-securely)
- \[67\] [Blinding the Watchmen: Cloud Logging as an Attack Surface - CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-cloud-logging-defense-evasion-20260610-csa/)
- \[68\] [Mandiant's 2025 M-Trends report highlights SaaS security as a significant source of risk - Security Boulevard](https://securityboulevard.com/2025/04/mandiants-2025-m-trends-report-highlights-saas-security-as-a-significant-source-of-risk/)
- \[69\] [IR Policies When Considering CIA - Jeff Lawler](https://www.jefflawler.net/post/ir-policies-when-considering-cia)
- \[70\] [The containment paradox: Why your ransomware playbook has the wrong people in charge - CSO Online](https://www.csoonline.com/article/4200141/the-containment-paradox-why-your-ransomware-playbook-has-the-wrong-people-in-charge.html)
- \[71\] [The containment paradox: Why your ransomware playbook has the wrong people in charge - CSO Online](https://www.csoonline.com/article/4200141/the-containment-paradox-why-your-ransomware-playbook-has-the-wrong-people-in-charge.html)
- \[72\] [The First Hour Of A Cyber Incident: Who Authorises The Response? - ThreatScene](https://threatscene.com/blog-update/the-first-hour-of-a-cyber-incident-who-authorises-the-response/)
- \[73\] [BOD 26-04: Prioritizing Security Updates Based on Risk - CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- \[74\] [CSA Research Note: CISA BOD 26-04 Risk-Based Vulnerability Remediation - Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-cisa-bod-26-04-risk-based-vulnerability-re/)
- \[75\] [BOD 26-04: Implementation Guidance for Prioritizing Security Updates Based on Risk - CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- \[76\] [BOD 19-02: Vulnerability Remediation Requirements for Internet-Accessible Systems (Revoked) - CISA](https://www.cisa.gov/news-events/directives/bod-19-02-vulnerability-remediation-requirements-internet-accessible-systems-revoked)
- \[77\] [Essential Eight patch applications - Essential Eight - Microsoft Learn](https://learn.microsoft.com/en-us/compliance/anz/e8-patch-app)
- \[78\] [The hidden risks of shadow AI](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai)
- \[79\] [New Research from UpGuard Reveals 68% of Security Leaders Admit to Unauthorized AI Usage](https://www.upguard.com/press/new-research-from-upguard-reveals-68-of-security-leaders-admit-to-unauthorized-ai-usage)
- \[80\] [Shadow AI Threat Grows Inside Enterprises as BlackFog Research Finds 60% of Employees Would Take Risks to Meet Deadlines](https://www.blackfog.com/blackfog-research-shadow-ai-threat-grows/)
- \[81\] [British workers spend nearly £1bn of their own money on GenAI for work, landmark Deloitte research finds](https://www.deloitte.com/uk/en/about/press-room/british-workers-spend-one-billion-pounds-of-their-own-money-on-gen-ai-for-work.html)
- \[82\] [Vercel April 2026 security incident](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident.md)
- \[83\] [The Anatomy of a Shadow AI Supply-Chain Breach: Lessons from the 2026 Vercel Incident](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html)
- \[84\] [Detect and remediate illicit consent grants - Microsoft Defender for Office 365 - Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)
- \[85\] [The Anatomy of a Shadow AI Supply-Chain Breach: Lessons from the 2026 Vercel Incident](https://securityaffairs.com/194709/hacking/the-anatomy-of-a-shadow-ai-supply-chain-breach-lessons-from-the-2026-vercel-incident.html)
- \[86\] [Cybercriminals have stolen AI logins from 80,000 organizations](https://proton.me/business/blog/infostealers-business-ai-logins)
- \[87\] [Detect and remediate illicit consent grants - Microsoft Defender for Office 365 - Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)
- \[88\] [Detect and remediate illicit consent grants - Microsoft Defender for Office 365 - Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)
- \[89\] [IBM Report: 13% Of Organizations Reported Breaches Of AI Models Or Applications, 97% Of Which Reported Lacking Proper AI Access Controls](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- \[90\] [IBM Report: 13% Of Organizations Reported Breaches Of AI Models Or Applications, 97% Of Which Reported Lacking Proper AI Access Controls - IBM Newsroom](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- \[91\] [IBM Report: 13% Of Organizations Reported Breaches Of AI Models Or Applications, 97% Of Which Reported Lacking Proper AI Access Controls - IBM Newsroom](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- \[92\] [NSW flood victims' personal details loaded to ChatGPT in major data breach](https://www.abc.net.au/news/2025-10-06/data-breach-northern-rivers-resilient-homes-program-chatgpt/105855284)
- \[93\] [The hidden risks of shadow AI](https://www.ncsc.gov.uk/blogs/the-hidden-risks-of-shadow-ai)
- \[94\] [GOVERN 1.6 - STIG Viewer (AI RMF control page quoting NIST AI 100-1)](https://www.stigviewer.com/controls/ai-rmf/GOVERN%201.6)
- \[95\] [PCI SSC calls for human approval of AI agent actions involving cardholder data](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/)
- \[96\] [LLM10:2025 Unbounded Consumption - OWASP GenAI Security Project](https://raw.githubusercontent.com/OWASP/www-project-top-10-for-large-language-model-applications/main/2_0_vulns/LLM10_UnboundedConsumption.md)
- \[97\] [Inside an ARTEX Operator Workflow: How Automation Scales Credential Theft and Follow-on Access](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/)
- \[98\] [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](https://arxiv.org/abs/2612.11607)
