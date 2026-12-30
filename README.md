<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Diego Costa — Software Engineer at Cobli" src="./assets/header-dark.svg" width="100%" />
</picture>

<br />

<p align="center">
  <a href="https://www.linkedin.com/in/diegocostacs/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://meet-diego.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-161B22?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://openbudgetapp.com.br/"><img src="https://img.shields.io/badge/OpenBudget_Live-1A7F37?style=for-the-badge&logoColor=white" alt="OpenBudget Live" /></a>
  <a href="mailto:diegocosta.contato2021@gmail.com"><img src="https://img.shields.io/badge/Email-24292F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### Behind the code

I'm a Software Engineer at **Cobli**, working across backend and frontend on the internal products that keep the company's operation moving — from **sales** and **order picking** to **inventory control** and **device installation scheduling**.

Most of my work revolves around reliability and flow across distributed services: making sure operational state stays consistent when events cross system boundaries (event-driven pipelines with **Kafka** and the **Transactional Outbox** pattern), shipping clean **Kotlin** APIs and **React** interfaces, and deploying services to **Kubernetes** (on **AWS EC2**), tuning pod replicas and resource allocations as workloads evolve.

I embrace an **AI-native, spec-driven workflow** using **Claude Code CLI** to accelerate delivery without cutting corners on architecture or code clarity.

> *"AI is a tool — a means to an end, never a substitute for what I already know how to build."*

---

### Some cool projects I'm working on

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>🪙 <a href="https://openbudgetapp.com.br/">OpenBudget</a></h3>
      <p>
        <a href="https://openbudgetapp.com.br/"><img src="https://img.shields.io/badge/Live-openbudgetapp.com.br-1A7F37?style=flat-square" alt="Live" /></a>
        <a href="https://github.com/DiegoCostaCode/OpenBudget---ClareIA"><img src="https://img.shields.io/badge/Repo-API-161B22?style=flat-square&logo=github" alt="Backend Repo" /></a>
        <a href="https://github.com/DiegoCostaCode/Openbudget-web"><img src="https://img.shields.io/badge/Repo-Web-161B22?style=flat-square&logo=github" alt="Frontend Repo" /></a>
      </p>
      <p>Most personal finance apps perform an autopsy on past spending — charts showing what already went wrong. <b>OpenBudget</b> flips that model toward <b>projected cash flow</b>: answering in real time how a decision today affects your balance tomorrow and at month-end.</p>
      <p>Built end-to-end as a real production system (Java &amp; Angular, self-hosted on OCI ARM64 behind Caddy and Cloudflare), featuring a 12-month recurrence engine, daily <i>safe-to-spend</i> calculations, strict schema isolation, hardened cookie-based sessions with refresh rotation, and a distraction-free ledger interface.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔪 <a href="https://github.com/DiegoCostaCode/myknifemylife">my-knife-my-life</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Rust-Market_Radar-BC4C00?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
        <a href="https://github.com/DiegoCostaCode/myknifemylife"><img src="https://img.shields.io/badge/Repo-myknifemylife-161B22?style=flat-square&logo=github" alt="myknifemylife Repo" /></a>
      </p>
      <p>Hunting undervalued CS2 skins manually — or trusting generic reference prices — breaks down quickly due to illiquid listings and float/pattern traps.</p>
      <p>Built in <b>Rust</b> (Ports &amp; Adapters) strictly on official APIs, it separates deterministic pricing math from qualitative analysis: cross-checking reference price, active floor, and real sales history under dynamic rate-limit budgets, while emitting compact tabular reports (~70% fewer tokens than JSON) designed for LLM reasoning.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📣 <a href="https://github.com/DiegoCostaCode/notify-hub">notify-hub</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Go-Event_Hub-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
        <a href="https://github.com/DiegoCostaCode/notify-hub"><img src="https://img.shields.io/badge/Repo-notify--hub-161B22?style=flat-square&logo=github" alt="notify-hub Repo" /></a>
      </p>
      <p>Hardcoding notification channels and credentials inside every service or automation script creates brittle coupling.</p>
      <p><b>notify-hub</b> is a personal event-driven broker worker in <b>Go</b> backed by RabbitMQ: producers in any language publish neutral events, while the hub handles manual acknowledgements, backoff retries, and Dead Letter Queues — delivering structured mobile alerts in ~1s without blocking upstream workloads.</p>
    </td>
  </tr>
</table>

---

### The journey so far

- **Cobli** · *Software Engineer* — Owning backend and frontend features across internal operational systems (sales, order picking, inventory, and installation scheduling), with focus on event-driven consistency and reliable production workloads.
- **Accenture (Santander)** · *Backend & Automation Engineer* — Automated high-volume legacy banking workflows, turning manual repetitive execution into audited pipelines and reducing process SLA from **10 minutes to ~1 minute** (~90% efficiency gain across 350+ monthly operations).
- **Vivo Telefônica** · *Full Stack Developer* — Built internal network KPI monitoring portals, backend integration services, and containerized CI/CD delivery pipelines (`Lean Six Sigma Yellow Belt`).

---

### Tools of the trade

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=kotlin%2Cjava%2Cspring%2Creact%2Cangular%2Cts%2Crust%2Cgo&perline=8&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=kotlin%2Cjava%2Cspring%2Creact%2Cangular%2Cts%2Crust%2Cgo&perline=8&theme=light" />
    <img src="https://skillicons.dev/icons?i=kotlin%2Cjava%2Cspring%2Creact%2Cangular%2Cts%2Crust%2Cgo&perline=8&theme=dark" alt="Languages and Frameworks: Kotlin, Java, Spring, React, Angular, TypeScript, Rust, Go" />
  </picture>
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python%2Ckafka%2Crabbitmq%2Cpostgres%2Ckubernetes%2Caws%2Cdocker%2Cgithubactions&perline=8&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=python%2Ckafka%2Crabbitmq%2Cpostgres%2Ckubernetes%2Caws%2Cdocker%2Cgithubactions&perline=8&theme=light" />
    <img src="https://skillicons.dev/icons?i=python%2Ckafka%2Crabbitmq%2Cpostgres%2Ckubernetes%2Caws%2Cdocker%2Cgithubactions&perline=8&theme=dark" alt="Infrastructure and Messaging: Python, Kafka, RabbitMQ, PostgreSQL, Kubernetes, AWS, Docker, GitHub Actions" />
  </picture>
</p>

---

### Shipping in public

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=DiegoCostaCode&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=3FB950&text_color=C9D1D9" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=DiegoCostaCode&show_icons=true&hide_border=true&bg_color=F6F8FA&title_color=0969DA&icon_color=1A7F37&text_color=24292F" />
    <img height="165" src="https://github-stats-extended.vercel.app/api?username=DiegoCostaCode&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=3FB950&text_color=C9D1D9" alt="Diego's GitHub Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=DiegoCostaCode&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=DiegoCostaCode&layout=compact&hide_border=true&bg_color=F6F8FA&title_color=0969DA&text_color=24292F" />
    <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=DiegoCostaCode&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9" alt="Top Languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=DiegoCostaCode&hide_border=true&background=0D1117&ring=58A6FF&fire=3FB950&currStreakLabel=58A6FF&sideLabels=C9D1D9&currStreakNum=F0F6FC&sideNums=F0F6FC&dates=8B949E" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=DiegoCostaCode&hide_border=true&background=F6F8FA&ring=0969DA&fire=1A7F37&currStreakLabel=0969DA&sideLabels=24292F&currStreakNum=1F2328&sideNums=1F2328&dates=57606A" />
    <img height="165" src="https://streak-stats.demolab.com/?user=DiegoCostaCode&hide_border=true&background=0D1117&ring=58A6FF&fire=3FB950&currStreakLabel=58A6FF&sideLabels=C9D1D9&currStreakNum=F0F6FC&sideNums=F0F6FC&dates=8B949E" alt="Diego's GitHub Streak" />
  </picture>
</p>
