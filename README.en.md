<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nome-escuro.svg">
  <img src="assets/nome-claro.svg" alt="Rafael dos Santos">
</picture>

I build software with its attackers in mind.

I study Cybersecurity at FIAP in São Paulo, and I'm looking for an **internship in AppSec, DevSecOps or Python backend**.

[LinkedIn](https://www.linkedin.com/in/rafael-dos-santos-b91790258) &nbsp;·&nbsp; [Português](README.md)

<br>

### Projects

**[Sondagem de Votos](https://github.com/rafaeldev-ops/sondagem-de-votos)**<br>
Voting survey system for a sports club, used in production by more than 600 members.

<details>
<summary>Flaws I fixed in Sondagem de Votos</summary>

<br>

- A forged `X-Forwarded-For` IP bypassed the attempt limit, even on the admin login.
- The SMS code hash could be reversed in less than 1 second.
- The confirmation was sent before the response was saved to the database.
- The per-IP limit blocked members who shared their carrier's IP address.

</details>

**[SecuraPy](https://github.com/rafaeldev-ops/GS-Laboratorio-SIEM)**<br>
Educational SIEM in Python that correlates logs and detects attacks. Group project.

**[API attack and defense](https://github.com/rafaeldev-ops/Entrega-CP02-)**<br>
One exploit, two apps: it wins 6 of 6 attacks on the vulnerable one and none on the fixed one.

<br>

### Tools

Python, FastAPI, PostgreSQL, Redis, Docker, GitHub Actions, Nginx and Linux.

<br>

### Before security

I played Overwatch 2 professionally and represented Brazil at the Esports World Cup in Riyadh in 2024 and 2025.
