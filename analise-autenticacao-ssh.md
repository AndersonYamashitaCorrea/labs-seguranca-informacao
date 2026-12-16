# 🛡️ Auditoria de Autenticação SSH e Hardening de Acesso Remoto

> ⚠️ **Aviso de Escopo e Ética:** Este laboratório técnico foi conduzido exclusivamente em ambiente virtual isolado (*Host-Only*) para demonstrar o risco operacional de credenciais fracas e autenticação por senha exposta no serviço SSH, bem como apresentar os controles defensivos (*Hardening*) necessários para mitigar esse vetor em ambientes corporativos.

---

## 1. Resumo Executivo

* **Protocolo / Serviço:** Secure Shell — SSH (Porta `22/tcp`)
* **Mapeamento MITRE ATT&CK:** `T1021.004` (*Remote Services: SSH*) / `T1110` (*Brute Force*)
* **Referência de Vulnerabilidade:** `CVE-1999-0502` (Credenciais padrão ou fracas expostas)
* **Impacto Validado:** Acesso remoto não autorizado ao shell do sistema operacional com privilégios de usuário comum (`user`) e administrativo (`msfadmin` — membro do grupo `admin`/`sudo`).
* **Ambiente de Laboratório:**
  * **Estação de Análise:** Kali Linux (`192.168.56.102`) — `msfconsole`
  * **Host Alvo:** Metasploitable 2 (`192.168.56.101`) em rede isolada *Host-Only*.

---

## 2. Metodologia e Execução (Como o Ataque Ocorre)

O protocolo SSH é o padrão para administração remota de servidores Linux. Quando configurado para aceitar autenticação baseada apenas em usuário e senha sem bloqueio de tentativas ou restrição de origem, torna-se vulnerável a ataques automatizados de dicionário e força bruta.

### Etapas Executadas no Laboratório:

1. **Preparação e Seleção do Módulo (`msfconsole`):**
   * Criação das listas de teste (`user.txt` e `password.txt`) e carregamento do scanner auxiliar `auxiliary/scanner/ssh/ssh_login` (com `CreateSession` habilitado por padrão para abertura automática de shell).
   ```bash
   msf > use auxiliary/scanner/ssh/ssh_login
   msf auxiliary(scanner/ssh/ssh_login) > set RHOSTS 192.168.56.101
   msf auxiliary(scanner/ssh/ssh_login) > set USER_FILE /home/anderson/user.txt
   msf auxiliary(scanner/ssh/ssh_login) > set PASS_FILE /home/anderson/password.txt
   msf auxiliary(scanner/ssh/ssh_login) > exploit
   ```
2. **Resultados da Validação de Credenciais:**
   * O módulo identificou duas contas válidas com senhas fracas/padrão:
     * **`user:user`** (`uid=1001`) — Abriu a **SSH session 1** (`192.168.56.102:34037 -> 192.168.56.101:22`).
     * **`msfadmin:msfadmin`** (`uid=1000`, grupos `adm`, `admin`, `sudo`) — Abriu a **SSH session 2** (`192.168.56.102:46313 -> 192.168.56.101:22`).
3. **Verificação Pós-Autenticação:**
   * Listagem das sessões ativas (`sessions`) e interação direta com o shell remoto (`sessions 1`), validando a interface de rede do alvo (`ip addr` -> `192.168.56.101/24`) e o acesso ao diretório pessoal e arquivos de configuração (`ls -la`, diretório `.ssh`).

> 📑 **Evidências Visuais:** As capturas de tela da configuração do módulo no Metasploit, das credenciais descobertas e da interação com a sessão SSH remota estão organizadas no relatório complementar [analise-autenticacao-ssh.pdf](./analise-autenticacao-ssh.pdf).

---

## 3. O Que Fazer Para Não Ocorrer (Remediação e Hardening)

Para proteger servidores Linux contra compromissos via SSH, recomendam-se cinco controles fundamentais no arquivo `/etc/ssh/sshd_config` e na arquitetura de rede:

1. **Desativar Autenticação por Senha (`PasswordAuthentication no`):**
   * Configurar o daemon OpenSSH para aceitar **exclusivamente chaves criptográficas** (preferencialmente **Ed25519** ou **RSA 4096 bits**), eliminando completamente o risco de ataques de dicionário ou força bruta de senhas.
2. **Bloquear Login Direto como Root (`PermitRootLogin no`):**
   * Impedir o acesso remoto direto da conta administrativa `root`. Os administradores devem autenticar-se com contas nominais individuais e elevar privilégios via `sudo` (garantindo rastreabilidade em logs).
3. **Proteção Ativa Contra Força Bruta (`Fail2Ban` / `SSHGuard`):**
   * Implementar ferramentas de monitoramento de logs (`/var/log/auth.log`) integradas ao firewall (`iptables`/`nftables`) para bloquear automaticamente endereços IP após um limite rígido de falhas (ex: `maxretry = 3`).
4. **Segmentação de Rede e Bastion Host / VPN:**
   * Nunca expor a porta `22/tcp` diretamente para a internet. Restringir o tráfego SSH via firewall/Security Groups apenas para **VPN corporativa** ou **Jump Hosts (Bastion)** autorizados.
5. **Autenticação Multifator (MFA) e Políticas de Senha:**
   * Quando o uso de senhas ou chaves em ambientes críticos exigir camada extra, integrar módulos **PAM com MFA** (ex: Google Authenticator / Duo) e aplicar políticas rígidas de complexidade.
