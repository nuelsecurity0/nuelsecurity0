<div align="center">

<p><code>~/nuelsec · segurança ofensiva · PT / EN</code></p>

<h1>Cainã Emanuel (<code>nuelsec</code>) 🇧🇷</h1>

<p>
  <b>Pesquisador de Segurança Ofensiva · Fundador da GarraIA Sec</b><br />
  <em>Segurança ofensiva baseada em método, paciência e evidência.</em>
</p>

<p>
  <a href="https://nuelsec.fun"><img src="https://img.shields.io/badge/nuelsec.fun-0B1220?style=for-the-badge&logo=gnubash&logoColor=39D353" alt="Portfólio nuelsec.fun" /></a>
  <a href="https://bugcrowd.com/h/nuelsec"><img src="https://img.shields.io/badge/Bugcrowd-F26822?style=for-the-badge&logo=bugcrowd&logoColor=white" alt="Bugcrowd" /></a>
  <a href="https://app.hackthebox.com/users/3317706"><img src="https://img.shields.io/badge/Hack_The_Box-1A1A1A?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Hack The Box" /></a>
  <a href="https://beacons.ai/nuelsec"><img src="https://img.shields.io/badge/Links-0B1220?style=for-the-badge&logo=linktree&logoColor=39D353" alt="Links" /></a>
  <a href="mailto:nuelsec@proton.me"><img src="https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

### `[01]` Resumo

- **Divulgação responsável (2026):** Execução remota de código (RCE) validada em subdomínio pela inteligência da **PM-SP** e vulnerabilidade validada na **CAIXA.GOV.BR**, com reconhecimento oficial do **CTIR Gov.BR**.
- **Atuação técnica:** Análise manual de aplicações **Web, APIs, redes e infraestrutura**, com foco em ambientes públicos e financeiros.
- **Engenharia:** Fundador da **GarraIA Sec**, onde desenvolvo ferramentas *open-source* voltadas a acesso remoto Zero-Trust, defesa e operação (`Go`, `Node.js`, `Python`, `Bash` e `Win32`).
- **Disponibilidade:** Atendimento em português e inglês para programas de divulgação responsável (VDP), *bug bounty*, colaborações *open-source* e avaliações de segurança autorizadas.

---

### `[02]` `~/log` — Resultados Validados

> *Todos os registros abaixo referem-se a achados verificados manualmente, documentados com prova de conceito reprodutível e reportados dentro de escopo autorizado.*

| Instituição | Descrição | Ano | Status |
| :--- | :--- | :---: | :---: |
| **PM-SP** | Execução remota de código (RCE) identificada em subdomínio, documentada passo a passo e validada pela inteligência da instituição. | `2026` | ![APROVADO](https://img.shields.io/badge/APROVADO-238636?style=flat-square) |
| **CAIXA.GOV.BR** | Vulnerabilidade identificada e validada em superfície federal, entregue com evidências e roteiro completo de reprodução. | `2026` | ![VALIDADA](https://img.shields.io/badge/VALIDADA-238636?style=flat-square) |
| **CTIR Gov.BR** | Reconhecimento oficial emitido pelo Centro de Prevenção, Tratamento e Resposta a Incidentes Cibernéticos de Governo. | `2026` | ![OFICIAL](https://img.shields.io/badge/OFICIAL-238636?style=flat-square) |

---

### `[03]` `~/projects` — Projetos Selecionados

| Projeto | Descrição | Tecnologias |
| :--- | :--- | :--- |
| **[GarraIA Sec Remote](https://github.com/nuelsecurity0/garraia-sec-remote)** | Plataforma *open-source* de acesso remoto Zero-Trust (VNC restrito a *loopback*) e gestão de estações Windows, com túnel WebSocket *outbound*, autenticação 3FA, bloqueio por IP, controle de entrada/monitores e trilha de auditoria alinhada à LGPD. | `Node.js` · `WebSocket` · `Win32` |
| **[Linux Cyber Lab 1](https://github.com/nuelsecurity0/linux-cyber-lab1)** | Ambiente Linux intencionalmente vulnerável estruturado para prática completa de ataque e defesa: enumeração, movimentação lateral e elevação de privilégios, seguidos de análise de logs, regras de `auditd` e *hardening* verificado por script. | `Linux` · `Bash` · `auditd` |

---

### `[04]` `~/skills` — Áreas de Atuação e Metodologia

| Frente | Escopo Técnico |
| :--- | :--- |
| **Aplicações Web** | `XSS` · `SSRF` · `SQLi` · Quebra de controle de acesso · Falhas de lógica de negócio |
| **APIs e Autenticação** | `OAuth` · `JWT` · `IDOR / BOLA` · Exposição de endpoints e falhas de autorização |
| **Redes e Infraestrutura** | Mapeamento de superfície · Subdomínios órfãos · Serviços expostos · `RCE` · `HTTP Smuggling` |
| **Automação e Relatórios** | Scripts de apoio em `Go`, `Python` e `Bash` · Classificação `CVSS` fiel ao impacto · Relatórios reprodutíveis |

Ferramentas automatizadas servem como apoio inicial, nunca como conclusão. Cada vulnerabilidade é verificada manualmente, avaliada em cadeia de impacto e documentada para que a equipe responsável consiga reproduzir e corrigir o problema sem ambiguidade.

---
<script src="https://tryhackme.com/badge/t/936968b403196d78271466cb4683d0b00f9671f0e80ef9dd75507d5fba16f73c7e162cd63ecea9978ad8722a2219a9ef?theme=dark"></script>

### `[05]` `~/stats` — Ambiente e Linguagens

```console
nuelsec@github:~$ neofetch
    .-------------.        nuelsec@github
  .'               '.      ──────────────────────────────────────────
 /    ||\\     ||    \     User:     Cainã Emanuel (nuelsec)
|     || \\    ||     |    Role:     Offensive Security Researcher
|     ||  \\   ||     |    Org:      Founder @ GarraIA Sec
|     ||   \\  ||     |    Focus:    Gov & Fintech · Web & API · Infra
 \    ||    \\ ||    /     Stack:    Go · Node.js · Python · Bash · Win32
  \   ||     \\||   /      Origin:   Brasil
   '.             .'       Lang:     PT / EN (BRT)
     '-.       .-'         Site:     https://nuelsec.fun
        '-._.-'            Status:   validando o que o scanner não vê
```

<div align="center">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=nuelsecurity0&layout=compact&hide=html&bg_color=0B1220&title_color=39D353&text_color=C9D1D9&border_color=30363D&hide_border=false" width="420" alt="Linguagens mais usadas no GitHub" />
</div>

---

<p align="center">
  <b>Para contato profissional, avaliações autorizadas ou colaboração em projetos:</b><br />
  <a href="https://nuelsec.fun"><b>nuelsec.fun</b></a> ·
  <a href="mailto:nuelsec@proton.me">nuelsec@proton.me</a>
</p>

<p align="center"><sub>Todo teste é conduzido exclusivamente sob autorização prévia e dentro do escopo definido.</sub></p>

<p align="center"><i>"Segurança ofensiva não é sobre ferramenta. É sobre método."</i></p>
