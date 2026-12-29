Hi, I'm Zeshi Tech (择势技术) 👋

10+ Years QA Engineering → Mobile & Web Protocol Security Research · Kernel-Level Diagnostics · Python Data Systems

十年软件测试开发转移动/Web 协议安全实战 · 五层网络与内核态观测 · 现代 Web 防护机制研究 · 脱敏深度案例分享

🧭 Engineering Identity / 技术定位

I focus on root-cause protocol diagnostics, runtime observability, and architectural analysis across Android, iOS, Mini-Programs, and modern Web stacks.

Everything published under Zeshi Tech (择势技术) follows a strict engineering philosophy: understand the underlying mechanism first, share reproducible diagnostic thinking, and keep all case studies strictly desensitized (architecture & methodology only — no target naming, no proprietary source leaks).

🔬 Core Technical Depth / 核心技术栈与研究纵深
1. Mobile 5-Layer Network & Kernel-Level Observability (Android & iOS)
L0–L1 (Proxy & Network Layer): Android 7–15 (Conscrypt APEX) / iOS CA trust chains, VPN-layer interception, HTTP/2 & WebSocket (WSS) stream reconstruction.
L2–L3 (Runtime & Static Diagnostics): Dynamic instrumentation (Frida, JCE / CommonCrypto runtime observation), cross-platform networking internals (Flutter / Cronet / custom TLS stacks), and Mini-Program runtime tracing (WMPF).
L4 (Kernel-Level Non-Intrusive Tracing): Zero-injection plaintext & behavioral observation via Linux tracefs uprobe / kernel hooks on hardened environments where user-space instrumentation is blocked.
2. Modern Web Protection & Browser Runtime Architecture
Comparative mechanism research and engineering feasibility analysis across major web defense architectures: Akamai Bot Manager, Kasada, Reese84, and Cloudflare Turnstile.
Methodology: Unified seq timeline tracing (CDP + network + storage + JS runtime correlation), single-variable isolation matrices, TLS/HTTP2 & browser runtime consistency analysis, and trade-off modeling between real-engine execution vs. offline protocol modeling.
3. Protocol Cryptography & VM Architecture Analysis
Systematic verification of request integrity schemes (HMAC / AES / RSA / custom hash & cipher variants) through deterministic input-output validation.
Structural analysis of obfuscated JS virtual machines (JSVMP stack-based & register-based profiles) and execution-trace replay methodologies.
4. Python Diagnostic Tooling & Public Data Engineering
Dependency-light diagnostic scripts, automated sanitization & credential-leak scanners, and high-reliability public dataset cleaning / deduplication / normalization pipelines.
🗂️ Desensitized Research & Case Study Roadmap / 脱敏实战与深度专题

All notes focus purely on architecture, root-cause isolation, and defensive/diagnostic methodology — real targets anonymized, sensitive logic redacted.

Track	Topic / Desensitized Case Study	Depth	Status
Mobile Diagnostics	Mobile HTTPS Debugging Checklist: Android 7–15 CA Pitfalls & 3-Step Proxy Isolation	Foundation	✅ Published
Cross-Platform	Flutter Networking Internals: Why iOS VPN Capture Works While Android Stays Silent	Intermediate	✅ Published
Methodology	The 5-Layer Mobile Network Diagnostics Map (L0 Proxy → L4 Kernel Observation)	Architecture	✍️ Planned
Kernel Tracing	Non-Intrusive TLS Observation on Hardened Flutter Apps via Linux tracefs uprobe	Advanced	✅ Published (CN)
Runtime Window	Analyzing Ultra-Short Initialization Windows (28ms Decision Gates) in Mobile Runtimes	Advanced	✅ Published (CN)
Web Defense	Engineering Feasibility Modeling for Modern Web Protections (Akamai / Reese84 / Kasada / Turnstile)	Advanced	📌 Roadmap
VM & Protocol	From Black-Box Guessing to Unified Timeline Tracing & Single-Variable Isolation	Advanced	📌 Roadmap
📦 Open-Source Repositories / 开源项目与手册
mobile-network-diagnostics-guide — 5-Layer Mobile Network Diagnostics & HTTPS/TLS Troubleshooting Guide (Android & iOS).
qa-log-sanitizer — Zero-dependency Python CLI & library to scan and sanitize QA logs, HTTP traces, HAR captures, and JSON/JSONL files before sharing.
🛠️ Daily Toolbox / 常用工具与技术栈
text
Languages      : Python · JavaScript / TypeScript · Go · C · Shell
Mobile & Kernel: Android (AOSP/Kernel/uprobe) · iOS · Frida · unidbg · mitmproxy · Reqable
Web & Runtime  : Chrome DevTools Protocol (CDP) · SpiderMonkey / Node VM · Playwright · curl_cffi
Data & QA      : pandas · OpenCV · OpenPyXL · Structured Trace & Sanitization Pipelines
⚖️ Ethics & Compliance Boundary / 合规与安全底线

All research notes, architectural write-ups, and open-source utilities published here are strictly limited to authorized security testing, self-owned application diagnostics, public data engineering, and technical education.

No targeting of unauthorized systems or private user data.
No publication of proprietary source code, credentials, or ready-to-abuse bypass tools.
📫 Connect / 技术交流
Full-Network Technical Brand: Search Zeshi Tech / 择势技术 (or 择势 in security communities).
Discussion: Open an Issue or Discussion in any public repository here for authorized QA diagnostics, protocol architecture exchange, or data pipeline topics.
