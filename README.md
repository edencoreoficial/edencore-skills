# EdenCore Skills

Skills da EdenCore para agentes de código. Uma skill é uma pasta com um `SKILL.md`: instruções
que o agente carrega quando a tarefa pede.

> Este README foi escrito com auxílio de inteligência artificial.

## Catálogo

| Skill | O que faz | Feita para |
|---|---|---|
| [agent-software-engineer](plugins/edencore-dev/skills/agent-software-engineer/SKILL.md) | Engenheiro de software full-stack: entrevista sobre o plano, implementa com testes, depura, revisa e entrega com prova | Claude Code e chat do claude.ai |

As instruções das skills estão em português. O agente responde no idioma de quem pede.

## O que a agent-software-engineer faz

É um engenheiro de software sênior para projetos de back-end e front-end. Ela:

- **Entrevista** você sobre o plano antes de construir, quando a ideia é vaga ou o projeto é grande.
- **Planeja e implementa** em fatias pequenas, com testes.
- **Depura** reproduzindo a falha antes de corrigir.
- **Revisa código** procurando falhas de segurança, de dados e casos de borda.
- **Entrega com prova:** roda o que fez e diz o que não verificou.
- **Pergunta antes** de apagar dados, fazer commit ou push, ou publicar.

## Como baixar pelo Claude

Pelo aplicativo ou pelo [claude.ai/customize/plugins](https://claude.ai/customize/plugins):

1. Abra **Plugins**.
2. Clique em **Adicionar** > **Adicionar marketplace**.
3. Informe `edencoreoficial/edencore-skills`.
4. Abra o plugin **Edencore dev** e clique em **Adicionar**.
5. Em uma conversa ou sessão nova, digite `/agent-software-engineer` seguido do seu pedido.

Este é o marketplace da própria EdenCore. O plugin não está no diretório oficial do Claude, por
isso é preciso informar o endereço no passo 3.

## Onde funciona

| Ambiente | Situação | Como instalar |
|---|---|---|
| Chat do claude.ai | Testado com o plugin | [Pelo Claude](#como-baixar-pelo-claude) |
| Claude Code no seu computador | Testado | [Plugin](#instalar-no-claude-code) ou [cópia manual](#cópia-manual) |
| Claude Code na nuvem (claude.ai/code e threads de Projetos) | Não testado | [Nuvem](#nuvem) |
| Outros agentes que leem `SKILL.md` | Não testado | Depende da ferramenta |

## Instalar no Claude Code

Dentro do Claude Code:

```text
/plugin marketplace add edencoreoficial/edencore-skills
```

```text
/plugin install edencore-dev@edencore
```

Abra uma sessão nova e use:

```text
/edencore-dev:agent-software-engineer me interrogue sobre meu plano: um sistema de reservas
```

A skill também é ativada sozinha em pedidos como "arruma esse erro" ou "faz uma tela de login".

Para atualizar:

```text
/plugin marketplace update edencore
```

Para remover:

```text
/plugin uninstall edencore-dev@edencore
```

### Cópia manual

Use se preferir o comando curto `/agent-software-engineer` ou quiser editar a skill.
Não combine com a instalação por plugin, para não ter a skill em dobro.

Windows (PowerShell):

```powershell
git clone https://github.com/edencoreoficial/edencore-skills
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse "edencore-skills\plugins\edencore-dev\skills\agent-software-engineer" "$HOME\.claude\skills\"
```

Linux e macOS:

```bash
git clone https://github.com/edencoreoficial/edencore-skills
mkdir -p ~/.claude/skills
cp -r edencore-skills/plugins/edencore-dev/skills/agent-software-engineer ~/.claude/skills/
```

Para usar em um só projeto, copie a pasta para `.claude/skills/` dentro dele.

## Nuvem

Sessões do Claude Code na nuvem não carregam o que está instalado só no seu computador. Os
caminhos abaixo seguem a documentação e ainda não foram testados com este repositório.

- **Pela sua conta:** siga [Como baixar pelo Claude](#como-baixar-pelo-claude) e abra uma sessão nova.
- **Por repositório:** copie a pasta da skill para `.claude/skills/` do seu projeto e faça commit.

O plugin adicionado à conta também pode aparecer no Claude Code do seu computador. Se você usa
a cópia manual, mantenha só uma das duas.

## Antes de instalar qualquer skill

Uma skill dá instruções a um agente que pode ler arquivos e executar comandos na sua máquina.
Leia o `SKILL.md` e os arquivos em `references/` antes de instalar, aqui ou em qualquer outro
repositório.

## Adicionar uma skill

1. Copie a pasta `modelo/` para `plugins/edencore-dev/skills/nome-da-skill/`.
2. Preencha o `SKILL.md`. O nome da pasta e o campo `name` devem ser iguais, em minúsculas com hífens.
3. Acrescente a skill ao catálogo acima, dizendo para que ambiente foi feita.
4. Aumente o `version` em `plugins/edencore-dev/.claude-plugin/plugin.json`. Sem isso, quem já
   instalou não recebe a mudança.
5. Rode `claude plugin validate .` na raiz.

Não inclua segredos, endereços internos, dados de clientes ou material de terceiros sem licença.

## Créditos

A skill `agent-software-engineer` foi escrita pela EdenCore. Ela se inspira em ideias de:

- [mattpocock/skills](https://github.com/mattpocock/skills) (MIT): entrevista em rodadas, depuração e TDD
- [cursor/plugins, pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT) e o espelho
  [backnotprop/pstack](https://github.com/backnotprop/pstack): prova, revisão adversarial e princípios
- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT): pensar antes,
  simplicidade, mudança cirúrgica e meta verificável

## Licença

[MIT](LICENSE).
