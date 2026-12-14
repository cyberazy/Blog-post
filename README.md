# Awesome Bug Bounty Blogs

A curated index of blogs, Medium writers and writeup collections from bug bounty hunters and security researchers. It is a good place to learn how real bugs get found, exploited and reported.

This repository is the **blog index**: it only points to places worth following, with one line on what each covers. For an **annotated bibliography** organised by vulnerability class (737 article entries from 276 authors) and by practitioner (31 researcher profiles with 873 indexed techniques, tools and write-ups), see the companion repository [appsec-research-library](https://github.com/cyberazy/appsec-research-library) and its [researchers section](https://github.com/cyberazy/appsec-research-library/tree/main/researchers).

55 entries in total. Contributions are welcome. See [Contributing](#contributing).

## Contents

- [Researcher blogs](#researcher-blogs)
- [Company & research team blogs](#company--research-team-blogs)
- [AI & LLM security](#ai--llm-security)
- [Medium writers](#medium-writers)
- [Writeup collections](#writeup-collections)
- [Archived / no longer updated](#archived--no-longer-updated)
- [Related projects](#related-projects)
- [Contributing](#contributing)
- [License](#license)

## Researcher blogs

- [Abdulrahman Al-Qabandi](https://leucosite.com/) - Browser bug writeups, including Microsoft Edge uXSS, local file disclosure and XSS-to-RCE chains.
- [Alex Inführ (InsertScript)](https://insert-script.blogspot.com/) - Research on browsers, PDF readers and unusual XSS vectors.
- [ArkArk (XS-Spin Blog)](https://blog.arkark.dev/) - Web security and CTF research, including XS-Leaks such as the ETag length leak.
- [David Schütz](https://bugs.xdavidhu.me/) - The stories behind his best bug bounty finds, from Google to Tesla.
- [David Sopas](https://www.davidsopas.com/) - Web vulnerability research, Reflected File Download (RFD) and red-team hardware notes.
- [Dhiyaneshwaran (Geek Freak)](https://dhiyaneshgeek.github.io/) - Bug bounty, CTF, cloud and AWS security writeups.
- [Diego (GoDiego)](https://godiego.co/) - Hack The Box and bug bounty writeups.
- [Frederik Braun](https://frederikbraun.de/archives.html) - Web and browser security from a Firefox security engineer, including the Sanitizer API and HTML injection.
- [Ghostlulz](https://www.ghostlulz.com/) - Practical hacking notes on recon, CORS and other web topics.
- [Giorgio Maone (hackademix)](https://hackademix.net/category/security/) - Browser security posts from the author of NoScript.
- [hakluke](https://hakluke.com/) - Personal site of Luke Stephens, with bug bounty tips, tooling and JWT hacking notes.
- [Jorge Cerezo (zere)](https://zere.es/) - Web security writeups, including cache deception chained with client-side path traversal.
- [Joseph Thacker (rez0)](https://josephthacker.com/) - Bug bounty tips plus application and AI security writing.
- [Kayssel (Ruben Santos)](https://www.kayssel.com/) - Offensive security documentation and long-form series on pentesting topics.
- [Keerok](https://keerok.github.io/) - Web and blockchain security research, with writeups on stored XSS and prototype pollution.
- [kevin_mizu](https://mizu.re/) - XSS, DOMPurify and CTF research, including the Intigriti XSS challenge writeups.
- [m0chan](https://blog.m0chan.co.uk/) - Info sec, CTF and red-team notes, including 2FA bypass with Evilginx2.
- [Masato Kinugawa (MKSB)](https://mksben.l0.cm/) - Deep XSS and browser-quirk research from a well-known XSS hunter.
- [Michał Zalewski (lcamtuf)](https://lcamtuf.coredump.cx/) - Homepage of the author of AFL and The Tangled Web, with security research, tools and essays.
- [Omar Espino (omespino)](https://omespino.com/) - Bug bounty writeups on Firebase misconfigurations, SSRF and stored XSS in mobile apps.
- [Omer Gil](https://omergil.blogspot.com/) - Home of the original Web Cache Deception research.
- [Pathon Project - G33k](https://pathonproject.com/g33k/) - AppSec notes and hacking experiments.
- [Rachid Allam (zhero)](https://zhero-web-sec.github.io/research-and-things/) - Next.js cache and middleware research, including CVE-2024-46982 and CVE-2025-29927.
- [Rgjny](https://rgjny.me/) - Bug bounty writeups on authentication and 2FA bypasses.
- [Rhynorater](https://rhynorater.github.io/) - Short writeups and notes on things the author finds interesting, such as the Grafana CVE-2020-13379 chain.
- [s1r1us](https://blog.s1r1us.ninja/) - Client-side, browser and Electron security research.
- [Sam Curry](https://samcurry.net/) - Large-scale web vulnerability research on automakers, online platforms and more.
- [Shubs](https://shubs.io/) - Offensive security and attack surface research.
- [Soroush Dalili](https://soroush.me/blog/) - Web application security research, including IIS/.NET tricks and filter bypasses.
- [Tib3rius](https://tib3rius.com/) - Security research and training material, including a DOM clobbering lab.
- [zonduu](https://zonduu.me/) - Web security writeups, including HTTP request smuggling.

## Company & research team blogs

- [Detectify Labs](https://detectify.com/blog/category/labs) - Writeups, ethical hacker insights and security guidance from Detectify and its crowdsource community.
- [IMQ Minded Security Blog](https://blog.mindedsecurity.com/) - Application security research from the Italian consultancy, covering DOM XSS, mobile app testing and Semgrep rules.
- [RET2 Systems Blog](https://blog.ret2.io/) - Vulnerability research and exploitation, including browser and Pwn2Own work.
- [Searchlight Cyber (Assetnote research)](https://www.slcyber.io/blog) - Research on HTTP smuggling, path confusion and attack surface. The old Assetnote blog now redirects here.
- [SECFORCE - The Lab](https://www.secforce.com/blog/) - Penetration testing research, techniques and tools from SECFORCE.
- [Securitum Pentest Chronicles](https://securitum.com/pentest-chronicles.html) - Penetration testing and web security research from the Polish consultancy, including JWT security.

## AI & LLM security

- [Embrace The Red](https://embracethered.com/blog/) - AI red teaming research on prompt injection and agent exploits, including the Month of AI Bugs series.
- [Noma Labs](https://noma.security/noma-labs) - Vulnerability research on enterprise AI agents, such as the GitHub agentic workflow data leak.

## Medium writers

- [Avanish Pathak](https://avanishpathak.medium.com/) - Android application security and web vulnerability write-ups.
- [Bipin Jitiya (win3zz)](https://medium.com/@win3zz) - Bug bounty write-ups on SSRF, RCE and other web vulnerabilities.
- [lostsec](https://lostsec.medium.com/) - Bug bounty guides, including AI-assisted hunting setups.
- [masimshahzad](https://masimshahzad.medium.com/) - Writeups on SAML, CSRF, OAuth Referer leaks and race conditions.
- [theMiddle on Secjuice](https://secjuice.com/author/themiddle/) - WAF bypass and web attack research, including ModSecurity / OWASP CRS evasion.
- [thexssrat](https://thexssrat.medium.com/) - Bug bounty workflows such as GraphQL introspection to account takeover.
- [zseano](https://zseano.medium.com/) - Bug bounty methodology and findings from the founder of BugBountyHunter.com.

## Writeup collections

- [Critical Thinking Research Lab](https://lab.ctbb.show/) - Technical research posts from the Critical Thinking bug bounty podcast, including CRLF injection and CSP gadgets.
- [Hacklido](https://hacklido.com/) - Community blogging platform for infosec writers.
- [InfoSec Write-ups](https://infosecwriteups.com/) - Large Medium publication that collects community bug bounty, CTF and pentest write-ups.
- [SecurityCipher](https://securitycipher.com/) - Bug bounty tutorials, pentest guides and roadmaps.

## Archived / no longer updated

These sites are still worth reading for their older research, but they are no longer active or their original address no longer works.

- [Brute Logic (Rodolfo Assis)](https://brutelogic.net/research) - XSS cheat sheets, filter/WAF bypass and payload research. *The original blog at brutelogic.com.br/blog ran until December 2024 and was unreachable during the last check. Its posts are indexed at brutelogic.net/research.*
- [Hackmanit](https://www.hackmanit.de/de/blog) - Web and single sign-on security research from the Bochum-based pentest company. *The company has been in liquidation since February 2026. The blog link now redirects to a farewell page.*
- [Krzysztof Kotowicz](http://blog.kotowicz.net/) - Classic research on client-side security, browser extensions, CSP and easyXDM. *Last post in 2016. HTTP only.*
- [Sakurity Blog (Egor Homakov)](https://sakurity.com/blog) - Classic posts on OAuth, Rails and authentication bugs. *Last post in 2016.*
- [The Daily Swig (PortSwigger)](https://portswigger.net/daily-swig) - Web security news and bug bounty coverage. *Closed in March 2023. The link now redirects to the PortSwigger homepage. For current work, see [PortSwigger Research](https://portswigger.net/research).*

## Related projects

- [appsec-research-library](https://github.com/cyberazy/appsec-research-library) - Annotated bibliography of web and application security research: 35 vulnerability classes, 737 entries, with own-word summaries and source links.
- [Researcher profiles](https://github.com/cyberazy/appsec-research-library/tree/main/researchers) - 31 bug bounty researchers and the techniques, tools and write-ups they share, mapped to the same taxonomy.

## Contributing

Know a good bug bounty or security research blog that's missing? Open an issue or a pull request with:

1. The link
2. The author or company name
3. A one-line description

Please add new entries to the right category and keep the list in alphabetical order. Dead links are also good to report.

## License

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work under [CC0-1.0](LICENSE).
