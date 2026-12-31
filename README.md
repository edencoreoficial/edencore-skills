# EdenCore Skills

Skills da EdenCore para agentes de código. Uma skill é uma pasta com um `SKILL.md`: instruções
que o agente carrega quando a tarefa pede.

> Este README foi escrito com auxílio de inteligência artificial.

## Catálogo

| Skill | O que faz | Feita para |
|---|---|---|
| [agent-software-engineer](plugins/edencore-dev/skills/agent-software-engineer/SKILL.md) | Engenheiro de software full-stack: entrevista sobre o plano, implementa com testes, depura, revisa e entrega com prova | Claude Code |

As instruções das skills estão em português. O agente responde no idioma de quem pede.

## Onde funciona

| Ambiente | Situação | Como instalar |
|---|---|---|
| Claude Code no seu computador | Uso principal | [Plugin](#instalar-no-claude-code) ou [cópia manual](#cópia-manual) |
| Claude Code na nuvem (claude.ai/code e threads de Projetos) | Não testado | [Nuvem e claude.ai](#nuvem-e-claudeai) |
| Chat do claude.ai | Não testado | [Nuvem e claude.ai](#nuvem-e-claudeai) |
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

## Nuvem e claude.ai

Sessões na nuvem não carregam plugins nem skills instalados no seu computador. Os caminhos
abaixo seguem a documentação e ainda não foram testados com este repositório.

### Pela sua conta

1. Abra [claude.ai/customize/plugins](https://claude.ai/customize/plugins).
2. Clique em **Add** > **Add marketplace** > **Add from a repository**.
3. Informe `edencoreoficial/edencore-skills`.
4. Instale o plugin **edencore-dev**.
5. Abra uma sessão nova e digite `/edencore-dev:agent-software-engineer`.

O que é adicionado à conta também pode aparecer no Claude Code do seu computador. Se você já
usa a cópia manual, apague uma das duas para não ter a skill em dobro.

Se o plugin não aparecer na nuvem, compacte a pasta `agent-software-engineer` em um ZIP e envie
pela área de skills do claude.ai. Se o envio recusar o campo `argument-hint`, apague essa linha
do `SKILL.md`.

### Por repositório

Copie a pasta da skill para `.claude/skills/` do seu projeto e faça commit.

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
