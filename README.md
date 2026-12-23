# Awesome Security Write-Ups and POCs

> A curated list of delightful writeups and POCs

#### Not mine not yours — It's everyone's. Feel free to contribute.

![hacking-resource](https://github.com/dhaval17/hacking-resources/raw/assets/images/hacker.jpg)

---

## Contributing

Please read the [Contribution Doc](/contribution.md)

---

## Table of contents

| No. | Category |
| ---: | --- |
| 1 | [Cross Site Scripting (XSS)](#cross-site-scripting---xss) |
| 2 | [Cross Origin Resource Sharing (CORS)](#cross-origin-resource-sharing-exploitation) |
| 3 | [Cross Site Request Forgery (CSRF)](#cross-site-request-forgery---csrf) |
| 4 | [Server Side Request Forgery (SSRF)](#server-side-request-forgery---ssrf) |
| 5 | [Application / Business Logic](#applicationbusiness-logic) |
| 6 | [SQL Injection (SQLi)](#sql-injection---sqli) |
| 7 | [Insecure Direct Object Reference (IDOR)](#insecure-direct-object-reference---idor) |
| 8 | [Code Execution](#code-execution) |
| 9 | [Reverse Engineering](#reverse-engineering) |
| 10 | [DNS Related](#dns-related) |
| 11 | [Brute-force](#brute-force) |
| 12 | [Subdomain Takeover](#subdomain-takeover) |
| 13 | [Open URL Redirection](#open-url-redirection) |
| 14 | [XML Attacks](#xml-attacks) |
| 15 | [HTTP Request Smuggling / Desync](#http-request-smuggling-desync-attack) |
| 16 | [Research Papers](#research-papers) |
| 17 | [Hardware](#hardware) |
| 18 | [Miscellaneous](#miscellaneous) |
| 19 | [Extras](#extras) |

---

## Resources (summary)

| Category | What you'll find |
| --- | --- |
| XSS | Reflected, Stored, DOM XSS writeups and case studies |
| CSRF | Site-wide CSRF reports and bypass techniques |
| SSRF | Server-side request forgery examples and escalation |
| Business Logic | Logical flaws, money theft, and business logic bypasses |
| SQLi | SQL injection writeups and exploitation examples |
| IDOR | Insecure object access and large-impact disclosures |
| Code Execution | RCE, command injection and sandbox escapes |
| Reverse Engineering | Binary reversing and obfuscated code analyses |
| DNS / Subdomain Takeover | Domain misconfigurations and takeover writeups |
| Hardware | Hardware reversing and embedded systems security |
| Misc | Papers, tools, and extra HTTP/CORS/CSP resources |

---

## Full resources

The full list of blogs, writeups and POCs, grouped by category. Use the table of contents above to jump to a category.

> **Note:** links tagged `broken link` didn't open the article when last checked (December 2026). They are kept so you can still try them yourself, or look up the address in the [Wayback Machine](https://web.archive.org/).

###### Cross Site Scripting - XSS

1. [XSS that existed at accounts.google.com](http://masatokinugawa.l0.cm/2013/06/accounts.google.com-utf-32-xss.html) - [@kinugawamasato](https://twitter.com/kinugawamasato)
2. [admin.google.com Reflected Cross-Site Scripting (XSS)](https://buer.haus/2015/01/21/admin-google-com-reflected-cross-site-scripting-xss/) - [@bbuerhaus](https://twitter.com/bbuerhaus) - Vulnerable `continue` parameter, `https://admin.google.com/mrzioto.com/ServiceNotAllowed?service=grandcentral&continue=javascript:alert(document.cookie);//`
3. [XSS-es in Google Caja](http://blog.bentkowski.info/2016/07/xss-es-in-google-caja.html) - [@SecurityMB](https://twitter.com/SecurityMB)
4. [Content Types and XSS: Facebook Studio](https://whitton.io/articles/content-types-and-xss-facebook-studio/) - [@fin1te](https://twitter.com/fin1te) - Client-side validation for content-type, Which then enables to pass `HTML/Javascript` to execute XSS
5. [Facebook XSS via Cross-Origin Resource Sharing](http://maustin.net/2010/07/06/facebook_html5.html) `broken link` - [@mattaustin](https://twitter.com/mattaustin)
6. [Stored XSS at Parse](https://blog.dr4cun0.com/posts/stored-xss-at-parse/) - [Dhaval](https://twitter.com/17haval) - No URL validation, Thus allowing `javascript:alert(1)` in URL parameter leading to XSS
7. [XSS in OAuth flow of Paypal](https://blog.dr4cun0.com/blog/xss-in-oauth-flow-of-paypal/) - [Dhaval](https://twitter.com/17haval)
8. [Reflected XSS through AngularJS sandbox bypass...McDonald](https://finnwea.com/blog/stealing-passwords-from-mcdonalds-users) `broken link` - [@finnwea](https://twitter.com/finnwea)
9. [Coming across an XSS vulnerability at Google sites is wrong I expected](http://nootropic.me/blog/en/blog/2016/09/20/%E3%82%84%E3%81%AF%E3%82%8A%E3%83%8D%E3%83%83%E3%83%88%E3%82%B5%E3%83%BC%E3%83%95%E3%82%A3%E3%83%B3%E3%82%92%E3%81%97%E3%81%A6%E3%81%84%E3%81%9F%E3%82%89%E3%81%9F%E3%81%BE%E3%81%9F%E3%81%BEgoogle/) `broken link` - ikuta_T
10. [Hacking Google for fun and profit](https://introvertmac.wordpress.com/2016/07/30/hacking-google-for-fun-and-profit/#more-327) - [Manish Bhattacharya](https://twitter.com/UMeNMactech)
11. [Unpatched (0day) jQuery Mobile XSS](http://sirdarckcat.blogspot.in/2017/02/unpatched-0day-jquery-mobile-xss.html) - [EDUARDO VELA](https://twitter.com/sirdarckcat)
12. [Reflected XSS in Etsy](http://hmgmakarovich.blogspot.in/2017_01_01_archive.html) `broken link` - [Harry M Gertos](http://hmgmakarovich.blogspot.in) `broken link`
13. [Sleeping stored Google XSS Awakens a $5000 Bounty](https://blog.it-securityguard.com/bugbounty-sleeping-stored-google-xss-awakens-a-5000-bounty/) `broken link` - [Patrik Fehrenbach ](https://twitter.com/ITSecurityguard)
14. [Stored XSS at exchange.onavo.com](https://blog.dr4cun0.com/posts/stored-xss-at-exchange-onavo-com/) - [Dhaval](https://twitter.com/17haval)
15. [Airbnb – When Bypassing JSON Encoding, XSS Filter, WAF](https://buer.haus/2017/03/08/airbnb-when-bypassing-json-encoding-xss-filter-waf-csp-and-auditor-turns-into-eight-vulnerabilities/) - [Brett Buerhaus](https://twitter.com/bbuerhaus)
16. [How I found a $5,000 Google Maps XSS](https://medium.com/@marin_m/how-i-found-a-5-000-google-maps-xss-by-fiddling-with-protobuf-963ee0d9caff) - Marin Moulinier
17. [Exploring the DOMPurify library: Bypasses and Fixes](https://mizu.re/post/exploring-the-dompurify-library-bypasses-and-fixes) - Mizu
18. [Mutation XSS via namespace confusion - DOMPurify < 2.0.17 bypass](https://securitum.com/mutation-xss-via-mathml-mutation-dompurify-2-0-17-bypass.html) - [Michał Bentkowski](https://twitter.com/SecurityMB)
19. [CVE-2024-4367 - Arbitrary JavaScript execution in PDF.js](https://codeanlabs.com/2024/05/cve-2024-4367-arbitrary-js-execution-in-pdf-js/) - Thomas Rinsma
20. [XSS at Blogger](https://blog.dr4cun0.com/blog/xss_at_blogger/) - [Dhaval](https://twitter.com/17haval)
21. [Bypassing WAFs with the phantom $Version cookie](https://portswigger.net/research/bypassing-wafs-with-the-phantom-version-cookie) - Zakhar Fedotkin
22. [Achieving the impossible: XSS in innerHTML without equals](https://portswigger.net/research/achieving-the-impossible-xss-in-innerhtml-without-equals) - [Gareth Heyes](https://twitter.com/garethheyes)
23. [onwebkitplaybacktargetavailabilitychanged?! New exotic events in the XSS cheat sheet](https://portswigger.net/research/new-exotic-events-in-the-xss-cheat-sheet) - [Gareth Heyes](https://twitter.com/garethheyes)
24. [How we invented the Tesla DOM DOOM XSS](https://detectify.com/blog/how-we-invented-the-tesla-dom-doom-xss) - Linus Särud
25. [Building an XSS polyglot through SWF and CSP](https://detectify.com/blog/building-an-xss-polyglot-through-swf-and-csp) - [Frans Rosén](https://twitter.com/fransrosen)

###### Cross Origin Resource Sharing Exploitation

1. [Think Outside the Scope: Advanced CORS Exploitation Techniques](https://medium.com/@sandh0t/think-outside-the-scope-advanced-cors-exploitation-techniques-dad019c68397) - Sandh0t
2. [Exploiting CORS misconfigurations for Bitcoins and bounties](https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties) - [James Kettle](https://twitter.com/albinowax)
3. [CORS: A complete guide to exploiting advanced CORS misconfiguration vulnerabilities](https://www.intigriti.com/researchers/blog/hacking-tools/exploiting-cors-misconfiguration-vulnerabilities) - blackbird-eu
4. [CORS Misconfiguration to Account Takeover](https://maajix.github.io/posts/cors-to-ato) - maajix
5. [Account Takeover via CORS Misconfiguration on an OAuth PAR Endpoint](https://faseel.app/research/cors-oauth-par-account-takeover) - Faseel Infosec
6. [Fun With CORS](https://blog.cyberadvisors.com/technical-blog/blog/fun-with-cors) - Cyber Advisors
7. [CORS misconfig | Account Takeover (HackerOne #426147)](https://hackerone.com/reports/426147) - nahoragg
8. [Myndr CORS Misconfiguration (HackerOne #3930957)](https://hackerone.com/reports/3930957) - hackwithshubh

###### Cross Site Request Forgery - CSRF

1. [Messenger.com Site-Wide CSRF](https://whitton.io/articles/messenger-site-wide-csrf/) - [@fin1te](https://twitter.com/fin1te)
2. [How I bypassed Facebook CSRF once again!](http://blog.darabi.me/2016/05/how-i-bypassed-facebook-csrf-in-2016.html) `broken link` - [Pouya Darabi](https://twitter.com/Pouyadarabi)
3. [Exploiting Client-Side Path Traversal to Perform CSRF - Introducing CSPT2CSRF](https://blog.doyensec.com/2024/07/02/cspt2csrf.html) - Maxence Schmitt
4. [SameSite: Hax - Exploiting CSRF With The Default SameSite Policy](https://pulsesecurity.co.nz/articles/samesite-lax-csrf) - Will Boucher
5. [Stealing Etsy's CSRF Token with S3 Bucket](https://blog.dr4cun0.com/posts/stealing-etsys-csrf-token-with-s3-bucket/) - [Dhaval](https://twitter.com/17haval)
6. [CSRF Protection Bypass in Play Framework](https://blog.doyensec.com/2020/08/20/playframework-csrf-bypass.html) - Luca Carettoni
7. [Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation) - PortSwigger
8. [Bypassing Referer-based CSRF defenses](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses) - PortSwigger

###### Server Side Request Forgery - SSRF

1. [SSRF at Facebook Update Subscription Menu](https://blog.dr4cun0.com/posts/ssrf-at-update-subscription-menu/) - [Dhaval](https://twitter.com/17haval)
2. [Ok Google, Give Me All Your Internal DNS Information](https://www.rcesecurity.com/2017/03/ok-google-give-me-all-your-internal-dns-information/) - [Julien Ahrens](https://twitter.com/mrtuxracer)
3. [SSRF to GCP Metadata: Stealing a Service Account Token With gopher://](https://dark-moon.org/blog/ssrf-gcp-metadata-token-theft/)
4. [Novel SSRF Technique Involving HTTP Redirect Loops](https://www.slcyber.io/research/novel-ssrf-technique-involving-http-redirect-loops) - [Shubham Shah](https://twitter.com/infosec_au)
5. [Into the Borg - SSRF inside Google production network](https://opnsec.com/2018/07/into-the-borg-ssrf-inside-google-production-network/) - OpnSec
6. [How I Chained 4 vulnerabilities on GitHub Enterprise, From SSRF Execution Chain to RCE!](https://blog.orange.tw/posts/2017-07-how-i-chained-4-vulnerabilities-on/) - [Orange Tsai](https://twitter.com/orange_8361)
7. [When GPTs Call Home: Exploiting SSRF in ChatGPT's Custom Actions](https://infosecwriteups.com/when-gpts-call-home-exploiting-ssrf-in-chatgpts-custom-actions-5df9df27dbe9) - SirLeeroyJenkins
8. [SSRF Cross Protocol Redirect Bypass](https://blog.doyensec.com/2023/03/16/ssrf-remediation-bypass.html) - Szymon Drosdzol
9. [Abusing Reverse Proxies, Part 1: Metadata](https://projectdiscovery.io/blog/abusing-reverse-proxies-metadata) - ProjectDiscovery
10. [How Neo found an SSRF vulnerability in Faraday](https://projectdiscovery.io/blog/how-neo-found-an-ssrf-vulnerability-in-faraday-and-why-it-matters-for-every-team-that-ships-code) - ProjectDiscovery
11. [Server-Side Request Forgery using Javascript allows to exfill data from Google Metadata (HackerOne #530974)](https://hackerone.com/reports/530974) - nahamsec
12. [SSRF in Search.gov via ?url= parameter (HackerOne #514224)](https://hackerone.com/reports/514224) - niwasaki

###### Application/Business Logic

1. [Facebook Simple Technical Bug worth 7500$](http://ashishpadelkar.com/index.php/2015/09/23/facebook-simple-technical-bug-worth-7500/) `broken link` - [Ashish Padelkar](https://twitter.com/ashish_padelkar)
2. [How I Could Steal Money from Instagram, Google and Microsoft](https://www.arneswinnen.net/2016/07/how-i-could-steal-money-from-instagram-google-and-microsoft/) - [Arne Swinnen](https://twitter.com/arneswinnen)
3. [How anyone could have used Uber to ride for free!](http://www.anandpraka.sh/2017/03/how-anyone-could-have-used-uber-to-ride.html)
4. [Smashing the state machine: the true potential of web race conditions](https://portswigger.net/research/smashing-the-state-machine) - [James Kettle](https://twitter.com/albinowax)
5. [Splitting the email atom: exploiting parsers to bypass access controls](https://portswigger.net/research/splitting-the-email-atom) - [Gareth Heyes](https://twitter.com/garethheyes)
6. [Hacking Kia: Remotely Controlling Cars With Just a License Plate](https://samcurry.net/hacking-kia) - [Sam Curry](https://twitter.com/samwcyo)
7. [Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel](https://samcurry.net/hacking-subaru) - [Sam Curry](https://twitter.com/samwcyo)
8. [A Race to the Bottom - Database Transactions Undermining Your AppSec](https://blog.doyensec.com/2024/07/11/database-race-conditions.html) - Viktor Chuchurski
9. [Hacking Millions of Modems (and Investigating Who Hacked My Modem)](https://samcurry.net/hacking-millions-of-modems) - [Sam Curry](https://twitter.com/samwcyo)
10. [Hacking Google with A.I. for $500,000](https://brutecat.com/articles/hacking-google-with-ai/) - [brutecat](https://twitter.com/brutecat)
11. [How I made LastPass give me all your passwords](https://detectify.com/blog/how-i-made-lastpass-give-me-all-your-passwords) - Mathias Karlsson

###### SQL Injection - SQLi

1. [Popping a shell on the Oculus developer portal](https://bitquark.co.uk/blog/2014/08/31/popping_a_shell_on_the_oculus_developer_portal) `broken link` - [Bitquark](https://twitter.com/Bitquark)
2. [SQLi + XXE + File path traversal Deutsche Telekom](https://www.ibrahim-elsayed.com/?p=150) `broken link` - [Ibrahim M. El-Sayed](https://twitter.com/ibrahim_mosaad)
3. [GitHub Enterprise SQL Injection](http://blog.orange.tw/2017/01/bug-bounty-github-enterprise-sql-injection.html) - Orange Tsai
4. [Bypassing airport security via SQL injection](https://ian.sh/tsa) - Ian Carroll
5. [SQL Injection Isn't Dead: Smuggling Queries at the Protocol Level (PDF)](https://media.defcon.org/DEF%20CON%2032/DEF%20CON%2032%20presentations/DEF%20CON%2032%20-%20Paul%20Gerste%20-%20SQL%20Injection%20Isn%27t%20Dead%20Smuggling%20Queries%20at%20the%20Protocol%20Level.pdf) - [Paul Gerste](https://twitter.com/pspaul95)
6. [A Novel Technique for SQL Injection in PDO's Prepared Statements](https://www.slcyber.io/research/a-novel-technique-for-sql-injection-in-pdos-prepared-statements) - Adam Kues
7. [plORMbing your Django ORM](https://www.elttam.com/blog/plormbing-your-django-orm/) - Alex Brown
8. [ORM Leaking More Than You Joined For](https://www.elttam.com/blog/leaking-more-than-you-joined-for/) - Alex Brown
9. [Pre-Auth SQL Injection to RCE - Fortinet FortiWeb Fabric Connector (CVE-2025-25257)](https://labs.watchtowr.com/pre-auth-sql-injection-to-rce-fortinet-fortiweb-fabric-connector-cve-2025-25257/) - watchTowr Labs

###### Insecure Direct Object Reference - IDOR

1. [Facebook Vulnerability - Delete Any Video on Facebook](http://danmelamed.blogspot.in/2017/01/facebook-vulnerability-delete-any-video.html) - [Dan Melamed](https://twitter.com/danmelamed)
2. [Confirming new email/mobile number bug in Facebook](https://youtu.be/4euBQCMxlE8) - Lokesh Kumar
3. [How I hacked 62.5 million Zomato Users](http://www.anandpraka.sh/2015/06/how-i-hacked-zomatocom-to-see-data-of.html) - [Anand Prakash](https://twitter.com/sehacure)
4. [Would you like an IDOR with that? Leaking 64 million McDonald's job applications](https://ian.sh/mcdonalds) - Ian Carroll
5. [Web Hackers vs. The Auto Industry: Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More](https://samcurry.net/web-hackers-vs-the-auto-industry) - [Sam Curry](https://twitter.com/samwcyo)

###### Code Execution

1. [Facebook’s ImageTragick Story](http://4lemon.ru/2017-01-17_facebook_imagetragick_remote_code_execution.html) - [@4lemon](https://twitter.com/4lemon)
2. [WD My Cloud Mirror 2.11.153 RCE and Authentication Bypass](https://security.szurek.pl/wd-my-cloud-mirror-211153-rce-and-authentication-bypass.html) `broken link` - [Kacper Szurek](https://twitter.com/kacperszurek)
3. [0day writeup: XXE in uber.com](https://httpsonly.blogspot.in/2017/01/0day-writeup-xxe-in-ubercom.html) - [Vladimir Ivanov](https://twitter.com/httpsonly)
4. [Command injection which got me "6000$" from #Google](http://www.pranav-venkat.com/2016/03/command-injection-which-got-me-6000.html) `broken link` - [S Venkatesh](http://www.pranav-venkat.com) `broken link`
5. [Airbnb – Ruby on Rails String Interpolation led to Remote Code Execution](http://buer.haus/2017/03/13/airbnb-ruby-on-rails-string-interpolation-led-to-remote-code-execution/) - Ben Sadeghipour Brett Buerhaus
6. [GitHub Enterprise Remote Code Execution](http://exablue.de/blog/2017-03-15-github-enterprise-remote-code-execution.html) `broken link` - Markus Fenske
7. [Escaping from Restricted Shell and Gaining Root Access](https://pentest.blog/unexpected-journey-4-escaping-from-restricted-shell-and-gaining-root-access-to-solarwinds-log-event-manager-siem-product/) - Mehmet Ince
8. [GitHub Enterprise Remote Code Execution](https://www.exablue.de/blog/2017-03-15-github-enterprise-remote-code-execution.html) `broken link`
9. [Confusion Attacks: Exploiting Hidden Semantic Ambiguity in Apache HTTP Server!](https://blog.orange.tw/posts/2024-08-confusion-attacks-en/) - [Orange Tsai](https://twitter.com/orange_8361)
10. [WorstFit: Unveiling Hidden Transformers in Windows ANSI!](https://blog.orange.tw/posts/2025-01-worstfit-unveiling-hidden-transformers-in-windows-ansi/) - [Orange Tsai](https://twitter.com/orange_8361)
11. [SOAPwn: Pwning .NET Framework Applications Through HTTP Client Proxies And WSDL](https://labs.watchtowr.com/soapwn-pwning-net-framework-applications-through-http-client-proxies-and-wsdl/) - [Piotr Bazydło](https://twitter.com/chudyPB)
12. [Successful Errors: New Code Injection and SSTI Techniques](https://github.com/vladko312/Research_Successful_Errors) - Vladislav Korchagin
13. [Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610) - Alex Birsan
14. [ShadowPanel: Pre-Auth RCE in CyberPanel](https://pentera.io/resources/research/pre-auth-rce-chain-cyberpanel/) - Nir Chako
15. [A New Attack Surface on MS Exchange Part 1 - ProxyLogon!](https://blog.orange.tw/posts/2021-08-proxylogon-a-new-attack-surface-on-ms-exchange-part-1/) - [Orange Tsai](https://twitter.com/orange_8361)
16. [A New Attack Surface on MS Exchange Part 3 - ProxyShell!](https://blog.orange.tw/posts/2021-08-proxyshell-a-new-attack-surface-on-ms-exchange-part-3/) - [Orange Tsai](https://twitter.com/orange_8361)
17. [Attacking SSL VPN - Part 1: PreAuth RCE on Palo Alto GlobalProtect](https://blog.orange.tw/posts/2019-07-attacking-ssl-vpn-part-1-preauth-rce-on-palo-alto/) - [Orange Tsai](https://twitter.com/orange_8361)
18. [The Last Proof of Human Craft: Forging a Microsoft Edge Full Chain with Logic Bugs Only!](https://blog.orange.tw/posts/2026-10-the-last-proof-of-human-craft-browser-full-chain/) - [Orange Tsai](https://twitter.com/orange_8361)
19. [StubZero: $148,337 RCE in Google Cloud Production](https://brutecat.com/articles/google-cloud-rce/) - [brutecat](https://twitter.com/brutecat)
20. [NemesIIS: Pre-Authentication Remote Code Execution in Microsoft IIS and ASP.NET Framework](https://www.slcyber.io/research/nemesiis) - Searchlight Research Team
21. [IngressNightmare: Unauth RCE in Ingress NGINX (CVE-2025-1974)](https://projectdiscovery.io/blog/ingressnightmare-unauth-rce-in-ingress-nginx) - ProjectDiscovery
22. [Zimbra - Remote Command Execution (CVE-2024-45519)](https://projectdiscovery.io/blog/zimbra-remote-code-execution) - ProjectDiscovery
23. [JetBrains TeamCity RCE (CVE-2023-42793)](https://projectdiscovery.io/blog/cve-2023-42793-vulnerability-in-jetbrains-teamcity) - ProjectDiscovery
24. [Authentication Bypass to RCE in Versa Concerto](https://projectdiscovery.io/blog/versa-concerto-authentication-bypass-rce) - ProjectDiscovery
25. [Signature Validation Bypass Leading to RCE In Electron-Updater](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html) - Lorenzo Stella
26. [Progress ShareFile Pre-Auth RCE Chain (CVE-2026-2699 & CVE-2026-2701)](https://labs.watchtowr.com/youre-not-supposed-to-sharefile-with-everyone-progress-sharefile-pre-auth-rce-chain-cve-2026-2699-cve-2026-2701/) - watchTowr Labs
27. [Attackers With Decompilers Strike Again - SmarterTools SmarterMail Auth Bypass (WT-2026-0001)](https://labs.watchtowr.com/attackers-with-decompilers-strike-again-smartertools-smartermail-wt-2026-0001-auth-bypass/) - [Piotr Bazydło](https://twitter.com/chudyPB)
28. [Citrix NetScaler Pre-Auth RCE (CVE-2026-8452)](https://labs.watchtowr.com/youre-back-in-the-room-citrix-netscaler-pre-auth-rce-cve-2026-8452/) - watchTowr Labs

###### Reverse Engineering

1. [Unfolding obfuscated code with Reven (part 1)](http://blog.tetrane.com/2016/11/reversing-f4b-challenge-part1.html) `broken link`
2. [Unfolding obfuscated code with Reven (part 2)](http://blog.tetrane.com/2016/11/reversing-f4b-challenge-part2.html) `broken link`
3. [Three roads lead to Rome](http://blogs.360.cn/360safe/2016/11/29/three-roads-lead-to-rome-2/) `broken link` - Luke Viruswalker
4. [Defeating Anti-Reverse Engineering: A Deep Dive into the 'Trouble' Binary](https://binary.ninja/2026/01/23/reversing-linux-anti-re.html) - Xusheng Li
5. [Reverse Engineering Tiktok's VM Obfuscation (Part 1)](https://nullpt.rs/reverse-engineering-tiktok-vm-1) - veritas
6. [A deep dive into an NSO zero-click iMessage exploit: Remote Code Execution](https://projectzero.google/2021/12/a-deep-dive-into-nso-zero-click.html) - Ian Beer & Samuel Groß
7. [Breaking the Seal: Static Deobfuscation of JSCeal's Compiled V8 Bytecode](https://research.checkpoint.com/2026/breaking-the-seal-static-deobfuscation-of-jsceals-compiled-v8-bytecode/) - [hasherezade](https://twitter.com/hasherezade)
8. [Leveraging Generative AI to Reverse Engineer XLoader](https://research.checkpoint.com/2025/generative-ai-for-reverse-engineering/) - Check Point Research
9. [A journey in reversing UEFI Lenovo Passwords Management](https://www.synacktiv.com/publications/a-journey-in-reversing-uefi-lenovo-passwords-management) - Synacktiv

###### DNS Related

1. [Hijacking Broken Nameservers to Compromise Your Target](https://thehackerblog.com/respect-my-authority-hijacking-broken-nameservers-to-compromise-your-target/) - [@IAmMandatory](https://twitter.com/IAmMandatory)
2. [That (.) Which Made The Difference](https://blog.dr4cun0.com/posts/that-which-made-the-difference/) - [Dhaval](https://twitter.com/17haval)
3. [Domain Fronting Via Cloudfront Alternate Domains](https://www.mdsec.co.uk/2017/02/domain-fronting-via-cloudfront-alternate-domains/) `broken link` - [Vincent Yiu](https://twitter.com/vysecurity)
4. [We Spent $20 To Achieve RCE And Accidentally Became The Admins Of .MOBI](https://labs.watchtowr.com/we-spent-20-to-achieve-rce-and-accidentally-became-the-admins-of-mobi/) - Benjamin Harris & Aliz Hammond
5. [can I speak to your manager? hacking root EPP servers to take control of zones](https://hackcompute.com/hacking-epp-servers/) - Sam Curry, Brett Buerhaus, Rhys Elsmore & Shubham Shah

###### Brute-force

1. [How I could have hacked all Facebook accounts](http://www.anandpraka.sh/2016/03/how-i-could-have-hacked-your-facebook.html) - [Anand Prakash](https://twitter.com/sehacure)
2. [How I Could Have Hacked Any Instagram Account](https://thezerohack.com/hack-any-instagram) - [Laxman Muthiyah](https://twitter.com/laxmanmuthiyah)
3. [How I Might Have Hacked Any Microsoft Account](https://thezerohack.com/how-i-might-have-hacked-any-microsoft-account) - [Laxman Muthiyah](https://twitter.com/laxmanmuthiyah)
4. [Leaking the phone number of any Google user](https://brutecat.com/articles/leaking-google-phones) - [brutecat](https://twitter.com/brutecat)

###### Subdomain Takeover

1. [Hijacking tons of Instapage expired users Domains & Subdomains](http://www.geekboy.ninja/blog/tag/hackerone-subdomain-takeover) - [@emgeekboy](https://twitter.com/emgeekboy)
2. [The story of EV-SSL, AWS and trailing dot domains](https://labs.detectify.com/2016/10/05/the-story-of-ev-ssl-aws-and-trailing-dot-domains/) - [Detectify](https://twitter.com/detectify)
3. [Subdomain Takeover: Basics](https://0xpatrik.com/subdomain-takeover-basics/) - [Patrik Hudak](https://twitter.com/0xpatrik)
4. [Taking over US Treasury subdomains for $3 each](https://www.intruder.io/research/taking-over-us-treasury-subdomains-for-3-each) - Tom Steer
5. [Eliminating Dangling Elastic IP Takeovers with Ghostbuster](https://www.slcyber.io/research/eliminating-dangling-elastic-ip-takeovers-with-ghostbuster) - [Shubham Shah](https://twitter.com/infosec_au)
6. [8 Million Requests Later, We Made The SolarWinds Supply Chain Attack Look Amateur](https://labs.watchtowr.com/8-million-requests-later-we-made-the-solarwinds-supply-chain-attack-look-amateur/) - Benjamin Harris, Aliz Hammond & Pinaki Mondal
7. [Subdomain Takeover: Finding Candidates](https://0xpatrik.com/subdomain-takeover-candidates/) - [Patrik Hudak](https://twitter.com/0xpatrik)
8. [Subdomain Takeover: Proof Creation for Bug Bounties](https://0xpatrik.com/takeover-proofs/) - [Patrik Hudak](https://twitter.com/0xpatrik)
9. [Subdomain Takeover: Going for High Impact](https://0xpatrik.com/subdomain-takeover-impact/) - [Patrik Hudak](https://twitter.com/0xpatrik)
10. [Taking over Azure DevOps Accounts with 1 Click](https://www.slcyber.io/research/taking-over-azure-devops-accounts-with-1-click) - Searchlight Research Team
11. [Subdomain takeover via dangling DNS (HackerOne #2106886)](https://hackerone.com/reports/2106886) - skoll101

###### Open URL Redirection

1. [How I discovered a 1000$ open redirect in Facebook](http://yassineaboukir.com/blog/how-i-discovered-a-1000-open-redirect-in-facebook/) `broken link` - [Yassine Aboukir](https://twitter.com/Yassineaboukir)
2. [Facebook Whitehat Vulnerability for 2013: Open Redirection in Facebook Mobile](https://prakharprasad.com/facebook-whitehat-vulnerability-for-2013-open-redirection-in-facebook-mobile/) - [Prakhar Prasad](https://twitter.com/prakharprasad)
3. [Dropbox Team Website Open Redirection](https://prakharprasad.com/dropbox-team-website-open-redirection/) - [Prakhar Prasad](https://twitter.com/prakharprasad)
4. [Bypassing SoundCloud’s protection for open redirections](https://strukt93.wordpress.com/2017/03/09/bypassing-soundclouds-protection-for-open-redirections/) - strukt93
5. [Cobalt Pentest Case Study: OAuth Redirect to Account Takeover](https://www.cobalt.io/blog/cobalt-pentest-case-study-oauth-redirect-to-account-takeover) - Edu Garcia
6. [XSS-Leak: Leaking Cross-Origin Redirects](https://blog.babelo.xyz/posts/cross-site-subdomain-leak/) - Salvatore Abello
7. [Open Redirect Leads to Account Takeover (HackerOne #905607)](https://hackerone.com/reports/905607) - abdilahrf_
8. [Stealing Users OAuth Tokens through redirect_uri parameter (HackerOne #665651)](https://hackerone.com/reports/665651) - manshum12

###### XML Attacks

1. [eXtensible Markup Language Attacks](https://raviramesh.info/xml-attacks.html) - [Ravi Paghdal](https://twitter.com/_raviramesh)
2. [From blind XXE to root-level file read access](https://honoki.net/2018/12/12/from-blind-xxe-to-root-level-file-read-access/) - [honoki](https://twitter.com/honoki)
3. [Exploiting XXE with local DTD files](https://mohemiv.com/all/exploiting-xxe-with-local-dtd-files/) - [Arseniy Sharoglazov](https://twitter.com/_mohemiv)
4. [Simple Bugs in SAML Apps - Oracle Commerce Cloud](https://www.intruder.io/research/simple-bugs-in-saml-apps---oracle-commerce-cloud) - Cale Anderson
5. [Sign in as anyone: Bypassing SAML SSO authentication with parser differentials](https://github.blog/security/sign-in-as-anyone-bypassing-saml-sso-authentication-with-parser-differentials/) - Peter Stöckli
6. [SAML roulette: the hacker always wins](https://portswigger.net/research/saml-roulette-the-hacker-always-wins) - [Gareth Heyes](https://twitter.com/garethheyes)
7. [The Fragile Lock: Novel Bypasses For SAML Authentication](https://portswigger.net/research/the-fragile-lock) - Zakhar Fedotkin
8. [GitHub Enterprise SAML Authentication Bypass (CVE-2024-4985 / CVE-2024-9487)](https://projectdiscovery.io/blog/github-enterprise-saml-authentication-bypass) - ProjectDiscovery

###### HTTP Request Smuggling Desync Attack

1. [HTTP Request Smuggling Desync Attack](https://github.com/nachiketrathod/HTTP.Request.Smuggling.Desync.Attack)
2. [HTTP Desync Attacks: Request Smuggling Reborn](https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn) - [James Kettle](https://twitter.com/albinowax)
3. [Browser-Powered Desync Attacks: A New Frontier in HTTP Request Smuggling](https://portswigger.net/research/browser-powered-desync-attacks) - [James Kettle](https://twitter.com/albinowax)
4. [Unveiling TE.0 HTTP Request Smuggling: Discovering a Critical Vulnerability in Thousands of Google Cloud Websites](https://www.bugcrowd.com/blog/unveiling-te-0-http-request-smuggling-discovering-a-critical-vulnerability-in-thousands-of-google-cloud-websites/) - [Paolo Arnolfo](https://twitter.com/sw33tLie)
5. [Funky chunks: abusing ambiguous chunk line terminators for request smuggling](https://w4ke.info/2025/06/18/funky-chunks.html) - [Jeppe Bonde Weikop](https://twitter.com/__w4ke)
6. [HTTP/1.1 must die: the desync endgame](https://portswigger.net/research/http1-must-die) - [James Kettle](https://twitter.com/albinowax)
7. [CRLF-Powered Desync Attacks: Beheading HTTP Streams](https://portswigger.net/research/crlf-powered-desync-attacks) - [Tom Stacey](https://twitter.com/t0xodile)

###### Research Papers

1. [The Complete Guide to CORS (In)Security](https://www.bedefended.com/papers/cors-security-guide) - [Davide Danelon](https://twitter.com/TwiceDi)
2. [Web Cache Deception Escalates!](https://www.usenix.org/conference/usenixsecurity22/presentation/mirheidari) - Seyed Ali Mirheidari et al.
3. [Cookie Crumbles: Breaking and Fixing Web Session Integrity](https://www.usenix.org/conference/usenixsecurity23/presentation/squarcina) - Marco Squarcina et al.
4. [Framing Frames: Bypassing Wi-Fi Encryption by Manipulating Transmit Queues (PDF)](https://papers.mathyvanhoef.com/usenix2023-wifi.pdf) - Domien Schepers, Aanjhan Ranganathan & Mathy Vanhoef
5. [Terrapin Attack: Breaking SSH Channel Integrity By Sequence Number Manipulation](https://terrapin-attack.com/) - Fabian Bäumer, Marcus Brinkmann & Jörg Schwenk
6. [A Flushing Attack on the DNS Cache](https://www.usenix.org/conference/usenixsecurity24/presentation/afek) - Yehuda Afek et al.
7. [ResolverFuzz: Automated Discovery of DNS Resolver Vulnerabilities with Query-Response Fuzzing](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-qifan) - Qifan Zhang et al.
8. [Rethinking the Security Threats of Stale DNS Glue Records](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-yunyi-rethinking) - Yunyi Zhang et al.
9. [Stateful Least Privilege Authorization for the Cloud](https://www.usenix.org/conference/usenixsecurity24/presentation/cao-leo) - Leo Cao et al.
10. [WEBRR: A Forensic System for Replaying and Investigating Web-Based Attacks in The Modern Web](https://www.usenix.org/conference/usenixsecurity24/presentation/allen) - Joey Allen et al.

###### Hardware

1. [Unlocking the Silicon - Hardware Reversing an ATmega16A CTF Board](https://blog.dr4cun0.com/posts/unlocking-silicon-hardware-reversing-atmega16a-ctf/)
2. [Recovering the Flags from a DEF CON 34 BBV Firmware Dump](https://blog.dr4cun0.com/posts/defcon-34-bbv-ctf-firmware-dump-writeup/) - [Dhaval](https://twitter.com/17haval)
3. [Inside the DEF CON 34 BBV Badge - Rebuilding the Firmware in C](https://blog.dr4cun0.com/posts/bbv-ctf-2026-badge-firmware-rebuilt-in-c/) - [Dhaval](https://twitter.com/17haval)
4. [Reading an Inverted UART Console on a Cable Set-Top Box](https://blog.dr4cun0.com/posts/reading-an-inverted-uart-set-top-box-console/) - [Dhaval](https://twitter.com/17haval)
5. [Turning an ESP32 into a UART Reader/Writer That Finds the Settings Itself](https://blog.dr4cun0.com/posts/esp32-uart-reader-writer-that-finds-the-settings/) - [Dhaval](https://twitter.com/17haval)
6. [UART Serial Connection to D-Link Router - Complete Guide](https://blog.dr4cun0.com/posts/uart-dlink-router-connection/) - [Dhaval](https://twitter.com/17haval)
7. [How to Hack Hardware using UART](https://www.blackhillsinfosec.com/how-to-hack-hardware-using-uart/) - Ray Felch
8. [Router Analysis Part 1: UART Discovery and SPI Flash Extraction](https://wrongbaud.github.io/posts/router-teardown) - [wrongbaud](https://twitter.com/wrongbaud)
9. [MindShaRE: Hardware Reversing with the Belkin Surf N300 Router](https://www.zerodayinitiative.com/blog/2019/6/6/mindshare-hardware-reversing-with-the-belkin-surf-n300-router) - [Vincent Lee](https://twitter.com/trendytofu)
10. [Extracting BitLocker keys from a TPM](https://pulsesecurity.co.nz/articles/TPM-sniffing) - Denis Andzakovic
11. [Dumping and extracting the SpaceX Starlink User Terminal firmware](https://www.esat.kuleuven.be/cosic/blog/dumping-and-extracting-the-spacex-starlink-user-terminal-firmware/) - Lennert Wouters
12. [How to voltage fault injection](https://www.synacktiv.com/publications/how-to-voltage-fault-injection) - Théo Gordyjan
13. [Breaking Espressif's ESP32 V3: Program Counter Control with Computed Values using Fault Injection](https://www.usenix.org/conference/woot24/presentation/delvaux) - Jeroen Delvaux et al.
14. [nRF52 Debug Resurrection (APPROTECT Bypass) Part 1](https://www.limitedresults.com/results/nrf52-debug-resurrection-approtect-bypass) - LimitedResults
15. [nRF52 Debug Resurrection (APPROTECT Bypass) Part 2](https://www.limitedresults.com/results/nrf52-debug-resurrection-approtect-bypass-part-2) - LimitedResults
16. [Pwn the ESP32 Forever: Flash Encryption and Sec. Boot Keys Extraction](https://limitedresults.com/results/pwn-the-esp32-forever-flash-encryption-and-sec-boot-keys-extraction) - LimitedResults
17. [Enter the EFM32 Gecko](https://limitedresults.com/results/enter-the-efm32-gecko) - LimitedResults
18. [Nuvoton M2351 MKROM (ARMv8-M TrustZone Fault Injection)](https://limitedresults.com/results/nuvoton-m2351-mkrom-armv8-m-trustzone) - LimitedResults
19. [Espressif ESP32: Glitching The OTP Data Transfer](https://raelize.com/blog/espressif-systems-esp32-glitching-otp-transfer/) - Raelize
20. [Google Wifi Pro: Glitching from Root to EL3](https://raelize.com/blog/google-wifi-pro-glitching-from-root-to-el3-part-1-characterization/) - Raelize
21. [setresuid: Glitching Google TV Streamer from ADB to Root (PDF)](https://raelize.com/upload/research/2025/hwio-nl-2025_setresuid-glitching-google-tv-streamer-from-adb-to-root.pdf) - Raelize
22. [Bypassing debug password protection on the RH850 family using fault injection](https://blog.quarkslab.com/bypassing-debug-password-protection-on-the-rh850-family-using-fault-injection.html) - Philippe Azalbert
23. [Laser Fault Injection on a Budget: RP2350 Edition](https://courk.cc/rp2350-challenge-laser) - Courk
24. [Replicant: Reproducing a Fault Injection Attack on the Trezor One](https://voidstarsec.com/blog/replicant-part-1) - [wrongbaud](https://twitter.com/wrongbaud)
25. [Alternative Approaches for Fault Injection Countermeasures (Part 3)](https://www.nccgroup.com/research/alternative-approaches-for-fault-injection-countermeasures-part-33/) - NCC Group
26. [COSIC research exposes fundamental hardware flaw in highly protected cloud servers (Battering RAM)](https://www.esat.kuleuven.be/cosic/news/cosic-research-exposes-fundamental-hardware-flaw-in-highly-protected-cloud-servers/) - COSIC (KU Leuven)
27. [Hardware Debugging for Reverse Engineers Part 2: JTAG, SSDs and Firmware Extraction](https://wrongbaud.github.io/posts/jtag-hdd/) - [wrongbaud](https://twitter.com/wrongbaud)
28. [Brushing Up on Hardware Hacking Part 3 - SWD and OpenOCD](https://voidstarsec.com/blog/brushing-up-part-3) - [wrongbaud](https://twitter.com/wrongbaud)
29. [JTAG Hacking with a Raspberry Pi](https://voidstarsec.com/blog/jtag-pifex) - [wrongbaud](https://twitter.com/wrongbaud)
30. [Extending Scapy for Hardware Reverse Engineering](https://voidstarsec.com/blog/scapy-spi-reconstruction) - [wrongbaud](https://twitter.com/wrongbaud)
31. [A Beginners Guide to I2C and Parallel Flash Extraction](https://voidstarsec.com/blog/i2c-parallel-flash) - [wrongbaud](https://twitter.com/wrongbaud)
32. [Hardware Hacking 101: Getting a root shell via UART](https://riverloopsecurity.com/blog/2020/01/hw-101-uart/) - Taylor Centers
33. [Hardware Hacking 101: Interfacing With SPI](https://riverloopsecurity.com/blog/2020/02/hw-101-spi/) - Anthony DeLorenzo
34. [Hardware Hacking 101: Introduction to JTAG](https://riverloopsecurity.com/blog/2021/05/hw-101-jtag/) - Sue Mohieldin
35. [Practical Reverse Engineering Part 1 - Hunting for Debug Ports](https://jcjc-dev.com/2016/04/08/reversing-huawei-router-1-find-uart/) - Juan Carlos Jimenez
36. [Practical Reverse Engineering Part 5 - Digging Through the Firmware](https://jcjc-dev.com/2016/12/14/reversing-huawei-5-reversing-firmware/) - Juan Carlos Jimenez
37. [Exploiting zero days in abandoned hardware](https://blog.trailofbits.com/2025/07/25/exploiting-zero-days-in-abandoned-hardware/) - Trail of Bits
38. [Write-Up: SPI Flash for Bug Bounty Hunters](https://www.bugcrowd.com/resources/levelup/writeup-spi-flash-for-bug-bounty-hunters/) - Bugcrowd
39. [Firmware Security Testing Methodologies Compared](https://www.ioactive.com/firmware-security-testing-methodology/) - Andrew McDonnell
40. [DroneSec EMFI Research (PDF)](https://www.ioactive.com/wp-content/uploads/2025/05/DroneSec-GGonzalez.pdf) - IOActive

###### Miscellaneous

1. [Combining host header injection and lax host parsing serving malicious data](https://labs.detectify.com/2016/10/24/combining-host-header-injection-and-lax-host-parsing-serving-malicious-data/) - [Detectify](https://twitter.com/detectify)
2. [Compromising Apache Tomcat via JMX access](https://www.nccgroup.trust/uk/about-us/newsroom-and-events/blogs/2017/february/compromising-apache-tomcat-via-jmx-access/) `broken link` - NCC Group UK
3. [Facebook's Bug - Unauthorized access to credit/prepaid card details](https://pranavhivarekar.in/2017/02/11/facebooks-bug-unauthorized-access-to-credit-card-details-limited-of-any-user/) `broken link` - [Pranav Hivarekar](https://twitter.com/HivarekarPranav)
4. [Constructing an XSS vector, using no letters](https://inventropy.us/blog/constructing-an-xss-vector-using-no-letters) `broken link` - [Charles Neill](https://twitter.com/ccneill)
5. [Order Facebook Friends by Facebook Recruiting Technical Coefficient](http://philippeharewood.com/order-facebook-friends-by-facebook-recruiting-technical-coefficient/) - [Philippe Harewood](https://twitter.com/phwd)
6. [Web Cache Deception Attack](http://omergil.blogspot.in/2017/02/web-cache-deception-attack.html) - [Omer Gil](https://twitter.com/omer_gil)
7. [Hacking Slack using postMessage and WebSocket](https://labs.detectify.com/2017/02/28/hacking-slack-using-postmessage-and-websocket-reconnect-to-steal-your-precious-token/) - [Frans Rosén](https://twitter.com/fransrosen)
8. [Stealing Messenger.com Login Nonces](https://stephensclafani.com/2017/03/21/stealing-messenger-com-login-nonces/) `broken link` - [Stephen Sclafani](https://twitter.com/Stephen)
9. [Escaping a Python sandbox with a memory corruption bug](https://medium.com/@gabecpike/python-sandbox-escape-via-a-memory-corruption-bug-19dde4d5fea5) - Gabe Pike
10. [Uploading web.config for Fun and Profit 2](https://soroush.secproject.com/blog/2019/08/uploading-web-config-for-fun-and-profit-2/) `broken link` - [Soroush Dalili](https://twitter.com/irsdl)
11. [Top 10 web hacking techniques of 2025](https://portswigger.net/research/top-10-web-hacking-techniques-of-2025) - [James Kettle](https://twitter.com/albinowax)
12. [Top 10 web hacking techniques of 2024](https://portswigger.net/research/top-10-web-hacking-techniques-of-2024) - [James Kettle](https://twitter.com/albinowax)
13. [Practical Web Cache Poisoning](https://portswigger.net/research/practical-web-cache-poisoning) - [James Kettle](https://twitter.com/albinowax)
14. [Gotta cache 'em all: bending the rules of web cache exploitation](https://portswigger.net/research/gotta-cache-em-all) - Martin Doyhenard
15. [ChatGPT Account Takeover - Wildcard Web Cache Deception](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html) - [Harel](https://twitter.com/h4r3l)
16. [Next.js, cache, and chains: the stale elixir](https://zhero-web-sec.github.io/research-and-things/nextjs-cache-and-chains-the-stale-elixir) - [Rachid Allam](https://twitter.com/zhero___)
17. [Listen to the whispers: web timing attacks that actually work](https://portswigger.net/research/listen-to-the-whispers-web-timing-attacks-that-actually-work) - [James Kettle](https://twitter.com/albinowax)
18. [Account hijacking using "dirty dancing" in sign-in OAuth-flows](https://labs.detectify.com/writeups/account-hijacking-using-dirty-dancing-in-sign-in-oauth-flows/) - [Frans Rosén](https://twitter.com/fransrosen)
19. [OAuth Non-Happy Path to ATO](https://blog.voorivex.team/oauth-non-happy-path-to-ato) - [Omid](https://twitter.com/omidxrz)
20. [Hijacking OAUTH flows via Cookie Tossing](https://labs.snyk.io/resources/hijacking-oauth-flows-via-cookie-tossing/) - Elliot Ward
21. [Cross-Site ETag Length Leak](https://blog.arkark.dev/2025/12/26/etag-length-leak) - [Takeshi Kaneko](https://twitter.com/arkark_)
22. [DoubleClickjacking: A New Era of UI Redressing](https://www.paulosyibelo.com/2024/12/doubleclickjacking-what.html) - [Paulos Yibelo](https://twitter.com/PaulosYibelo)
23. [SMTP Smuggling - Spoofing E-Mails Worldwide](https://sec-consult.com/blog/detail/smtp-smuggling-spoofing-e-mails-worldwide/) - [Timo Longin](https://twitter.com/timolongin)
24. [Leaked Secrets and Unlimited Miles: Hacking the Largest Airline and Hotel Rewards Platform](https://samcurry.net/points-com) - [Sam Curry](https://twitter.com/samwcyo)
25. [Heartbleed at Slack's Status Server](https://blog.dr4cun0.com/posts/heartbleed-at-slacks-status-server/) - [Dhaval](https://twitter.com/17haval)
26. [Silently Using Facebook XMPP](https://blog.dr4cun0.com/blog/silently-using-facebook-xmpp/) - [Dhaval](https://twitter.com/17haval)
27. [Common OAuth Vulnerabilities](https://blog.doyensec.com/2025/01/30/oauth-common-vulnerabilities.html) - Jose Catalan & Szymon Drosdzol
28. [Building a Secure Electron Auto-Updater](https://blog.doyensec.com/2026/02/16/electron-safe-updater.html) - Michael Pastor

###### Extras

1. [Everything you need to know about HTTP security headers](https://blog.appcanary.com/2017/http-security-headers.html)
2. [Helmet JS](https://helmetjs.github.io/docs/) `broken link`
3. [GitHub's post-CSP journey](https://githubengineering.com/githubs-post-csp-journey/) - [Patrick Toomey](https://twitter.com/patricktoomey)
4. [CORS — a guided tour](https://medium.com/statuscode/cors-a-guided-tour-4e72230a8739#.bqddn2c22) - Martin Splitt
5. [Client Side Encryption Bypass](https://bhattsameer.github.io/2021/01/01/client-side-encryption-bypass-part-1.html) - [Sameer Bhatt](https://twitter.com/sameer_bhatt5)
6. [XS-Leaks Wiki](https://xsleaks.dev/)
7. [CSPT Resources](https://blog.doyensec.com/2025/03/27/cspt-resources.html) - Maxence Schmitt
8. [CORS (cross-origin resource sharing) Tutorial & Examples](https://portswigger.net/web-security/cors) - PortSwigger

###### Credits

###### Categories

- [LtR101: Web Application Testing Methodologies](https://blog.zsec.uk/ltr101-methodologies/) - [Andy](https://twitter.com/ZephrFish)
