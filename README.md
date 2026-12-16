# 🛡️ Laboratórios Práticos — Segurança da Informação

Bem-vindo ao meu repositório de estudos práticos e documentação técnica em **Segurança da Informação**, **Análise de Vulnerabilidades** e **Hardening**. 

Este espaço reúne relatórios estruturados desenvolvidos em ambientes controlados de laboratório (máquinas virtuais isoladas), com foco na identificação de falhas de configuração, análise de tráfego e aplicação de medidas defensivas.

> ⚠️ **Aviso Legal e Ético:** Todos os testes, enumerações e análises documentados neste repositório foram executados exclusivamente em ambientes próprios e isolados de laboratório local para fins estritamente educacionais e de aprendizado defensivo.

---

## 📂 Índice de Relatórios e Laboratórios

| Laboratório | Protocolo / Alvo | Foco da Análise | Documentação |
| :--- | :--- | :--- | :--- |
| **01. Autenticação FTP** | FTP (Porta 21) | Teste de resiliência de credenciais e controle de acesso | [📄 Ver Relatório](./analise-autenticacao-ftp.md) |
| **02. Enumeração SMB** | SMB (Portas 139/445) | Identificação de compartilhamentos, usuários e permissões | [📄 Ver Relatório](./analise-enumeracao-smb.md) |
| **03. Aplicação Web** | HTTP / Web | Análise geral de superfície de ataque e vulnerabilidades web | [📄 Ver Relatório](./analise-vulnerabilidade-web.md) |
| **04. Autenticação Web (DVWA)** | HTTP POST (`login.php`) | Interceptação de tráfego, força bruta e análise de *Content-Length* | [📄 Relatório MD](./analise-autenticacao-web-dvwa.md) • [📑 Evidências PDF](./analise-autenticacao-web-dvwa.pdf) |
| **05. Desafio CTF (vsftpd 2.3.4)** | FTP (`192.168.56.101`) | Validação de *backdoor* com Metasploit, pós-exploração e captura de flag | [📄 Write-up MD](./writeup-ctf-vsftpd.md) • [📑 Evidências PDF](./writeup-ctf-vsftpd.pdf) |
| **06. Resiliência e DoS em RDP (MS12-020)** | RDP (`192.168.56.103:3389`) | Simulação de indisponibilidade crítica (`RDPWD.SYS`) e plano de *Hardening* | [📄 Relatório MD](./analise-resiliencia-dos-rdp.md) • [📑 Evidências PDF](./analise-resiliencia-dos-rdp.pdf) |


---

## 🛠️ Ferramentas e Ambiente Utilizados

* **Sistemas de Laboratório:** Kali Linux (estação de análise) e alvos vulneráveis intencionais (Metasploitable 2 / DVWA) em rede virtual isolada (*Host-Only*).
* **Análise de Rede e Tráfego:** Nmap, Burp Suite Community Edition (Proxy e Intruder).
* **Testes de Autenticação, Enumeração e Exploração:** Metasploit Framework (`msfconsole` / Meterpreter), Medusa, Enum4linux / SMBClient.
* **Documentação:** Markdown e relatórios técnicos estruturados com recomendações de remediação (*Hardening*).

---

## 🎯 Objetivo Profissional

Consolidar conhecimentos práticos na transição entre **Infraestrutura de TI / Redes** e **Segurança da Informação (Blue Team / SOC / Análise de Vulnerabilidades)**, aplicando uma visão analítica voltada à detecção de riscos e proteção de ambientes corporativos.
