# 1. Configuração do Ambiente e Reconhecimento

## Rede Isolada (Host-Only)
As duas máquinas virtuais (**Kali Linux** e **Metasploitable 2**) foram configuradas no VirtualBox utilizando adaptador de rede **Host-Only**, garantindo comunicação direta entre atacante e alvo na faixa `192.168.56.0/24` sem exposição à rede externa.

## Varredura de Portas e Serviços com Nmap
Para identificar os serviços ativos e suas respectivas versões no alvo (`192.168.56.101`), foi executado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

### Serviços Identificados
- **21/tcp (`ftp`):** `vsftpd 2.3.4`
- **22/tcp (`ssh`):** `OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)`
- **80/tcp (`http`):** `Apache httpd 2.2.8 ((Ubuntu) DAV/2)`
- **139/tcp (`netbios-ssn`):** `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`
- **445/tcp (`netbios-ssn`):** `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`

![Reconhecimento com Nmap](../images/01-nmap-scan.jpg)
