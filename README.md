# Sohome Pricelist Markup

Modulo Odoo 18 (versao `18.0.1.0.0`) para aplicar `Markup` e `Over (%)` no pedido de venda.

## Como funciona

A lista de precos continua definindo o preco base de cada variante completa do produto.

No pedido de venda aparecem os campos:

- `Markup`
- `Over (%)`

Ao salvar o pedido, o modulo aplica esses fatores em cada linha:

```text
preco unitario base da linha * markup * (1 + over / 100)
```

Exemplo:

```text
preco base da linha = 1000.00
markup = 1.5
over = 5.26

preco unitario final = 1000.00 * 1.5 * 1.0526 = 1578.90
```

O modulo guarda internamente o preco base original da linha em `x_sohome_base_price`, para evitar multiplicar o preco repetidas vezes quando o pedido for salvo novamente.

### Valores padrao: o Over ja nasce ligado

Todo pedido nasce com `Markup = 1.0` e **`Over (%) = 5.26`** (padrao dos campos em `models/sale_order.py`). Ou seja, mesmo sem ninguem mexer nos campos, o preco unitario de cada linha sai multiplicado por `1.0526`.

O ajuste roda sempre que o pedido ou uma linha e criada ou gravada (`create`/`write` de `sale.order` e de `sale.order.line`), e nao so na tela: vale tambem para pedidos criados por codigo, importacao ou API, inclusive os gerados por outros modulos (por exemplo a calculadora). Gravar `price_unit` numa linha redefine o preco base da linha (`x_sohome_base_price`) e o fator e aplicado de novo sobre ele. Linhas de secao e nota (`display_type`) ficam de fora.

Quem gera pedido com preco ja fechado por outra regra precisa levar isso em conta: com o modulo instalado, o preco gravado na linha recebe o fator do pedido por cima. Este README nao afirma se o modulo esta instalado em cada base; ele esta na lista do `clone-addons.sh` do `docker-odoo`, o que so garante que o codigo esta na imagem.

## Permissoes

Existem permissoes separadas:

- `Sohome - Editar Markup no pedido`
- `Sohome - Editar Over no pedido`

Quem nao tiver o grupo de `Markup` nao ve nem altera o campo `Markup`.

Quem nao tiver o grupo de `Over` nao ve nem altera o campo `Over (%)`.

As permissoes tambem bloqueiam alteracao por importacao/API. A excecao e o superusuario (codigo rodando em `sudo`), que grava os dois campos sem checar grupo.

## Localizacao brasileira

O modulo foi pensado para uso com localizacao brasileira, mas nao substitui os addons fiscais. A localizacao BR continua vindo dos addons OCA instalados em `extra-addons`, como `l10n-brazil`.
