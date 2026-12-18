# Auditoria de Segurança em SMB com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO**, simulando enumeração de usuários e ataque de força bruta / *password spraying* contra o serviço **SMB (Samba)** em ambiente controlado, com validação de acesso e recomendações de mitigação.

> ⚠️ **Aviso Ético:** Todos os testes foram executados exclusivamente em laboratório virtual isolado (*Host-Only*), com fins estritamente educacionais e defensivos.

---

## 1. Ambiente do Laboratório

- **Virtualizador:** Oracle VirtualBox (rede *Host-Only*)
- **Atacante:** Kali Linux (`192.168.56.101`)
- **Alvo:** Metasploitable 2 (`192.168.56.102`)
- **Ferramentas utilizadas:** `nmap`, `enum4linux`, `medusa` e `smbclient`

---

## 2. Etapas Executadas

### 2.1 Reconhecimento e Enumeração de Usuários
Primeiro, foi realizada a varredura das portas SMB (`139` e `445`) com o Nmap, confirmando o serviço `Samba smbd 3.X - 4.X` no workgroup `WORKGROUP`. Em seguida, o `enum4linux` foi utilizado para enumerar os usuários do sistema:

```bash
nmap -p 139,445 -sV 192.168.56.102
enum4linux -U 192.168.56.102
```

Os **35 usuários** identificados foram salvos em `wordlists/smb_users.txt`.

![Reconhecimento com Nmap e enumeração com enum4linux](images/Nmap%20+%20enum4linux.png)

---

### 2.2 Ataque de Força Bruta / Password Spraying com Medusa
Para manter o teste controlado e simular uma abordagem próxima ao *password spraying* (poucas senhas comuns testadas contra a lista de usuários enumerados, reduzindo ruído e risco de bloqueio de contas), foi criada uma wordlist enxuta em `wordlists/passwords.txt` com 5 senhas (`123456`, `password`, `admin`, `user`, `msfadmin`).

```bash
medusa -h 192.168.56.102 -U wordlists/smb_users.txt -P wordlists/passwords.txt -M smbnt -t 4
```

**Resultado obtido:**
```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

![Execução do Medusa no módulo smbnt encontrando msfadmin](images/medusa%20success.png)

---

### 2.3 Validação de Acesso
Para confirmar que a credencial encontrada concedia acesso real ao serviço, foi feita a listagem de compartilhamentos via `smbclient`:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A autenticação foi aceita, exibindo compartilhamentos como `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`, além da identificação do servidor (`METASPLOITABLE`, `Samba 3.0.20-Debian`) com fallback para `SMB1`.

![Validação de acesso e listagem de compartilhamentos com smbclient](images/smbclient.png)

---

## 3. Vulnerabilidades Observadas e Mitigações

| Risco Observado | Impacto | Recomendação de Mitigação |
| :--- | :--- | :--- |
| **Enumeração anônima de usuários** | Permite mapear contas válidas sem autenticação (`enum4linux`) | Desabilitar sessões nulas/anônimas no Samba (`restrict anonymous = 2`) |
| **Credenciais fracas / padrão** | Comprometimento imediato de acesso administrativo (`ADMIN$`) | Aplicar política de senhas fortes e remover/alterar contas padrão |
| **Ausência de bloqueio de tentativas** | Permite automação de login sem interrupção | Configurar política de *account lockout*, *rate limiting* e monitoramento de logs (ex.: Fail2ban / SIEM) |
| **Uso de SMBv1 e exposição na rede** | Protocolo legado com histórico crítico de vulnerabilidades | Desabilitar **SMBv1**, exigir *SMB Signing* e restringir as portas `139`/`445` via firewall |

---

## 4. Estrutura do Repositório

```text
.
├── README.md
├── wordlists/
│   ├── smb_users.txt
│   └── passwords.txt
└── images/
    ├── Nmap + enum4linux.png
    ├── medusa success.png
    └── smbclient.png
```

---

## 5. Aprendizados

- A enumeração prévia reduz drasticamente o espaço de busca antes de qualquer tentativa de autenticação.
- Testar poucas senhas comuns contra múltiplos usuários (*password spraying*) é mais eficiente e discreto do que listas extensas contra um único usuário.
- A validação pós-exploração (`smbclient`) é essencial para comprovar o impacto real da falha antes de propor correções.

---

## Autor

Desenvolvido por [@Cruz021](https://github.com/Cruz021)
