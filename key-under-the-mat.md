# Key Under the Mat — Advent of Cyber 2026 (Day 2)

**Data:** 18/12/2026
**Trilha:** Advent of Cyber 2026
**Dificuldade:** Easy
**Status:** ✅ 100% Concluído (1/24 rooms)

## O que aprendi
Senhas fracas continuam sendo uma das principais portas de entrada para ataques.
Os pontos-chave da sala:

- **Senha única por site:** nunca reutilizar senhas. Se uma vaza, as outras ficam expostas (credential stuffing).
- **Gerenciador de senhas:** ferramenta essencial para guardar senhas fortes e únicas sem precisar memorizar.
- **Segunda tranca (MFA/2FA):** camada extra que protege contas críticas (email, banco). O caso do **CloudDrive** mostrou que, mesmo com a senha roubada, o MFA impediu o acesso.

## Ataques a senhas discutidos
- Brute Force (força bruta)
- Dictionary Attack (ataque de dicionário)
- Credential Stuffing (uso de senhas vazadas em outros sites)
- Phishing (engano para entregar a senha)

## Boas práticas (Blue Team)
- Senhas longas (passphrases) com variedade de caracteres
- Gerenciador de senhas (Bitwarden, KeePass)
- MFA ativado em todas as contas importantes
- Monitoramento de tentativas de login suspeitas
- Política de senhas e treinamento dos usuários

## Reflexão
A sala reforçou que a segurança de senhas é uma combinação de três camadas:
senha única + gerenciador + MFA. Como futuro analista de SOC, entender como
os atacantes exploram credenciais fracas é essencial para detectar e mitigar
incidentes reais.
