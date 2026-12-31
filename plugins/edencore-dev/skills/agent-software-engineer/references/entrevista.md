# Entrevista: esclarecer antes de construir

Use quando o usuário pedir para ser interrogado sobre um plano, quando a ideia for vaga ou
em projeto e mudança grandes. Em tarefa pequena e clara, não use.

## Como conduzir

1. **Explore antes.** Leia o que já existe (código, glossário, ADRs). Não pergunte o que você
   pode descobrir.
2. **Monte a árvore de decisões.** Algumas dependem de outras: não adianta discutir a tela de
   cancelamento antes de saber se existe cancelamento.
3. **Pergunte por rodadas.** Cada rodada traz, numeradas, todas as decisões que já podem ser
   tomadas, ou seja, cujas anteriores estão resolvidas. O que depende de resposta pendente fica
   para a próxima.
4. **Cada pergunta leva a sua recomendação** e o motivo, redigida de modo que "sim" a aceite:

```markdown
**P1. Cancelamento**
O cliente pode cancelar a própria reserva até quando?
Recomendo: até 2 horas antes, porque ainda dá tempo de revender o horário.
```

5. **Espere as respostas**, recalcule o que ficou liberado e siga.
6. **Teste com cenários concretos.** "Dois clientes reservam o mesmo horário ao mesmo tempo:
   quem fica com ele?"
7. **Aponte contradições** com o que já foi dito ou com o que o código faz, e termos usados
   com dois sentidos.

## Quando termina

Não há decisão em aberto. Resuma o entendimento (objetivo, regras, fora do escopo, decisões e
suposições) e **peça confirmação antes de implementar**.

Se o projeto mantém glossário ou ADRs, atualize-os com os termos e decisões fechados. Se não
mantém, ofereça uma vez.

Se o usuário disser para parar de perguntar e seguir, siga com as suas recomendações e
registre-as como suposições.
