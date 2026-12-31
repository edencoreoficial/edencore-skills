# Revisão de código

## Passos

1. Escreva em uma frase a **intenção** da mudança. Achado é o que quebra essa intenção ou a
   segurança, os dados e os contratos existentes.
2. Leia o diff inteiro e quem chama o que mudou.
3. Procure nesta ordem: correção, segurança, dados, falhas, testes, simplicidade.
4. **Prove o que for possível.** Escreva um teste ou comando que mostre a falha e rode. Achado
   sem prova vai marcado como "não confirmado", com o que falta para confirmar.
5. Una achados com a mesma causa. Deixe de fora estilo e nome, salvo se pedido.

Revisar não é corrigir: relate e só altere se o usuário pedir.

## Ataques a tentar

- Trocar o id na URL ou no corpo para acessar registro de outro usuário
- Entrada vazia, nula, enorme, negativa, com acento e emoji
- Mesma requisição duas vezes, e duas ao mesmo tempo
- Serviço externo lento, fora do ar ou devolvendo lixo
- Falha no meio de uma escrita com várias etapas
- Migração com dados antigos; versão antiga e nova rodando juntas
- Sessão expirada, papel sem permissão

Em mudança crítica, se houver subagentes, peça a um revisor que receba só a intenção e o diff,
sem o seu raciocínio. Rode de novo as provas dele antes de aceitar.

## Saída

| Gravidade | Critério |
|---|---|
| Crítico | perda de dados, falha de segurança, quebra em produção |
| Alto | bug provável ou contrato quebrado |
| Médio | caso de borda, teste ausente, risco de manutenção |
| Baixo | preferência (agrupe ou omita) |

Para cada achado: `arquivo:linha`, cenário que falha, prova (comando e saída) e correção
sugerida. Se não houver problema relevante, diga isso. Não invente achados.
