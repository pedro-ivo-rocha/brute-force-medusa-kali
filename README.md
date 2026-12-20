# brute-force-medusa-kali
# Brute Force com Medusa e Kali Linux

## Objetivo
Demonstrar, em ambiente de laboratório controlado, como falhas de autenticação e serviços expostos facilitam ataques de força bruta.
## Ambiente de laboratório
- Kali Linux no VirtualBox
- Metasploitable 2 em rede host-only
- ![Kali com rede host-only ativa](ambiente-kali.png)
## Enumeração
A varredura com nmap -sV 192.168.56.102 identificou a porta 21 aberta rodando vsftpd 2.3.4.
- ![Enumeração com Nmap](enumeracao-nmap.jpg)
## Ataque de força bruta (FTP)
O teste automatizado foi executado com medusa -h 192.168.56.102 -u msfadmin -P wordlist.txt -M ftp -f, utilizando a wordlist wordlist.txt, com senhas fracas comuns de laboratório.
## Resultados
O ataque localizou a credencial msfadmin:msfadmin e confirmou o acesso FTP autenticado no alvo, com a resposta 230 Login successful.
- ![Resultado do Medusa e acesso FTP](resultado-medusa.jpg)
## Medidas de mitigação
Adotar senhas fortes, trocar credenciais padrão, aplicar bloqueio ou limite de tentativas, exigir MFA e substituir o FTP por SFTP.
## Conclusão
Aprendi na prática a conectar reconhecimento de superfície à exploração controlada e a priorizar controles defensivos na camada de acesso.
