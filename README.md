![Jainam Shah · Cybersecurity, cryptography and cloud security](https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/ninety-seconds.svg#identity)

<a name="about-me"></a>

## <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#about" width="25" height="25" alt=""> About Me

I’m **Jainam Shah**, a Computer Science and Engineering graduate interested in cybersecurity, cryptography and cloud security. I use **Python** and **SQL** to investigate a question I keep coming back to.

**When does a small change in the evidence change the conclusion?**

[<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#linkedin" alt="LinkedIn" width="124">](https://www.linkedin.com/in/jainamshah1182) [<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#email" alt="Email" width="124">](mailto:jainam2711s@gmail.com) [<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#x" alt="X" width="124">](https://x.com/Jainam1182)

<a name="ninety-seconds"></a>

## <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#logs" width="25" height="25" alt=""> Four sign-ins. Ninety seconds.

One account, two IP addresses. My Web Log Analyzer flags a successful sign-in after **three failures** on the same account within a chosen time window.

![Synthetic timeline for user-17. Failed at 09:00:00 and 09:00:30 from 192.0.2.42, then failed at 09:01:00 and succeeded at 09:01:30 from 192.0.2.43 UTC.](https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/ninety-seconds.svg#replay)

**Would the alert still fire if you shortened the window from five minutes to one?**

<details>
<summary><strong>Reveal the answer and what I’d check next</strong></summary>

**No.** At 09:01:30, the first failure is already 90 seconds old. At most two failures fit inside the last minute. The rule needs three.

The IP address changed before the successful sign-in. That could be as ordinary as switching from Wi-Fi to mobile data. I’d check the session and multi-factor authentication records and confirm the sign-in with the account owner.

</details>

[Replay the synthetic case in the live demo →](https://jainam1182s.github.io/Python-Web-Log-Analyzer/)  
Choose **SOC Simulation → Mixed sample → Success after failures** and change the window.

<a name="selected-projects"></a>

## <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#projects" width="25" height="25" alt=""> Selected projects

<a name="web-log-analyzer"></a>

### <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#logs" width="21" height="21" alt=""> Web Log Analyzer

[<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#repo" alt="View Web Log Analyzer repository" width="148">](https://github.com/Jainam1182s/Python-Web-Log-Analyzer) [<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#demo" alt="Open Web Log Analyzer live demo" width="148">](https://jainam1182s.github.io/Python-Web-Log-Analyzer/)

I built this dashboard so you can go from an alert to the exact log entries that triggered it. The local dashboard runs **40 checks** and exports findings as PDF, JSON or CSV.

The original project uses **PostgreSQL**. The local demo uses **SQLite** and runs without a separate database server.

<a name="web-vulnerability-scanner"></a>

### <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#shield" width="21" height="21" alt=""> Web Vulnerability Scanner

[<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#repo" alt="View Web Vulnerability Scanner repository" width="148">](https://github.com/Jainam1182s/Python-Web-Vulnerability-Scanner)

This Python tool flags missing HTTP security headers during authorized reviews. Its color-coded terminal report helps separate what a server returned from what still needs investigation.

<details>
<summary><strong>How I read a missing-header finding</strong></summary>

A response without a Content-Security-Policy header tells me which safeguard was absent from that response. It doesn’t tell me whether a script could run. I’d record the observation separately from any confirmed vulnerability.

</details>

<a name="background"></a>

## <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#school" width="25" height="25" alt=""> Background

**Computer Engineering Graduate**  
Drs. Kiran & Pallavi Patel Global University · Vadodara, Gujarat, India

[<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#kpgu" alt="Visit the KPGU website" width="148">](https://www.kpgu.ac.in/)

<a name="tools-i-use"></a>

## <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/section-icons.svg#tools" width="25" height="25" alt=""> Tools I use

<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#python" alt="Python" width="124"> <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#sql" alt="SQL" width="124"> <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#streamlit" alt="Streamlit" width="124">

<img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#postgres" alt="PostgreSQL" width="124"> <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#sqlite" alt="SQLite" width="124"> <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#mysql" alt="MySQL" width="124"> <img src="https://raw.githubusercontent.com/Jainam1182s/Jainam1182s/main/signature-badges.svg#cloud" alt="Google Cloud" width="124">
