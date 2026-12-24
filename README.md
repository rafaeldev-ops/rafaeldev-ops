<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Rafael dos Santos, AppSec e DevSecOps. Python, Docker, Linux." width="100%">
</picture>

Construo software pensando em como ele vai ser atacado. Estudo Cibersegurança na FIAP, em São Paulo, e me formo em dezembro de 2027.

**Busco estágio em AppSec, DevSecOps ou backend Python.** [Fale comigo no LinkedIn](https://www.linkedin.com/in/rafael-dos-santos-b91790258)

## Projeto principal

### [Sondagem de Votos](https://github.com/rafaeldev-ops/sondagem-de-votos)

[![CI](https://github.com/rafaeldev-ops/sondagem-de-votos/actions/workflows/ci.yml/badge.svg)](https://github.com/rafaeldev-ops/sondagem-de-votos/actions/workflows/ci.yml)

Sistema de sondagem eleitoral que fiz como freelancer para um clube esportivo. Mais de 600 sócios usaram em produção, do cadastro à apuração. FastAPI assíncrono, PostgreSQL, Redis, Docker e Nginx.

Problemas reais que ele me fez resolver:

| O que acontecia | O que mudou |
|---|---|
| O limite por IP bloqueava sócios que dividiam o IP da operadora (CGNAT) | Cooldown por telefone e CPF único, checados antes de gastar SMS |
| Um `X-Forwarded-For` forjado furava o rate limit, até no login do admin | O IP é lido só do trecho escrito pelo proxy confiável |
| O hash do código de SMS podia ser revertido em menos de 1 segundo | HMAC com chave, vinculado ao telefone |
| A resposta de sucesso saía antes de o voto estar gravado | O commit acontece antes da resposta |
| 23 vulnerabilidades conhecidas nas dependências | Zero, com nova verificação toda segunda-feira |

## Outros projetos

- **[SecuraPy](https://github.com/rafaeldev-ops/GS-Laboratorio-SIEM)**: SIEM educacional em Python, feito em grupo na FIAP. Correlaciona logs de autenticação, firewall e web, com regras mapeadas no MITRE ATT&CK.
- **[Ataque e defesa em APIs Flask](https://github.com/rafaeldev-ops/Entrega-CP02-)**: o mesmo exploit vence 6 de 6 ataques no app vulnerável e nenhum no corrigido.

## Ferramentas

- **Backend:** Python, FastAPI, PostgreSQL, Redis
- **Segurança:** Bandit, pip-audit, Trivy, Wireshark, Nmap
- **Infraestrutura:** Docker, GitHub Actions, Nginx, Linux (curso oficial Red Hat RH134)
- **Estudando agora:** LPIC-1, depois AWS

## Antes da segurança

Fui jogador profissional de Overwatch 2 e representei o Brasil na Esports World Cup, em Riade, em 2024 e 2025. Foi lá que meu inglês (C1) virou ferramenta de trabalho.

<details>
<summary>In English</summary>

<br>

I build software with its attackers in mind. I'm a Cybersecurity student at FIAP in São Paulo, graduating in December 2027, and I'm looking for an internship in AppSec, DevSecOps or Python backend.

My main project is a voting survey system used in production by more than 600 members of a sports club, with SAST, dependency and container image scanning on every push. Before security, I played Overwatch 2 professionally and represented Brazil at the Esports World Cup in 2024 and 2025.

</details>
