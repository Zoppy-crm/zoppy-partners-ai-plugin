---
name: zoppy-partners-pedidos
description: "Envia pedidos à Partners API da Zoppy (/orders) com o total e as datas esperados. Use ao gerar código que cria, reenvia (PUT), busca, lista ou exclui pedidos; ao montar subtotal, discount e shipping (não existe campo total); ao escolher o status (completed, on-hold, canceled, processing), marcar entregue (subStatus) ou registrar troca e devolução; ao decidir createdAt e completedAt ou enviar carga histórica; ao ligar itens e cupom usado ao pedido; e ao investigar total negativo, frete descontado duas vezes, pedido fora do período da venda ou itens que sumiram. Gatilhos em inglês: create/update order, subtotal with shipping, order status, order line items, order exchange/return. Não use para autenticação e paginação (skill zoppy-partners-api), cliente (zoppy-partners-clientes), produto (zoppy-partners-produtos), carrinho abandonado (zoppy-partners-carrinho-abandonado), cupons e webhooks (zoppy-partners-cupons-webhooks), loja do pedido (zoppy-partners-lojas) ou vendedor do pedido (zoppy-partners-vendedores)."
---

# Pedidos na Partners API da Zoppy

**Regras fixas desta skill** (valem em toda tarefa, mesmo curta):
1. Antes de entregar código ou de chamar a API, rode você mesmo, no terminal, `node <pasta desta skill>/scripts/validate.mjs --schema=pedido.create` (ou `pedido.update`) em cada corpo, também os que um script vai montar, e leia cada `ERRO` e `AVISO`. Não deixe essa etapa para o usuário.
2. Em teste, o `externalId` leva o prefixo do usuário inteiro; na limpeza, apague também os cupons de `GET /coupons/order/{id}`.
3. Nunca invente dado que o usuário não deu (data e hora da venda, loja, vendedor, cupom): pergunte, ou deixe o campo de fora e avise.
4. Depois do `POST`, espere alguns segundos e releia antes de um `PUT` no mesmo pedido: um `PUT` logo em seguida pode ser desfeito.
5. Releia com `GET /orders/{id}` depois de cada escrita e compare total, datas, status, itens e loja com o que mandou.

## Antes de gerar código

1. Leia a skill `zoppy-partners-api` para autenticação (`Authorization: Bearer` + `zoppy-access`), base URL e paginação. Credenciais: leia `ZOPPY_PARTNERS_TOKEN`, `ZOPPY_ACCESS` e `ZOPPY_PARTNERS_BASE_URL` só dentro do código. Nunca imprima, ecoe ou liste o ambiente (`env`, `printenv`, `echo $ZOPPY_...`) nem cole os valores em arquivo, log ou resposta; para conferir se existem, teste só a presença (`process.env[k] ? 'definida' : 'AUSENTE'`), sem mostrar o valor.
2. O cliente precisa existir antes (veja a skill `zoppy-partners-clientes`) e os produtos também, se o pedido tiver itens (skill `zoppy-partners-produtos`). O pedido usa os **ids da Zoppy** devolvidos por esses cadastros, não os seus `externalId`.
3. Dado criado em teste ou só para ver a resposta leva o prefixo definido pelo usuário e é apagado no fim (regra em `zoppy-partners-api`), inclusive os cupons que as automações da conta geram a partir do pedido (seção "Automações da conta").
4. Todo corpo de `POST` e `PUT` de pedido passa pelo validador antes de ser enviado ou de entrar no código que você devolve:

```bash
node scripts/validate.mjs --schema=pedido.create '<json>'   # POST /orders
node scripts/validate.mjs --schema=pedido.update '<json>'   # PUT /orders/{id}
```

Execute o validador, sem precisar ler o código dele (Node 18 ou mais novo, sem dependências). `scripts/validate.mjs` fica na pasta desta skill (a pasta deste SKILL.md), não no projeto em que você trabalha: rode o comando de dentro dela ou troque `scripts/` pelo caminho completo (no Claude Code, `${CLAUDE_SKILL_DIR}/scripts/validate.mjs`). Saída `0` sem `ERRO` (pode ter `AVISO`), `1` com `ERRO`, `2` uso incorreto. `--file=<caminho>` lê o payload de um arquivo, `--json` devolve o resultado para máquina e `--help` mostra o uso. `ERRO` é payload que a API recusa ou grava com valor errado. `AVISO` é algo que a API aceita com 200 mas grava diferente do que você provavelmente espera: leia cada um.

## Endpoints

| Método e rota | O que faz | Sucesso | Não encontrado |
|---|---|---|---|
| `GET /orders?after=...&page=1&pageSize=50` | Lista pedidos com `createdAt` a partir de `after`; `updatedAt` opcional filtra por atualização | 200 `{data, pagination}` | |
| `GET /orders/{id}` | Busca pelo id da Zoppy | 200 | 404 `Order not found` |
| `GET /orders/external/{externalId}` | Busca pelo seu id | 200 | 404 `Order not found` |
| `POST /orders` | Cria | 200 | |
| `PUT /orders/{id}` | Reenvia o pedido (substitui valores, status, datas e itens) | 200 | 404 `Pedido não encontrado` |
| `DELETE /orders/{id}` | Exclui | 200 `{"result":true}` | 404 `Order not found` |

O `POST` responde 200, não 201. Depois de excluído, o pedido some das buscas e o mesmo `externalId` pode ser usado de novo.

## Valores: não existe campo `total`

A Zoppy **não recebe `total`** (se vier, é ignorado). Ela grava:

```
total = subtotal - discount - shipping
```

O `total` gravado é o valor dos produtos com desconto, **sem frete**. Por isso:

- **`subtotal` = itens + frete, antes do desconto.** Se o `subtotal` vier só com os itens, o frete é descontado do total.
- **`discount`** = desconto sobre os produtos.
- **`shipping`** = frete cobrado do cliente. **Frete grátis ou zerado por cupom é `shipping: 0`**, e o frete não entra no `subtotal` nem no `discount`.
- **Envie sempre `discount` e `shipping`, mesmo que 0.** Sem um deles a API responde 200 mas grava `total` 0 (a resposta do `POST`/`PUT` traz `total` e `subtotal` `null`; o `GET` traz `total` 0).
- A API não recusa total negativo: `subtotal` menor que `discount + shipping` grava total negativo sem erro.

Na resposta, `total` é o valor gravado e `subtotal` é recalculado como `total + discount + shipping`.

| Exemplo | Payload certo | `total` gravado |
|---|---|---|
| Itens 131,60, frete 20, desconto 7,58 | `subtotal 151.60, discount 7.58, shipping 20` | 124,02 |
| Mesmo pedido com `subtotal` só dos itens (errado) | `subtotal 131.60, discount 7.58, shipping 20` | 104,02 |
| Itens 100, frete grátis, desconto 10 | `subtotal 100, discount 10, shipping 0` | 90 |
| Itens 50 com cupom de 100% e frete grátis | `subtotal 50, discount 50, shipping 0` | 0 |
| Mesmo pedido mandando o frete de 10 como cobrado (errado) | `subtotal 50, discount 60, shipping 10` | -20 |

Números vão como número JSON. `"151.60"` como texto responde 400. A resposta do `POST` e do `PUT` pode trazer o total com casas longas (`124.01999999999998`); o `GET` devolve `124.02`. Compare em centavos.

## Status

Aceita exatamente, em minúsculas: `completed` (pago ou confirmado), `on-hold` (aguardando pagamento), `canceled` (com um L) e `processing`. Qualquer outro valor, inclusive `cancelled`, `Completed`, `pending` ou status ausente, responde `422 Invalid status`.

- `processing` no `POST` é gravado como `on-hold`. No `PUT` fica `processing`. Use `on-hold`.
- `completedAt` só é gravado com status `completed`; com outro status ele vira `null`.
- `completed` sem `completedAt`: no `POST` o pedido fica sem `completedAt`; no `PUT` a API mantém o `completedAt` anterior.
- Não existe status de troca nem de devolução. Devolução total é um `PUT` com `canceled`; veja "Troca e devolução".

### Pedido entregue: `subStatus`

Para marcar o pedido como entregue ao cliente, envie `subStatus: "delivered"` junto com `status: "completed"`. É o que dispara o gatilho **Entregue** dos fluxos de automação no painel; o status continua `completed`.

- Uso típico: `completed` quando o pedido é pago ou confirmado e, quando ele for entregue, um `PUT /orders/{id}` com o pedido inteiro, `status: "completed"` e `subStatus: "delivered"`. O pedido entra no fluxo de Entregue uma vez só; reenviar o `delivered` não dispara de novo.
- Só `delivered` é aceito. Outro valor responde `422 Invalid subStatus`.
- `delivered` com status diferente de `completed` responde `422 subStatus requires status completed` e nada é gravado. Pedido com pagamento na entrega fica `on-hold` até o pagamento ser lançado; só depois marque como entregue.
- No `PUT`: `subStatus` ausente mantém o valor gravado, `null` apaga o `delivered`, e um status diferente de `completed` também apaga.
- A resposta e o `GET` trazem `subStatus` (`delivered` ou `null`).

## Datas: `createdAt` é a data da venda

`createdAt` é a data do pedido. É por ela que a listagem filtra (`after`). Se ela faltar, a Zoppy usa outra data:

| Operação | `createdAt` gravado |
|---|---|
| `POST` com `createdAt` | o `createdAt` enviado |
| `POST` sem `createdAt`, com `completedAt` | o `completedAt` (mesmo com status diferente de `completed`) |
| `POST` sem os dois | o momento em que a Zoppy recebeu |
| `PUT` com `createdAt` | o `createdAt` enviado |
| `PUT` sem `createdAt`, com `completedAt` | **troca a data do pedido pela do `completedAt`** |
| `PUT` sem os dois | mantém a data atual |

Venda em 05/09 confirmada em 09/09 sem `createdAt` fica datada de 09/09 e não aparece no período da venda. **Envie sempre `createdAt`, inclusive no `PUT`.** O validador dá `ERRO` quando falta `createdAt` e vem `completedAt`.

Formato: ISO 8601 com fuso, ex. `2026-09-05T10:26:00-03:00`. O que a API faz com outros formatos:

| Enviado | Gravado (UTC) |
|---|---|
| `2026-09-05T10:26:00-03:00` | `2026-09-05T13:26:00.000Z` |
| `2026-09-05 10:26` ou `2026-09-05T10:26:00` (sem fuso) | `2026-09-05T13:26:00.000Z` (lido no horário de Brasília) |
| `2026-09-05` (só a data) | `2026-09-05T00:00:00.000Z`, que é 04/09 às 21h em Brasília |
| `05/09/2026` | `2026-05-09T03:00:00.000Z` (lido como mês/dia: 9 de maio) |
| `ontem` | 400 `createdAt must be a Date instance` |

O validador recusa data sem fuso de propósito, para não depender dessa interpretação.

## `PUT` é reenvio completo

O `PUT /orders/{id}` recalcula o total e substitui o pedido. Mande o pedido inteiro, como no `POST`, sem `externalId` e `customerId`, e com uma ressalva para o cupom: só envie `couponCode` se o cupom existir na Zoppy (veja abaixo).

- Recalcula `total` com o `subtotal`, `discount` e `shipping` enviados. Sem `discount` ou `shipping`, grava total 0.
- **`lineItems` ausente apaga todos os itens do pedido.** Reenvie os itens sempre.
- `externalId` e `customerId` no corpo são ignorados: não mudam depois de criados.
- Sem `couponCode`, `provider`, `storeId`/`store` ou vendedor, mantém o que já estava. O `PUT` não remove vendedor; `couponCode: ""` apaga o cupom do pedido.
- **`couponCode` que não existe na Zoppy responde `422 Coupon code not found` e nada é gravado**, mesmo que o `POST` do mesmo pedido tenha aceitado esse código (o `POST` aceita qualquer código). Cupom do seu sistema ou de outra plataforma: omita `couponCode` no `PUT`; ausente mantém o cupom gravado.

**Confira o `PUT` lendo de volta.** Um `PUT` enviado poucos segundos depois do `POST` do mesmo pedido às vezes é desfeito: o processamento do `POST` regrava a versão anterior e o `GET` volta com os valores do `POST`, mesmo com o `PUT` tendo respondido 200. Depois do `PUT`, espere alguns segundos, faça `GET /orders/{id}` e, se o pedido não refletir o `PUT`, reenvie.

Para sincronizar sem duplicar: `GET /orders/external/{externalId}`; 404 → `POST /orders`; 200 → `PUT /orders/{id}` com o `id` devolvido.

## Troca e devolução

A API não tem rota nem status de troca ou devolução. Os dois casos são um `PUT /orders/{id}` no pedido original, e o `PUT` substitui todos os itens: a lista `lineItems` enviada vira a lista inteira, e item que ficar de fora é removido.

- **Troca de produto**: `PUT` com o pedido completo depois da troca: em `lineItems`, todos os itens que o pedido passa a ter, inclusive os que não foram trocados; `subtotal`, `discount` e `shipping` novos; o mesmo `status`; e o `createdAt` e o `completedAt` originais, para a data da venda não mudar.
- **Devolução total**: `PUT` com `status: "canceled"` e o pedido completo, `lineItems` inclusive (sem eles os itens são apagados). Pedido cancelado deixa de contar no histórico de compras do cliente, que só conta pedidos `completed`.

```json
{
  "status": "completed",
  "subtotal": 231.9,
  "discount": 0,
  "shipping": 12,
  "lineItems": [
    { "productId": "6866cb99-343f-449f-97d8-f7a33d12030a", "quantity": 1 },
    { "productId": "3f2b8c1e-5d7a-4e9b-a6c4-1b2d3e4f5a6b", "quantity": 1 }
  ],
  "createdAt": "2024-03-15T11:10:00-03:00",
  "completedAt": "2024-03-15T11:30:00-03:00"
}
```

Para a devolução total, o mesmo corpo com `"status": "canceled"` e sem `completedAt`.

## Cliente, itens, cupom, vendedor e loja

- **`customerId`** (obrigatório no `POST`): id da Zoppy do cliente. O `externalId` do cliente ou um id inexistente responde `422 Customer not found`. O endereço e o telefone do pedido vêm do cadastro do cliente; não existe campo de endereço no pedido. Pedido de cliente excluído responde `422 Customer address not found` no `PUT`.
- **`lineItems`**: `[{ "productId": "<id da Zoppy>", "quantity": 2 }]`. `productId` inexistente ou com o `externalId` do produto é descartado sem erro. `quantity` é obrigatório, número, mínimo 0, e é gravado inteiro (1.5 vira 2). Não há preço por item: a resposta traz o preço do cadastro do produto. Itens em outro campo (`items`) são ignorados.
- **`couponCode`**: código do cupom usado. Se o cupom existir na conta, a resposta traz `couponUsed` e, segundos depois, o cupom passa a constar como usado. Com cupom existente e `discount: 0`, a Zoppy preenche o `discount` com o valor do cupom e o `subtotal` lido de volta aumenta: envie o desconto real.
- **Vendedor**: `userId` ou `seller`. Vendedor não encontrado não dá erro: o pedido fica sem vendedor. Como cadastrar e como o pedido acha o vendedor: skill `zoppy-partners-vendedores`.
- **Loja**: `storeId` ou `store`. `storeId` inexistente ou de loja inativa responde 422; pedido sem loja reconhecida vai, sem erro, para a loja padrão "Integrador Externo". Como escolher, reaproveitar lojas e corrigir pedidos na loja errada: skill `zoppy-partners-lojas`.
- **`provider`**: texto livre, gravado e devolvido como veio.
- **`createCoupon`** e **`orderFromZoppy`**: aceitos (booleanos), mas não alteram o pedido gravado nem criam cupom.

### Automações da conta

Todo `POST` e `PUT` aceito entra no processamento de pedidos da Zoppy segundos depois: registra o uso do cupom e roda as automações de pedido configuradas na conta, exceto no pedido antigo criado por `POST` (próxima seção). Pedido `completed`, e também pedido em outro status se a conta tiver fluxo para ele (um fluxo de pedido `on-hold`, por exemplo), pode disparar um fluxo que cria cupom ou giftback para o telefone do cliente. O cupom aparece segundos depois em `couponCreated` no `GET /orders/{id}` e em `GET /coupons/order/{id}`. O que dispara depende da configuração da conta.

- Ao testar, depois de cada pedido espere alguns segundos, liste esses cupons (`GET /coupons/order/{id}` ou `GET /coupons/phone/{telefone}/many`) e apague-os na limpeza (skill `zoppy-partners-cupons-webhooks`).
- Antes de enviar pedidos reais ou carga histórica, confira com o time da Zoppy quais fluxos estão ligados na conta: o cliente pode receber cupom gerado por esses fluxos.

### Pedido antigo e carga histórica

Um `POST /orders` com data de venda (`createdAt`, ou `completedAt` se `createdAt` faltar) **7 dias ou mais antes do dia do envio** entra como retroativo: é gravado e conta nos relatórios e no histórico do cliente, mas **não dispara fluxo de automação**. Com menos de 7 dias, dispara normalmente. A conta é por dia de calendário no horário de Brasília: num envio em 17/12, venda de 10/12 ou anterior é retroativa; de 11/12 em diante, dispara.

- A janela é de 7 dias sem `provider` ou com `provider` de parceiro (`proprietary`, por exemplo). Com `provider` de integração nativa da Zoppy (`shopify`, `woocommerce` etc.), é de 30 dias.
- O reprocessamento diário da Zoppy segue a mesma regra: o pedido antigo não dispara depois.
- **Carga histórica vai por `POST`, com `createdAt` real da venda.** O `PUT` não aplica essa regra: cada `PUT` reprocessa o pedido como venda normal e pode disparar fluxo. Na sincronização (`GET /orders/external/{externalId}` → 404 `POST`, 200 `PUT`), não reenvie por `PUT` pedido antigo que não mudou.

## Idempotência

O mesmo `externalId` duas vezes no `POST` responde `422 External id already exists` e não cria outro pedido. Sem `externalId`, cada `POST` cria um pedido novo. Envie sempre o `externalId`.

## Erros comuns

| Situação | Status e corpo |
|---|---|
| Campo com tipo errado ou ausente (`subtotal`, `customerId`, `lineItems[].quantity`) | 400 `{"message":["subtotal must be a number conforming to the specified constraints"],...}` (lista) |
| Regra de negócio | 422 `{"message":"Invalid status",...}` (texto; várias regras saem juntas, separadas por vírgula) |
| `externalId` repetido | 422 `External id already exists` |
| Cliente inexistente | 422 `Customer not found` |
| Loja inexistente ou inativa | 422 `Store not found for this company (storeId: ...)` ou `Store "<nome>" is inactive and cannot receive orders ...` |
| Pedido inexistente | 404 `Order not found` (GET, DELETE) ou `Pedido não encontrado` (PUT) |

Lista completa em `references/erros.md`.

## Mais detalhes

Use os exemplos como modelo de código: leia o arquivo e adapte ao projeto. Só execute um exemplo se
o usuário pedir, com as três variáveis de ambiente de uma conta de teste e a partir da pasta desta
skill (os caminhos abaixo são relativos a ela). Os que gravam dados usam o prefixo `skills-test-` e
apagam o que criaram.

- `references/campos.md`: todos os campos do request e da resposta.
- `references/erros.md`: erros com corpo real e casos de borda.
- `assets/examples/01-criar-pedido.mjs` e `.curl.sh`: cria cliente e produto, cria pedido com frete e desconto, confere `total`, `subtotal`, datas e externalId repetido, e apaga tudo.
- `assets/examples/02-reenviar-pedido-put.mjs` e `.curl.sh`: reenvio por `PUT` conferindo total recalculado, `createdAt` mantido e itens.
- `assets/examples/*.fixture.json`: payloads do caso de frete descontado duas vezes, errado e certo, para rodar no validador.
