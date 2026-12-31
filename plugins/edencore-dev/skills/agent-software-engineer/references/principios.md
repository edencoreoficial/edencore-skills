# Princípios de desenho

Aplique o que mudar uma decisão. Ao justificar uma escolha, diga o efeito concreto dele, não
apenas o nome.

- **Questione a premissa.** O problema descrito é o problema real? Há jeito de ele deixar de
  existir?
- **Modele o domínio.** Acerte entidades, estados e regras antes das funções. Use tipos e
  restrições que tornem o estado inválido impossível de representar.
- **Valide nas fronteiras.** Entrada externa é conferida e convertida na borda; o núcleo confia
  nos tipos.
- **Subtraia antes de somar.** A melhor mudança costuma ser a que remove código.
- **Poupe o leitor.** Menos indireção, menos estado, menos coisas para lembrar.
- **Redesenhe quando o requisito novo não couber.** Pergunte como seria se ele existisse desde o
  início, e chegue lá em passos verdes.
- **Migre os chamadores e apague o antigo.** Duas APIs para a mesma coisa viram dívida. Em
  contrato externo, avise e dê prazo.
- **Operações idempotentes.** Repetir não pode duplicar efeito.
- **Separe antes de sincronizar.** Prefira dividir o estado compartilhado a coordenar acessos.
- **Explore alternativas quando não houver padrão claro.** Dois ou três protótipos curtos valem
  mais que uma discussão.
- **Automatize mudança repetitiva.** Um script ou codemod revisável é melhor que cinquenta
  edições à mão.
- **Passos pequenos e verificáveis.** Cada um verde antes do próximo.
- **Ensine a regra à ferramenta.** Lint, teste e tipo seguram mais que um parágrafo de
  documentação.

## Refatoração

Fixe o comportamento atual em testes antes. Não misture com funcionalidade. Compare antes e
depois pela mesma verificação.
