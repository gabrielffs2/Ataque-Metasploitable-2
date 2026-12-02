# 5. Recomendações de Mitigação e Prevenção

A partir das vulnerabilidades exploradas nos três cenários, recomendam-se as seguintes medidas defensivas:

## Medidas Gerais
- **Política de Senhas Fortes:** Exigir senhas longas, complexas e únicas, evitando combinações triviais (`123456`, `password`, `qwerty`) ou iguais ao nome de usuário (`msfadmin`/`msfadmin`).
- **Remoção de Credenciais Padrão:** Alterar ou desativar contas padrão de sistema e aplicações antes de colocá-las em rede.
- **Autenticação Multifator (MFA):** Exigir segundo fator de autenticação sempre que possível.
- **Monitoramento e Logs:** Centralizar logs de autenticação (SIEM) e configurar alertas para múltiplas falhas de login.

## Mitigação para FTP (`21/tcp`)
- **Substituir FTP por SFTP ou FTPS:** O protocolo FTP trafega credenciais e dados em texto claro.
- **Prevenção contra Força Bruta:** Utilizar ferramentas como **Fail2Ban** para bloquear IPs após poucas tentativas inválidas consecutivas.
- **Desabilitar Acesso Anônimo:** Garantir que apenas usuários autorizados e estritamente necessários tenham acesso.

## Mitigação para Aplicações Web (`80/tcp` - DVWA)
- **Rate Limiting e Throttling:** Limitar a quantidade de requisições ao endpoint de login por IP/usuário.
- **Bloqueio Progressivo e CAPTCHA:** Exigir CAPTCHA ou aplicar atrasos exponenciais após falhas repetidas.
- **Proteção Anti-CSRF:** Implementar tokens únicos por requisição (`user_token`) no formulário de login para dificultar automação simples.
- **HTTPS e WAF:** Criptografar o tráfego com TLS e utilizar Web Application Firewall para detectar padrões de ataque automatizado.

## Mitigação para SMB (`139/445`)
- **Desabilitar Null Sessions e Enumeração Anônima:** Restringir acesso anônimo no Samba (`restrict anonymous = 2`) e em ambientes Windows via GPO.
- **Desativar SMBv1:** Utilizar apenas versões seguras (SMBv2/SMBv3 com assinatura habilitada).
- **Política de Account Lockout:** Configurar bloqueio temporário de conta após determinado número de tentativas falhas.
- **Segmentação e Firewall:** Bloquear as portas `139` e `445` para redes externas e restringi-las apenas a hosts autorizados.
