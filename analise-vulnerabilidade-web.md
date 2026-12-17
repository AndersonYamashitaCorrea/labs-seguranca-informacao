# 🌐 Análise de Autenticação Web (DVWA)

**Ambiente:** Laboratório Controlado (VirtualBox / Host-Only)  
**Alvo:** `192.168.56.101` | **Aplicação:** DVWA (`/dvwa/login.php`)  
**Objetivo:** Testar a resistência do formulário de login web contra ataques automatizados de força bruta e analisar o comportamento da ferramenta frente aos mecanismos de resposta da aplicação.

---

## 📋 Resumo Executivo

| Parâmetro | Detalhe |
| :--- | :--- |
| **Status do Teste** | Concluído (com detecção de Falsos Positivos) |
| **Comportamento Observado** | Redirecionamento HTTP / Validação de método incorreta gerando falsos positivos |
| **Mecanismo de Defesa** | Uso de `user_token` (Anti-CSRF) e redirecionamento de sessão no DVWA |
| **Severidade** | 🟡 Média (requer ajuste de parâmetros ou bypass de token para exploração real) |

---

## 🔍 Passo a Passo Técnico

### 1. Execução do Teste Automatizado (Medusa)
Tentativa de autenticação automatizada utilizando o módulo `http` apontando para a página de login do DVWA, definindo a string de falha (`Login failed`).

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=login' \
-m 'FAIL=Login failed' -t 6
```

---

### 2. Análise da Saída e Identificação de Falsos Positivos

Durante a execução, a ferramenta apresentou alertas de sintaxe de método e retornou `[SUCCESS]` para todas as combinações testadas:

```text
WARNING: Invalid method: PAGE. WARNING: Invalid method: FORM. WARNING: Invalid method: FAIL=Login failed.
ACCOUNT FOUND: [http] Host: 192.168.56.101 User: user Password: password [SUCCESS]
ACCOUNT FOUND: [http] Host: 192.168.56.101 User: msfadmin Password: 123456 [SUCCESS]
```

> **🔎 Análise Técnica (Por que isso ocorreu?):**  
> 1. **Sintaxe do Módulo:** O módulo `http` do Medusa exige a definição explícita do método de envio (`-m METHOD:POST`). Sem isso, a requisição não processa o formulário como esperado.  
> 2. **Proteção Anti-CSRF (`user_token`):** O formulário de login do DVWA possui um campo oculto de token dinâmico por sessão. Como a requisição automatizada não captura e reenvia esse token válido, a aplicação recusa a sessão e realiza um redirecionamento HTTP (`302`), fazendo o Medusa interpretar a ausência da mensagem padrão de erro como um login bem-sucedido (**Falso Positivo**).

---

## 🛠️ Recomendações de Mitigação

* **Tokens Anti-CSRF:** Manter a geração de tokens únicos e imprevisíveis por requisição em formulários de autenticação (impede automação simples).
* **Rate Limiting / WAF:** Limitar a quantidade de requisições `POST` por minuto vindas de um mesmo endereço IP na rota `/login.php`.
* **CAPTCHA e Bloqueio Temporário:** Implementar desafios visuais ou bloqueio progressivo após 3 a 5 tentativas falhas consecutivas.        
