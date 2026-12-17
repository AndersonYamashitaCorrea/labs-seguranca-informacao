# Laboratório 02: Enumeração e Validação de Credenciais SMB (Red & Blue Team)

Este relatório documenta a enumeração de serviços SMB/NetBIOS em ambiente controlado utilizando **Enum4linux**, **Medusa** e **SMBClient**. O objetivo é demonstrar como falhas de configuração (como *Null Sessions* e políticas de senha fracas) expõem usuários, compartilhamentos e permitem acesso administrativo remoto.

---

## 1. Objetivos do Laboratório
* Realizar enumeração de usuários, grupos, políticas de senha e compartilhamentos via SMB sem autenticação (*Null Session*).
* Executar teste controlado de *Password Spraying* utilizando o Medusa.
* Validar o acesso aos diretórios compartilhados e identificar riscos de exposição de dados.
* Propor controles defensivos e regras de *Hardening* para o protocolo SMB.

---

## 2. Arquitetura do Ambiente
* **Estação de Análise (Atacante):** Kali Linux (`192.168.56.102`)
* **Alvo de Validação:** Metasploitable 2 — Samba 3.0.20-Debian (`192.168.56.101`)
* **Grupo de Trabalho:** `WORKGROUP`

---

## 3. Passo a Passo da Execução (Red Team)

### 3.1. Enumeração de Informações via Null Session
Utilizando o `enum4linux`, foi possível consultar o servidor sem fornecer usuário ou senha (`username "", password ""`), extraindo a lista de contas locais, políticas de senha e compartilhamentos disponíveis:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

**Principais Achados:**
* **Sessão Nula Ativa:** O servidor aceitou conexões anônimas e permitiu a enumeração de contas via *RID Cycling* (faixas `500-550` e `1000-1050`), revelando usuários como `root`, `msfadmin`, `user`, `service` e `postgres`.
* **Política de Senha Fragilizada:** Complexidade de senha desabilitada (`Password Complexity: Disabled`), tamanho mínimo igual a zero (`Minimum Password Length: 0`) e ausência de bloqueio por tentativas inválidas (`Account Lockout Threshold: None`).
* **Compartilhamentos Expostos:** Identificados os volumes `print$`, `tmp` (com permissão de leitura e escrita anônima), `opt`, `IPC$` e `ADMIN$`.

### 3.2. Teste de Credenciais (Password Spraying)
Com base nas contas identificadas, foram criadas listas enxutas de usuários (`smb_users.txt`) e senhas comuns (`senhas_spray.txt`) para testar a resiliência da autenticação SMB sem gerar travamento de contas:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

* **Resultado:** Credencial válida identificada com sucesso — **Usuário:** `msfadmin` | **Senha:** `msfadmin` (`SUCCESS [ADMIN$ - Access Allowed]`).

### 3.3. Validação de Acesso aos Compartilhamentos
Com a credencial validada, o `smbclient` foi utilizado para listar os diretórios acessíveis ao usuário `msfadmin`, confirmando acesso ao diretório pessoal (`msfadmin - Home Directories`) e aos recursos administrativos:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

---

## 4. Análise de Detecção (Visão Blue Team / SOC)
* **Múltiplas Falhas de Logon SMB:** Tentativas sequenciais de autenticação vindas de um mesmo IP origem em curto intervalo geram eventos de falha de logon (Event ID `4625` no Windows ou logs `smbd` no Linux/Samba).
* **Enumeração RPC/IPC:** Consultas anônimas em `IPC$` e varreduras rápidas de RIDs caracterizam atividade automatizada de reconhecimento interno.

---

## 5. Medidas de Mitigação e Hardening
* **Desativar Null Sessions e SMBv1:** Restringir o acesso anônimo às interfaces IPC/RPC e desabilitar o protocolo legado SMBv1, exigindo SMBv2/SMBv3 com assinatura de pacotes (*SMB Signing*).
* **Política de Senhas e Bloqueio de Conta:** Exigir complexidade mínima de senha e configurar bloqueio temporário após tentativas falhas consecutivas para mitigar ataques de força bruta e *password spraying*.
* **Princípio do Menor Privilégio nos Compartilhamentos:** Remover permissões de escrita pública (como no compartilhamento `/tmp`) e restringir o acesso ao `ADMIN$` apenas a contas administrativas dedicadas.

---

## ⚠️ Disclaimer
*Este laboratório foi realizado exclusivamente para fins educacionais em ambiente virtualizado isolado e controlado.*
