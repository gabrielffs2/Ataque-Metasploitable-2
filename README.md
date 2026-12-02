# 🔐 Simulação de Ataques de Força Bruta e Password Spraying (Kali Linux + Metasploitable 2)

Projeto prático desenvolvido para simular cenários de ataque de força bruta e *password spraying* em ambiente controlado e isolado, validar os acessos obtidos e documentar medidas de prevenção e mitigação.

---

## 🎯 Objetivos do Desafio
- Configurar um laboratório isolado no **VirtualBox** com duas VMs (**Kali Linux** e **Metasploitable 2**) em rede **Host-Only**.
- Realizar reconhecimento de serviços ativos na máquina alvo com **Nmap**.
- Executar ataques simulados contra:
  1. **FTP** (força bruta com **Medusa**).
  2. **Aplicação Web / DVWA** (automação de formulário `POST` com **Hydra**).
  3. **SMB** (enumeração de usuários com **Enum4linux** + *password spraying* com **Medusa**).
- Validar manualmente cada acesso obtido e propor recomendações de mitigação.

---

## 🖥️ Topologia do Ambiente

| Função | Máquina Virtual | Sistema / Ferramentas | Rede VirtualBox | IP |
| :--- | :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Nmap, Medusa v2.3, Hydra v9.7, Enum4linux v0.9.1, FTP, SMBClient | Host-Only Adapter | Rede `192.168.56.0/24` |
| **Alvo** | Metasploitable 2 | vsFTPd 2.3.4, Apache 2.2.8 (DVWA), Samba 3.0.20 | Host-Only Adapter | `192.168.56.101` |

---

## 📂 Estrutura do Repositório

```text
├── README.md
├── docs/
│   ├── 01-configuracao-ambiente.md
│   ├── 02-ataque-ftp.md
│   ├── 03-ataque-dvwa.md
│   ├── 04-password-spraying-smb.md
│   └── 05-mitigacoes.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── images/
    ├── 01-nmap-scan.jpg
    ├── 02-medusa-ftp.jpg
    ├── 03-hydra-dvwa.jpg
    ├── 04-dvwa-validacao.jpg
    ├── 05-enum4linux-info.jpg
    ├── 06-enum4linux-usuarios.jpg
    └── 07-medusa-smb-validacao.jpg
```

---

## 📚 Documentação Detalhada por Etapa

1. [Configuração do Ambiente e Reconhecimento (Nmap)](docs/01-configuracao-ambiente.md)
2. [Cenário 1: Força Bruta em FTP com Medusa](docs/02-ataque-ftp.md)
3. [Cenário 2: Automação de Tentativas em Formulário Web (DVWA) com Hydra](docs/03-ataque-dvwa.md)
4. [Cenário 3: Enumeração e Password Spraying em SMB com Enum4linux e Medusa](docs/04-password-spraying-smb.md)
5. [Recomendações de Mitigação e Prevenção](docs/05-mitigacoes.md)

---

## 📊 Resumo dos Resultados Obtidos

| Serviço / Alvo | Porta | Ferramenta Utilizada | Credencial Descoberta | Validação |
| :--- | :--- | :--- | :--- | :--- |
| **FTP (`vsftpd 2.3.4`)** | `21/tcp` | Medusa (`-M ftp`) | `msfadmin` : `msfadmin` | Login via `ftp 192.168.56.101` (`230 Login successful`) |
| **Web (`DVWA`)** | `80/tcp` | Hydra (`http-post-form`) | `admin` : `password` | Sessão autenticada via navegador em `/dvwa/index.php` |
| **SMB (`Samba 3.0.20`)** | `139/445` | Enum4linux + Medusa (`-M smbnt`) | `msfadmin` : `msfadmin` | Listagem de compartilhamentos via `smbclient -L` |

---

## ⚠️ Aviso Legal
Este projeto foi desenvolvido exclusivamente em ambiente de laboratório local e isolado, com fins educacionais.
