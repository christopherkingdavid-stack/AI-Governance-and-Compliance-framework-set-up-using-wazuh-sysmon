# AI-Governance-and-Compliance-framework-set-up-using-wazuh-sysmon

How I Built an AI Platform Detection System Using Sysmon + Wazuh SIEM — And What Nearly Broke Me
After 4 days of troubleshooting, late nights, deep research, and digging through forums, documentation, and community threads, I finally got this pipeline working — and I think it solves a real problem that many organizations haven’t addressed yet.The Problem I Was Solving
Many companies, schools, hospitals, and government institutions have policies — formal or informal — against using AI platforms like ChatGPT, Gemini, Claude, or installing AI-powered applications on work or school-owned devices. The reasons vary: data privacy, compliance, academic integrity, or simply not wanting sensitive information fed into external AI systems.
But here’s the gap: most organizations have no visibility into whether this is actually happening.
Users can visit these platforms through a browser in seconds. AI tools can be silently installed as extensions or applications. Without monitoring, IT and security teams are completely blind to it.
I set out to fix that.

The Pipeline: Sysmon → Wazuh Agent → Wazuh Manager → Dashboard
Here’s how the detection system works end to end:
1. Sysmon Configuration (Windows Endpoint)
I configured Sysmon on the monitored Windows endpoint with a custom XML config targeting three key event types:
	∙	Event ID 22 (DNS Query) — captures every DNS lookup made on the machine. By monitoring for domains like chat.openai.com, gemini.google.com, claude.ai, copilot.microsoft.com and others, we can detect when a user visits or attempts to access an AI platform — even if they’re using a browser with no proxy in place.
	∙	Event ID 11 (File Create) — captures file creation events on the system. This is particularly powerful for catching AI application installations at the earliest possible stage. When a user downloads an AI desktop application such as the ChatGPT app, Copilot, or any other AI tool, the installer file is written to disk before anything else happens. Event ID 11 catches it at that exact moment — before the installation even completes. By targeting known installer file name patterns and download paths associated with AI platforms, you can detect the attempt to install the application the second the file lands on the machine.
	∙	Event ID 13 (Registry Value Set) — captures registry modifications associated with AI application installations. Once an AI tool is installed and configured on a system, it writes to the Windows registry. This acts as a second layer of detection, confirming installation completion and capturing persistence mechanisms that AI applications set up on the endpoint.
Together these three event types create a detection chain that covers the full lifecycle: the user visits the platform via DNS, downloads the installer which is caught by file creation monitoring, and if they complete the installation it is confirmed through registry activity. You are catching the behavior at every stage.
The Sysmon config was deliberately scoped to these three event types to keep noise low and detections meaningful.
2. Wazuh Agent (Windows Endpoint)
The Wazuh agent was configured to forward Sysmon logs to the manager using the eventchannel format
This tells the agent to pull directly from the Sysmon operational log channel and ship everything to the Wazuh manager in real time.
3. Wazuh Manager (Detection Rules)
Custom rules were written in local_rules.xml to surface the Sysmon events on the dashboard — more on why this was necessary below.
4. Custom Dashboard (Visualization)
Built three visualizations in Wazuh’s OpenSearch dashboard:
	∙	Pie chart — DNS queries broken down by domain
	∙	Bar chart — Query and file creation activity over time, showing spikes
	∙	Data table — Full detail view with domain, file path, application, machine name, and timestamp

The Issues I Ran Into (And What Actually Fixed Them)
This is the part I want to be honest about because I’ve seen a lot of posts that skip the struggle.
Issue 1: Logs not appearing on the dashboard
After extensive research and going through Wazuh community forums, GitHub issues, and documentation, I discovered the actual root cause — and it’s something that catches a lot of people out:
Wazuh’s default Sysmon ruleset sets almost every Sysmon event to level=“0” by design, to prevent alert flooding. Level 0 events are silently discarded and never reach the dashboard.
The logs were arriving at the manager the entire time. They were being processed. They just weren’t being surfaced because the matching rules had no alert level assigned. Digging through Wazuh’s mailing list archives and community threads, I found others had hit the exact same silent wall.
The fix was adding custom rules in local_rules.xml using overwrite=“yes” to replace the default level 0 rules with level 4 rules that actually generate visible alertsFour days. One missing attribute. That’s security engineering.

Issue 2: Chrome and Edge Not Logging DNS Queries Through Sysmon
This one caught me completely off guard during testing and is something I haven’t seen widely documented — so I want to flag it clearly.
When testing DNS query detection (Sysmon Event 22), I noticed that Google Chrome and Microsoft Edge were not generating any DNS logs through Sysmon at all, even when actively browsing to monitored domains.
After researching this, the reason comes down to how both browsers are built:
Chrome and Edge are both built on the Chromium engine, which has its own built-in DNS resolver. By default, both browsers intercept and handle DNS queries internally — bypassing the Windows system DNS stack entirely — as part of their security architecture.
This means Sysmon, which hooks into the Windows DNS Client service, never sees the query. The browser resolves it before the OS even gets involved.
To fix this and allow Sysmon to capture DNS queries from Chrome and Edge, you need to:
	1.	Disable the built-in DNS resolver via Group Policy:
	∙	Open Group Policy Editor (gpedit.msc)
	∙	Navigate to: Computer Configuration → Administrative Templates → Google Chrome (or Microsoft Edge)
	∙	Find and disable the “Built-in DNS client” policy setting
	2.	Disable it via browser Advanced Settings:
	∙	In Chrome: go to Settings → Privacy and Security → Security → turn off “Use secure DNS”
	∙	In Edge: go to Settings → Privacy, search and services → under Security, turn off “Use secure DNS”
Once these settings are changed, both browsers fall back to the Windows DNS stack and Sysmon Event 22 captures their queries as expected.
This is a critical consideration for any organization deploying this type of DNS monitoring — if your users are primarily on Chrome or Edge (which is most organizations), you won’t get full visibility without this additional configuration step.

Who Can Benefit From This Setup
	∙	Schools and Universities — Detect students using AI tools on institution-owned devices where it’s restricted
	∙	Healthcare organizations — Identify if staff are inputting patient data into external AI platforms, a serious HIPAA risk
	∙	Financial institutions — Monitor for unauthorized AI tool usage that could expose sensitive client data
	∙	Enterprises — Enforce AI usage policies and get visibility into shadow AI adoption across endpoints
	∙	Government agencies — Detect access to non-approved AI systems on government machines
This isn’t about distrust — it’s about visibility and compliance. You can’t enforce a policy you can’t see.

Key Takeaways
	∙	Sysmon Events 22, 11, and 13 together create a full detection chain — from the moment a user visits an AI platform, to the installer landing on disk, to the application completing installation
	∙	Event ID 11 is one of the most underutilized Sysmon event types for catching unauthorized software installations at the earliest possible stage — before the install even completes
	∙	Wazuh’s default behavior silently suppresses most Sysmon alerts at level 0 — always check your rule levels before assuming a collection problem
	∙	Chrome and Edge both bypass the Windows DNS stack by default due to their Chromium-based internal DNS resolver — you must disable this via Group Policy or browser settings for Sysmon DNS monitoring to work
	∙	Always verify logs are reaching the manager (archives.log) before assuming the problem is collection — it might just be a visibility rule issue
	∙	Custom dashboards in OpenSearch make this data genuinely actionable for non-technical stakeholders

  



