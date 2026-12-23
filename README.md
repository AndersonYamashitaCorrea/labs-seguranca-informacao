# 🛡️ Laboratórios Práticos — Segurança da Informação

Bem-vindo ao meu repositório de estudos práticos e documentação técnica em **Segurança da Informação**, **Análise de Vulnerabilidades** e **Hardening**.

Este espaço reúne relatórios estruturados desenvolvidos em ambientes controlados de laboratório (máquinas virtuais isoladas), demonstrando tanto a mecânica das falhas quanto os controles defensivos necessários para mitigá-las em ambientes corporativos.

> ⚠️ **Aviso Legal e Ético:** Todos os testes, enumerações e simulações documentados neste repositório foram executados exclusivamente em ambientes próprios e isolados de laboratório local (*Host-Only*) para fins estritamente educacionais e de aprendizado defensivo.

---

## 📁 Índice de Relatórios e Laboratórios

| Laboratório | Protocolo / Alvo | Foco de Análise | Documentação |
| :--- | :--- | :--- | :--- |
| **01. Autenticação FTP** | FTP (Porta 21) | Teste de resiliência de credenciais e controle de acesso | [📄 Ver Relatório](./analise-autenticacao-ftp.md) |
| **02. Enumeração SMB** | SMB (Portas 139/445) | Identificação de compartilhamentos, usuários e permissões | [📄 Ver Relatório](./analise-enumeracao-smb.md) |
| **03. Aplicação Web** | HTTP / Web | Análise geral de superfície de ataque e vulnerabilidades web | [📄 Ver Relatório](./analise-vulnerabilidade-web.md) |
| **04. Autenticação Web (DVWA)** | HTTP POST (`login.php`) | Interceptação de tráfego, força bruta e análise de *Content-Length* | [📄 Relatório MD](./analise-autenticacao-web-dvwa.md) • [📑 Evidências PDF](./analise-autenticacao-web-dvwa.pdf) |
| **05. Desafio CTF (vsftpd 2.3.4)** | FTP (`192.168.56.101`) | Validação de *backdoor* com Metasploit, pós-exploração e captura de flag | [📄 Write-up MD](./writeup-ctf-vsftpd.md) • [📑 Evidências PDF](./writeup-ctf-vsftpd.pdf) |
| **06. Resiliência e DoS em RDP** | RDP (`192.168.56.103:3389`) | Simulação controlada de falha MS12-020 (`RDPWD.SYS`) e plano de *Hardening* | [📄 Relatório MD](./analise-resiliencia-dos-rdp.md) • [📑 Evidências PDF](./analise-resiliencia-dos-rdp.pdf) |
| **07. Auditoria de Autenticação SSH** | SSH (`192.168.56.101:22`) | Validação de credenciais (`T1110.004`), sessões remotas e *Hardening* OpenSSH | [📄 Relatório MD](./analise-autenticacao-ssh.md) • [📑 Evidências PDF](./analise-autenticacao-ssh.pdf) |
| **08. Segurança de Endpoint e Conexão Reversa** | HTTP / TCP (`192.168.56.104:4444`) | Entrega de executável, análise de UAC (*MOTW*) e controles *AppLocker / EDR* | [📄 Relatório MD](./analise-conexao-reversa-endpoint.md) • [📑 Evidências PDF](./analise-conexao-reversa-endpoint.pdf) |
| **09. Pós-Exploração e Bypass UAC** | Windows / TCP (`192.168.56.104:2822`) | Migração de processos (`explorer.exe`), contorno de UAC (`bypassuac`) e escalonamento `SYSTEM` | [📄 Relatório MD](./pos-exploracao-bypass-uac.md) • [📑 Evidências PDF](./pos-exploracao-bypass-uac.pdf) |
| **10. Pós-Exploração, VNC e Exfiltração** | Windows / TCP (`192.168.56.104:4545`) | Controle visual remoto (TightVNC / `screenshare`), *keylogger*, transferência de arquivos e limpeza de logs (`clearev`) | [📄 Relatório MD](./pos-exploracao-vnc-exfiltracao.md) • [📑 Evidências PDF](./pos-exploracao-vnc-exfiltracao.pdf) |
| **11. Automação Pós-Exploração e Auditoria Local** | Windows / TCP (`192.168.56.104:4444`) | Automação via *Resource Script* (`meterpreter.rc`), enumeração (`arp_scanner`, `dumplinks`), análise `x86`/`x64` e `local_exploit_suggester` | [📄 Relatório MD](./automacao-pos-exploracao-reconhecimento-local.md) • [📑 Evidências PDF](./automacao-pos-exploracao-reconhecimento-local.pdf) |
| **12. Simulação de Ransomware (Fernet)** | Python / Windows (`test_files`) | Criptografia simétrica (`cryptography.fernet`), nota de resgate, recuperação de dados e contramedidas | [📄 Relatório MD](./simulacao-ransomware-fernet-python.md) • [📑 Evidências PDF](./simulacao-ransomware-fernet-python.pdf) |
| **13. Keylogger Furtivo Local** | Python / Windows (`.pyw`) | Captura de teclas (`pynput`), filtragem de modificadores e gravação silenciosa em `log.txt` | [📄 Relatório MD](./simulacao-keylogger-local-pyw.md) • [📑 Evidências PDF](./simulacao-keylogger-local-pyw.pdf) |
| **14. Keylogger com Exfiltração SMTP** | Python / SMTP (`smtplib`) | Captura periódica de teclas em segundo plano e envio automatizado via e-mail | [📄 Relatório MD](./simulacao-keylogger-email-python.md) • [📑 Evidências PDF](./simulacao-keylogger-email-python.pdf) |



---

## 🛠 Ferramentas e Ambiente Utilizados

* **Sistemas de Laboratório (VirtualBox — Rede Host-Only):**
  * **Estação de Análise:** Kali Linux (`192.168.56.102`)
  * **Alvos de Validação:** Metasploitable 2 (`192.168.56.101`), DVWA (*Damn Vulnerable Web App*), Windows XP Professional (`192.168.56.103`) e Windows 7 Professional (`192.168.56.104`)
* **Análise de Rede e Tráfego Web:** Nmap, Burp Suite Community Edition (*Proxy* e *Intruder*), Apache2 HTTP Server
* **Validação de Vulnerabilidades e Resiliência:** Metasploit Framework (`msfconsole`, `msfvenom`, *Meterpreter*, scanners auxiliares `ssh_login`, módulos DoS `ms12_020_maxchannelids`, auditoria local `local_exploit_suggester` e escalonamento `bypassuac` / `bypassuac_comhijack`), Medusa, Enum4linux / SMBClient
* **Pós-Exploração, Automação e Controle Remoto:** *Resource Scripts* (`.rc`), módulos `post/windows/gather` (`checkvm`, `enum_applications`, `dumplinks`, `arp_scanner`, `credential_collector`), TightVNC Viewer (sessão VNC via `screenshare` / injeção de payload), comandos nativos *Meterpreter* (`migrate`, `keyscan_start`, `download`, `upload`, `clearev`)
* **Documentação Técnica:** Markdown e relatórios estruturados em PDF com evidências visuais, mapeamento MITRE ATT&CK e planos de remediação (*Hardening*)
* **Desenvolvimento e Simulação de Malware (Ambiente Isolado):** Windows (PowerShell), Visual Studio Code (VS Code), Python 3 (`cryptography.fernet`, `pynput`, `smtplib`)

---

## 🎯 Objetivo Profissional

Consolidar conhecimentos práticos na integração entre **Infraestrutura de TI / Redes** e **Segurança da Informação (Blue Team / Purple Team / SOC)**, aplicando uma visão analítica voltada à detecção de riscos, proteção de serviços críticos e fortalecimento de ambientes corporativos.
