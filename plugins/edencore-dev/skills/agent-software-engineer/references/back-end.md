# Back-end

**Contrato primeiro.** Rota, entrada, saída, erros e códigos HTTP antes do código. Não quebre
contrato público sem versionar ou avisar.

**Camadas.** Transporte valida e traduz, domínio decide, persistência grava. Em projeto pequeno,
funções bem separadas bastam.

## Dados

- Integridade no banco: chave estrangeira, `unique`, `not null`, `check`. Validação só na
  aplicação perde para concorrência.
- Transação quando duas escritas precisam valer juntas. Para disputa pelo mesmo recurso, use
  restrição `unique` ou bloqueio, não "consultar e depois gravar".
- Índice conforme as consultas reais. Procure N+1 e listagem sem paginação.
- Dinheiro em inteiro (centavos) ou decimal. Data em UTC no banco, fuso só na exibição.
- Migração em produção: expandir, migrar, contrair. Não remova coluna no mesmo deploy em que o
  código deixa de usá-la.

## Falhas

- Toda chamada externa tem timeout. Retry só em operação idempotente, com espera crescente.
- Webhook, fila e pagamento precisam ser idempotentes.
- Erro ao cliente é claro e sem detalhe interno. Log com contexto e id de correlação, sem senha,
  token ou dado pessoal.

## Segurança

- Autorize no servidor, por recurso: "este usuário pode ver *este* registro?".
- Valide a entrada na borda com schema. Consulta sempre parametrizada.
- Senha com Argon2id ou bcrypt. Sessão em cookie `HttpOnly`, `Secure`, `SameSite`. Prefira
  biblioteca consolidada.
- Segredo em variável de ambiente ou cofre; `.env` no `.gitignore` e `.env.example` sem valores.
- Avalie limite de requisições, CORS restrito, SSRF em URL do usuário, tipo e tamanho de upload.
- Proteção que depende de proxy ou gateway deve estar no código ou documentada como requisito
  de deploy.

## Deploy

Confira variáveis, migrações, ordem de publicação, health check, monitoramento e como voltar.
