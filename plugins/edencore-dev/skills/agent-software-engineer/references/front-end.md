# Front-end

**Direção antes do código.** Quem usa, qual a tarefa principal da tela e o tom visual. Use os
tokens e componentes do projeto. Se não houver, crie poucos (cor, espaço, tipografia, raio) e
use só eles.

**Evite cara de IA:** gradiente roxo, tudo em cartões iguais, ícone decorativo em cada título,
hover exagerado, emoji como ícone, texto genérico, métricas e depoimentos inventados.
Hierarquia vem de tamanho, peso, espaço e contraste.

**Quatro estados** em toda tela com dados: carregando, vazio, erro e sucesso. Teste texto longo,
muitos itens e rede lenta.

## Estado

- Dado do servidor fica no cache do projeto, não duplicado em estado global.
- Calcule o derivável em vez de sincronizar com efeito.
- Filtro, aba e página compartilháveis ficam na URL.

## Formulários e acessibilidade

- Rótulo visível, erro ao lado do campo, dados preservados na falha, envio duplo bloqueado.
- Validação no cliente ajuda; a do servidor protege.
- HTML semântico, teclado completo, foco visível, contraste mínimo de 4,5:1,
  `prefers-reduced-motion` respeitado.

## Desempenho

Meça antes. Imagem com dimensão definida, código dividido por rota, lista longa virtualizada.
Metas: LCP até 2,5 s, INP até 200 ms, CLS até 0,1.

## Prova visual

Abra no navegador em cerca de 375 px e 1280 px, percorra o fluxo, confira console e rede e olhe
a captura. Não declare uma tela pronta sem vê-la. Sem navegador, diga isso no relatório.
