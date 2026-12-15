# Relatório Técnico — Análise de Autenticação Web (DVWA)

> **Aviso de Ética e Escopo:** Este relatório documenta testes realizados exclusivamente em ambiente controlado de laboratório local (máquina virtual isolada) para fins de estudo, aprendizado defensivo e composição de portfólio em Segurança da Informação.
>
> 📄 **Evidências Visuais:** Todas as capturas de tela comentadas de cada etapa estão disponíveis no documento completo [analise-autenticacao-web-dvwa.pdf](./analise-autenticacao-web-dvwa.pdf).

---

## 1. Informações Gerais do Laboratório

* **Aplicação Alvo:** Damn Vulnerable Web Application (DVWA)
* **Endpoint Analisado:** `http://192.168.56.101/dvwa/login.php`
* **Método HTTP:** `POST` (`application/x-www-form-urlencoded`)
* **Ferramenta Utilizada:** Burp Suite Community Edition (Proxy e Intruder — modo *Cluster Bomb*)
* **Objetivo:** Avaliar a resiliência do formulário de autenticação web contra tentativas automatizadas de força bruta e enumeração de credenciais.

---

## 2. Metodologia e Execução

### Etapa 1: Interceptação da Requisição HTTP POST
Utilizando o navegador integrado ao **Burp Proxy**, foi realizada uma tentativa inicial de autenticação para inspecionar a estrutura da requisição enviada ao servidor. Observou-se o envio dos parâmetros `username` e `password` em texto claro via HTTP, sem validação de token anti-CSRF na tela inicial.

### Etapa 2: Seleção no Histórico HTTP (HTTP History)
Após liberar o tráfego inicial, o pacote `POST /dvwa/login.php` (registro `#7` no histórico do Proxy) foi localizado e encaminhado para o módulo **Intruder** para automatizar a verificação das listas de credenciais.

### Etapa 3: Carregamento no Módulo Intruder e Configuração (Cluster Bomb)
Com a requisição carregada na aba **Intruder**, foi selecionado o modo de ataque **Cluster Bomb**, permitindo cruzar uma wordlist de usuários (`users.txt`) com uma wordlist de senhas (`pass.txt`) nos parâmetros demarcados (`username=§admin§&password=§teste§&Login=Login`). Também foi habilitado o acompanhamento de redirecionamentos (`Redirections > Always`) para seguir as respostas HTTP `302`.

### Etapa 4: Análise dos Resultados e Identificação de Credencial
Ao executar o teste, todas as requisições retornaram código de status `200 OK` após seguirem o redirecionamento. Contudo, a análise da coluna **Length** (tamanho da resposta em bytes) evidenciou uma discrepância clara na **linha 7**:

* **Tentativas inválidas:** Retornaram consistentemente **1675 bytes** (redirecionamento de volta para a página de login).
* **Credencial válida (`admin` / `password`):** Retornou **4932 bytes**, correspondendo ao carregamento da página interna autenticada (`index.php`).

### Lições Aprendidas (Medusa vs. Burp Suite)
Durante a fase inicial de testes via terminal utilizando o **Medusa** (`-M web-form`), observou-se que a ferramenta não seguia automaticamente os redirecionamentos HTTP `302 Found` retornados pelo formulário de login do DVWA, gerando falsos negativos. A migração para o **Burp Suite Intruder** permitiu acompanhar os redirecionamentos e identificar o sucesso da autenticação através da variação no tamanho do corpo da resposta (*Content-Length*).

---

## 3. Impacto e Riscos Identificados

* **Acesso Não Autorizado:** A ausência de controles contra automação permite que agentes mal-intencionados descubram credenciais fracas ou padrão, comprometendo o acesso administrativo da aplicação.
* **Transmissão em Texto Claro (HTTP):** O tráfego não criptografado expõe credenciais e cookies de sessão (`PHPSESSID`) a ataques de interceptação na rede (*Man-in-the-Middle*).

---

## 4. Recomendações de Mitigação (Hardening)

1. **Bloqueio de Conta (Account Lockout) e Rate Limiting:** Limitar o número de tentativas falhas de login por usuário e por endereço IP dentro de uma janela de tempo, aplicando atrasos progressivos (*throttling*).
2. **Mecanismos Anti-Automação:** Implementar desafios **CAPTCHA** após um número reduzido de falhas consecutivas e validar tokens anti-CSRF únicos por requisição.
3. **Política de Senhas Fortes e MFA:** Exigir complexidade mínima de senhas, proibir credenciais padrão (`admin`/`password`) e habilitar **Autenticação Multifator (MFA)**.
4. **Criptografia em Trânsito (HTTPS):** Forçar o uso de TLS/HTTPS em toda a aplicação e configurar flags de segurança nos cookies de sessão (`HttpOnly`, `Secure` e `SameSite`).
