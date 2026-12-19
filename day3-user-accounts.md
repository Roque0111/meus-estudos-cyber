# Advent of Cyber 2026 — Day 3: User Accounts (Blue Team)

**Data:** 19/12/2026
**Trilha:** Advent of Cyber 2026
**Dificuldade:** Easy
**Status:** ✅ 100% Concluído

## Objetivo da sala
Investigar contas de usuário em uma workstation Windows (ElfOS) para
identificar um impostor que acessou a máquina durante a noite.

## O que aprendi
### Sistema Operacional (OS)
- Software que fica entre o usuário e o hardware.
- Mantém a lista de contas de usuário e controla o que cada uma pode acessar.

### Contas de usuário no Windows
- **Standard Users:** usam apps e gerenciam seus próprios arquivos, mas não alteram o sistema.
- **Administrators:** têm controle total (instalam software, alteram configurações, criam/desabilitam contas).
- **Built-in accounts:** `Administrator` e `Guest` existem em toda máquina; geralmente ficam inativas.
- **Grupos:** `Users` (padrão) e `Administrators` (controle total).

### Ferramentas de investigação
- **Local Users and Groups:** mostra todas as contas e seus grupos (aba *Member Of* revela se é admin).
- **Event Viewer:** o "diário" do Windows. Event IDs importantes:
  - **4720:** uma conta de usuário foi criada
  - **4624:** um login foi bem-sucedido

## Passos da investigação (SOC)
1. Verificar todas as contas em **Local Users and Groups > Users**.
2. Checar **Groups > Administrators** para ver quem tem o "master key".
3. Filtrar **Event Viewer > Security log** por **Event ID 4720** (contas criadas).
4. Filtrar por **Event ID 4624** (logins bem-sucedidos) no período noturno.
5. Cruzar suspeitos com **Notice Board** e **Mail** (álibis).
6. **Desabilitar** a conta suspeita (aba *General* > *Account is disabled*).

## Resultado
- **Employee of the Month:** Vihari
- **New intern:** Buzz
- **Flag:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`

## Reflexão
Essa sala mostrou na prática como um analista de SOC investiga contas
suspeitas usando ferramentas nativas do Windows. A causa raiz do incidente
estava relacionada a **senhas fracas**, reforçando a importância de MFA e
políticas de senha forte.
