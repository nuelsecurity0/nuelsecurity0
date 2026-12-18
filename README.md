<div align="center">

<p><code>~/nuelsec · offensive security · BR · PT / EN</code></p>

<h1>Cainã Emanuel (<code>nuelsec</code>)</h1>

<p>
  <b>Pesquisador de Segurança Ofensiva &amp; Founder da GarraIA Sec</b><br />
  <em>Segurança ofensiva com método, paciência e prova — encontro o que os scanners não veem.</em>
</p>

<p>
  <a href="https://nuelsec.netlify.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-0B1220?style=for-the-badge&logo=netlify&logoColor=39D353" alt="Portfólio" /></a>
  <a href="https://bugcrowd.com/h/nuelsec"><img src="https://img.shields.io/badge/Bugcrowd-F26822?style=for-the-badge&logo=bugcrowd&logoColor=white" alt="Bugcrowd" /></a>
  <a href="https://app.hackthebox.com/users/3317706"><img src="https://img.shields.io/badge/Hack_The_Box-1A1A1A?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Hack The Box" /></a>
  <a href="https://beacons.ai/nuelsec"><img src="https://img.shields.io/badge/Links-0B1220?style=for-the-badge&logo=linktree&logoColor=39D353" alt="Links" /></a>
  <a href="mailto:nuelsec@proton.me"><img src="https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

### `[01]` TL;DR

- 💥 **Impacto Real (2026):** **RCE** validado em subdomínio pela inteligência da **PM-SP** + vulnerabilidade validada na **CAIXA.GOV.BR**, com reconhecimento oficial do **CTIR Gov.BR**.
- 🎯 **Especialidade:** Exploração manual de **Web, API, Network & Infra** em superfícies críticas (**Gov & Fintech**) — onde automação para e a lógica começa.
- 🏗️ **Builder (Zero-Trust):** Founder da **GarraIA Sec** — construo ferramentas *open-source* defensivas e operacionais (`Go`, `Node.js`, `Python`, `Bash`, `Win32`).
- 🌐 **Atuação:** Bilíngue (**PT / EN**), aberto a programas de **VDP / Bug Bounty**, colaborações *open-source* e testes autorizados.

---

### `[02]` `~/log` — Resultados Validados

> *Todo item listado abaixo foi validado manualmente, documentado com prova reprodutível e reportado sob escopo autorizado.*

| Alvo / Órgão | Resultado | Ano | Status |
| :--- | :--- | :---: | :---: |
| **PM-SP** | **RCE** em subdomínio com execução remota provada passo a passo e aceita pela inteligência do órgão. | `2026` | ![APROVADO](https://img.shields.io/badge/APROVADO-238636?style=flat-square) |
| **CAIXA.GOV.BR** | Vulnerabilidade validada em superfície federal crítica com evidência e reprodução completa. | `2026` | ![VALIDADA](https://img.shields.io/badge/VALIDADA-238636?style=flat-square) |
| **CTIR Gov.BR** | Reconhecimento oficial da equipe de resposta a incidentes do governo federal brasileiro. | `2026` | ![OFICIAL](https://img.shields.io/badge/OFICIAL-238636?style=flat-square) |

---

### `[03]` `~/projects` — Engenharia & Labs

| Projeto | Descrição | Stack |
| :--- | :--- | :--- |
| 🛡️ **[GarraIA Sec Remote](https://github.com/nuelsecurity0/garraia-sec-remote)** | Plataforma *open-source* de acesso remoto **Zero-Trust** (VNC *loopback-only*) e gestão de frota Windows com túnel WebSocket *outbound*, login **3FA**, bloqueio de IP, controle de input/monitores e auditoria **LGPD**. | `Node.js` · `WebSocket` · `Win32` |
| 🧪 **[Linux Cyber Lab 1](https://github.com/nuelsecurity0/linux-cyber-lab1)** | Servidor Linux intencionalmente vulnerável com ciclo completo **Red Team → Blue Team**: recon, movimento lateral, escalada para `root` e fechamento com análise de logs, regras `auditd` e *hardening* validado por script. | `Linux` · `Bash` · `auditd` |

---

### `[04]` `~/skills` — Superfície & Metodologia

| Frente | Vetores & Foco |
| :--- | :--- |
| **Web Application** | `XSS` · `SSRF` · `SQLi` · Autorização quebrada · Lógica de negócio |
| **API & Auth** | `OAuth` · `JWT` · `IDOR / BOLA` · Endpoints esquecidos e controle de acesso |
| **Network & Infra** | Recon de superfície · Subdomínios órfãos · Serviços expostos · `RCE` · `Smuggling` |
| **Scripting & Report** | Automação de recon/triagem (`Go`, `Python`, `Bash`) · `CVSS` realista · Reprodução limpa |

- **Scanner é apoio, não veredito:** toda descoberta é validada à mão antes de virar report.
- **Raciocínio em cadeia:** um achado menor quase sempre abre caminho para impacto crítico.
- **Report que resolve:** passo a passo executável na primeira tentativa e `CVSS` alinhado ao impacto real.

---

```console
nuelsec@github:~$ neofetch
       .--.         nuelsec@github
      |o_o |        ──────────────────────────────────────────
      |:_/ |        User:     Cainã Emanuel (nuelsec)
     //   \ \       Role:     Offensive Security Researcher
    (|     | )      Org:      Founder @ GarraIA Sec
   /'\_   _/`\      Focus:    Gov & Fintech · Web & API · Infra
   \___)=(___/      Stack:    Go · Node.js · Python · Bash · Win32
                    Lang:     PT / EN (BRT)
                    Status:   validando o que o scanner não vê
```

---

<p align="center">
  <b>Quer testar a segurança de algo seu ou colaborar em pesquisa / open-source?</b><br />
  <a href="https://nuelsec.netlify.app/"><b>nuelsec.netlify.app</b></a> ·
  <a href="mailto:nuelsec@proton.me">nuelsec@proton.me</a>
</p>

<p align="center"><i>"Segurança ofensiva não é sobre ferramenta. É sobre método."</i></p><div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1200&color=39D353&center=true&vCenter=true&width=880&lines=Seguran%C3%A7a+Ofensiva+com+M%C3%A9todo%2C+Paci%C3%AAncia+e+Prova;Founder+%40+GarraIA+Sec+%C2%B7+Engenharia+Zero-Trust;Web+%26+API+%C2%B7+Gov+%26+Fintech;Eu+encontro+o+que+os+scanners+n%C3%A3o+veem" alt="Segurança ofensiva com método, paciência e prova" />

<h1>Cainã Emanuel</h1>

<p><code>nuelsec</code> · Pesquisador de Segurança Ofensiva &amp; Founder da <b>GarraIA Sec</b> · Brasil</p>

<a href="https://nuelsec.netlify.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-0B1220?style=for-the-badge&logo=netlify&logoColor=39D353" alt="Portfólio"></a>
<a href="mailto:nuelsec@proton.me"><img src="https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email"></a>
<a href="https://bugcrowd.com/h/nuelsec"><img src="https://img.shields.io/badge/Bugcrowd-F26822?style=for-the-badge&logo=bugcrowd&logoColor=white" alt="Bugcrowd"></a>
<a href="https://app.hackthebox.com/users/3317706"><img src="https://img.shields.io/badge/Hack_The_Box-1A1A1A?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Hack The Box"></a>
<a href="https://github.com/nuelsecurity0/garraia-sec-remote"><img src="https://img.shields.io/badge/GarraIA_Sec-050505?style=for-the-badge&logo=shield&logoColor=39D353" alt="GarraIA Sec"></a>

</div>

---

Sou Cainã Emanuel (`nuelsec`), pesquisador de segurança ofensiva de 16 anos e fundador da **GarraIA Sec**, com foco em **governo & fintech, web & API** e construção de ferramentas defensivas/operacionais *open-source*. Em 2026, validei falhas na **CAIXA.GOV.BR** e na **PM-SP**, com reconhecimento do **CTIR Gov.BR**.

```console
nuelsec@github:~$ neofetch
       .--.         nuelsec@github
      |o_o |        ────────────────────────────────────────
      |:_/ |        User:     Cainã Emanuel (nuelsec)
     //   \ \       Role:     Offensive Security Researcher
    (|     | )      Org:      Founder @ GarraIA Sec
   /'\_   _/`\      Focus:    Gov & Fintech · Web & API · Zero-Trust
   \___)=(___/      Stack:    Go · Node.js · Python · Bash · Win32
                    Shell:    /bin/offsec
                    Status:   validando o que o scanner não vê
```

---

<p align="center">
  <b>Quer conhecer o trabalho ou trocar ideia sobre segurança?</b><br>
  <a href="https://nuelsec.netlify.app/"><b>nuelsec.netlify.app</b></a> ·
  <a href="mailto:nuelsec@proton.me">nuelsec@proton.me</a>
</p>

<p align="center"><sub>Método, paciência e prova. Todo teste é autorizado e dentro do escopo.</sub></p>

<p align="center"><i>"Segurança ofensiva não é sobre ferramenta. É sobre método."</i></p>
