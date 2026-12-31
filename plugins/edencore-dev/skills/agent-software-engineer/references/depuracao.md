# Depuração e desempenho

Antes de colar logs ou erros, troque segredos e dados pessoais por `<REDACTED>`.

## 1. Construa o loop de reprodução

É a parte mais importante. Crie um comando que **falhe por causa deste defeito**: teste,
script, chamada HTTP, navegador automatizado. Ele deve ser rápido, determinístico e rodar sem
ajuda. Sem ele, qualquer hipótese é chute. Se não conseguir reproduzir, diga o que tentou e
peça a evidência que falta (log, entrada, ambiente).

Falha intermitente: repita muitas vezes e force a condição (concorrência, relógio, ordem) até
a taxa de falha ficar útil.

## 2. Reduza

Corte entradas, passos e configuração até que tudo o que sobrar seja necessário para a falha.
Veja o que mudou (`git log`, `git diff`, versões).

## 3. Hipóteses

Liste de 3 a 5, da mais à menos provável, cada uma refutável: "se for X, então mudar Y faz a
falha sumir". Mostre a lista ao usuário, que pode conhecer o histórico, e siga sem travar.

## 4. Instrumente

Uma variável por vez. Marque logs temporários com um prefixo único, como `[DEBUG-7f3a]`, para
achar e remover todos depois. Em desempenho, meça a linha de base antes e use profiler ou
plano de consulta, não intuição.

## 5. Corrija a causa

Escreva o teste de regressão antes da correção, no ponto público que exercita o defeito real.
Se não existe ponto testável, isso é um achado sobre o desenho: relate. `try/catch` que engole
erro, `sleep` e checagem de nulo espalhada escondem o sintoma.

## 6. Limpe

Rode o loop original, remova os logs marcados, procure o mesmo defeito em outros lugares e
registre no relato (e no commit) qual hipótese era a correta.

Depois de duas correções que não funcionaram, desfaça as **suas** alterações e reveja o modelo
mental antes de tentar a terceira.
