# Zero Logon (CVE-2020-1472) — TryHackMe

**Data:** 17/12/2026
**Trilha:** Junior Security Analyst
**Dificuldade:** Hard
**Status:** ✅ 100% Concluído

## O que é a vulnerabilidade
Falha no protocolo MS-NRPC (NetLogon Remote Protocol) do Active Directory.
A Microsoft usou AES-CFB8 com IV hardcoded como zeros. Um atacante pode
autenticar sem senha (1 chance em 256 por tentativa, repetindo ~2000 vezes).

## Por que funciona em contas de máquina
Contas de máquina não têm bloqueio por tentativas. A conta de máquina do
Domain Controller tem privilégios de nível de sistema.

## Cadeia de ataque
1. **Zero Logon** → ignora autenticação na conta de máquina do DC
2. **secretsdump.py** → despeja credenciais do domínio
3. **Pass-the-Hash** → obtém hash do Administrator
4. **Evil-WinRM** → shell no DC e leitura da flag

## Execução (evidência)
- Hash NTLM do Administrator obtido via secretsdump
- Conexão via Evil-WinRM com Pass-the-Hash:
- - Shell obtido no Domain Controller (`*Evil-WinRM* PS C:\Users\Administrator\Documents>`)

*<img width="675" height="724" alt="Captura de Tela 2026-12-17 às 16 50 16" src="https://github.com/user-attachments/assets/b4d6fb37-5b7d-491d-8c28-a6243d872a8f" />
*

## Defesa (Blue Team)
- Patch de agosto de 2020
- Monitorar autenticações Netlogon com credenciais zero
- Event ID 4742 (mudança de senha da conta de máquina)
- Segmentação de rede

## Reflexão
O Zero Logon mostra como uma falha de implementação criptográfica pode
comprometer toda a infraestrutura. Entender a cadeia de ataque é essencial
para detectar e mitigar ameaças.
