# 🛡️ Análise de Resiliência e Mitigação — Negação de Serviço (DoS) em RDP (MS12-020)

> ⚠️ **Aviso de Escopo e Ética:** Este laboratório técnico foi desenvolvido exclusivamente em ambiente virtual isolado (*Host-Only*) para demonstrar, de forma controlada, como falhas críticas em serviços de acesso remoto expostos podem ser exploradas e quais controles defensivos (*Hardening*) devem ser aplicados para evitar indisponibilidade em ambientes corporativos.

---

## 1. Resumo Executivo

* **Protocolo / Serviço:** Remote Desktop Protocol — RDP (Porta `3389/tcp`)
* **Vulnerabilidade Analisada:** CVE-2012-0002 / Boletim de Segurança Microsoft **MS12-020**
* **Componente Afetado:** Driver de kernel `RDPWD.SYS` / `termdd.sys`
* **Impacto Validado:** Negação de Serviço (DoS — *Denial of Service*) com interrupção crítica do sistema operacional (*Blue Screen of Death — BSOD*).
* **Ambiente de Laboratório:**
  * **Estação de Análise:** Kali Linux (`msfconsole`)
  * **Host Alvo:** Windows XP Professional (`5.1.2600`) — IP `192.168.56.103` (rede isolada *Host-Only*).

---

## 2. Anatomia da Falha (Como o Ataque Ocorre)

O protocolo RDP utiliza canais virtuais (*Virtual Channels*) para gerenciar sessões remotas entre cliente e servidor. Na vulnerabilidade **MS12-020**, o driver de gerenciamento de terminal do Windows falha ao validar corretamente o número máximo de canais solicitados durante a negociação inicial da conexão (*MaxChannelIDs*).

### Etapas Executadas no Laboratório:

1. **Identificação do Ambiente Alvo:**
   * Validação da configuração de rede no host Windows XP (`192.168.56.103`) com o serviço de Área de Trabalho Remota ativo na porta `3389/tcp`.
2. **Seleção e Configuração do Módulo de Estresse (`msfconsole`):**
   * Utilização do módulo auxiliar do Metasploit Framework para envio de pacotes malformados de inicialização de canal RDP (210 bytes):
   ```bash
   msf > use auxiliary/dos/windows/rdp/ms12_020_maxchannelids
   msf auxiliary(dos/windows/rdp/ms12_020_maxchannelids) > set RHOSTS 192.168.56.103
   msf auxiliary(dos/windows/rdp/ms12_020_maxchannelids) > run
   ```
3. **Comportamento e Falha de Kernel Observada:**
   * Ao processar o pacote anômalo antes mesmo da etapa de autenticação, ocorre uma falha de leitura/escrita em área de memória não paginada no driver **`RDPWD.SYS`** (`PAGE_FAULT_IN_NONPAGED_AREA` / `STOP: 0x00000050`), derrubando imediatamente o serviço (`192.168.56.103:3389 seems down`) e forçando a reinicialização completa do servidor.

> 📑 **Evidências Visuais:** As capturas de tela da validação do IP no Windows XP, da execução no `msfconsole` e da tela azul (`RDPWD.SYS`) em tempo real estão organizadas no relatório complementar [analise-resiliencia-dos-rdp.pdf](./analise-resiliencia-dos-rdp.pdf).

---

## 3. O Que Fazer Para Não Ocorrer (Remediação e Hardening)

Para mitigar esse vetor de ataque e proteger servidores que dependem de administração remota, recomendam-se quatro camadas essenciais de defesa:

1. **Gestão de Patches e Ciclo de Vida (Patch Management):**
   * Aplicar imediatamente as atualizações críticas de segurança da Microsoft (especificamente o boletim **MS12-020 / KB2671387**).
   * Descomissionar ou isolar rigorosamente sistemas operacionais legados sem suporte oficial (*End-of-Life*), como Windows XP e Windows Server 2003/2008.
2. **Proibição de Exposição Direta na Rede:**
   * Nunca expor a porta `3389/tcp` diretamente à internet ou irrestritamente na rede local.
   * Todo acesso administrativo via RDP deve ser encapsulado por **VPN corporativa** ou **Remote Desktop Gateway (RD Gateway)** protegido por **Autenticação Multifator (MFA)**.
3. **Habilitação do NLA (*Network Level Authentication*):**
   * Ativar a *Autenticação no Nível de Rede* nas propriedades de Acesso Remoto do Windows. O NLA exige que o usuário conclua a autenticação antes que uma sessão gráfica ou canais completos sejam alocados pelo servidor, bloqueando falhas pré-autenticação.
4. **Segmentação de Rede e Inspeção de Tráfego (Firewall / IPS):**
   * Aplicar regras de controle de acesso (ACLs) permitindo conexões na porta `3389/tcp` apenas a partir de estações de administração autorizadas (*Jump Hosts*).
   * Habilitar assinaturas de **IPS (Intrusion Prevention System)** no firewall de borda para detectar e bloquear pacotes RDP malformados.
