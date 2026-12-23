# gestor-marketplace

Para quem vende em marketplaces brasileiros (Mercado Livre, Shopee, Amazon, Magalu e outros). Pergunte em português e a IA responde com as contas feitas por um script, não de cabeça:

- **Quanto sobra numa venda:** tarifa (com faixas de preço), frete, imposto, anúncios e custo do produto.
- **Preço mínimo** para a margem que você quer, ou só para não ter prejuízo.
- **Qual canal compensa** para o mesmo produto.
- **Análise do relatório de vendas:** lucro e margem por canal e por produto, e quais produtos dão prejuízo. Lê CSV com `;` ou `,` e números como `R$ 1.234,56`.

Sem dependências: só Python 3.10+. Não acessa sua conta nem nenhuma API; só faz contas com o que você informa.

## Qual instalar

| | Skill | Servidor MCP |
|---|---|---|
| Onde funciona | Claude Code | Claude Code, Claude Desktop e outros clientes MCP |
| Margem, preço mínimo e comparação de canais | Sim | Sim |
| Análise do relatório de vendas | Sim | Não |

Na dúvida: no Claude Code, use a skill; no Claude Desktop, o servidor.

## Instalar a skill

Baixe este repositório e copie a pasta `gestor-marketplace` para a pasta de skills pessoais:

```bash
cp -R gestor-marketplace ~/.claude/skills/
```

Depois é só perguntar, por exemplo:

- "Vendo um fone a R$ 129,90 que me custa R$ 52. A tarifa é 12% e pago R$ 18 de frete, com 6% de imposto. Quanto sobra?"
- "Qual o preço mínimo para 20% de margem se a tarifa é 14% + R$ 20 por venda?"
- "Analisa esse relatório de vendas e me diz quais produtos dão prejuízo." (anexe o CSV)

## Instalar o servidor MCP

Baixe este repositório e copie `gestor-marketplace/modelos/taxas.exemplo.json` para um `taxas.json` seu, com as tarifas do seu painel de vendedor.

**Claude Code**

```bash
claude mcp add gestor-marketplace --env MARGEM_TAXAS=/caminho/taxas.json -- python3 /caminho/gestor-marketplace/gestor-marketplace/scripts/server.py
```

**Claude Desktop** (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "gestor-marketplace": {
      "command": "python3",
      "args": ["/caminho/gestor-marketplace/gestor-marketplace/scripts/server.py"],
      "env": { "MARGEM_TAXAS": "/caminho/taxas.json" }
    }
  }
}
```

Sem `MARGEM_TAXAS` ele também funciona: informe as taxas na pergunta.

| Ferramenta | O que faz |
|---|---|
| `calcular_margem` | Tarifa, repasse, lucro, margem e retorno sobre o custo de uma venda |
| `preco_minimo` | Menor preço que atinge a margem desejada, respeitando as faixas |
| `comparar_canais` | Mesmo produto e preço em vários canais, do mais para o menos lucrativo |
| `listar_canais` | Canais configurados, com fonte e data de verificação |

## Suas taxas

As tarifas mudam por categoria, tipo de anúncio e perfil do vendedor, então o projeto não traz taxas "oficiais": você informa as suas na pergunta ou num arquivo JSON. O formato está em [`gestor-marketplace/modelos/taxas.exemplo.json`](gestor-marketplace/modelos/taxas.exemplo.json), com valores só ilustrativos.

- `percentual`: tarifa em % sobre o preço de venda.
- `custo_fixo`: valor fixo por venda, em R$.
- `faixas`: tarifas por faixa de preço, em ordem crescente; `ate` é o preço máximo da faixa (inclusive) e a última usa `null`.

Campo com nome errado é recusado, para não virar um cálculo errado.

## Como o cálculo é feito

```
tarifa  = preço × percentual da faixa + custo fixo da faixa
lucro   = preço − tarifa − imposto − outros % − frete do vendedor − outros custos − custo do produto
margem  = lucro ÷ preço
```

O preço mínimo é arredondado para cima no centavo, então sempre atinge a margem pedida.

## Usar o script direto

```bash
cd gestor-marketplace
python3 scripts/gestor.py margem --preco 129.90 --custo 52 --percentual 12 --frete 18 --imposto 6
python3 scripts/gestor.py preco-minimo --custo 52 --percentual 14 --custo-fixo 20 --margem 20
python3 scripts/gestor.py vendas modelos/vendas_exemplo.csv --taxas modelos/taxas.exemplo.json --imposto 6
```

## Testes

```bash
python3 -m unittest discover -s tests -v
```

## Contribuir

Issues e pull requests são bem-vindos, principalmente:

- conversores para os relatórios exportados por cada marketplace (com um arquivo de exemplo anonimizado);
- modelos de taxas com fonte oficial e data de verificação;
- correções de cálculo, com teste.

## English

Claude skill and MCP server for sellers on Brazilian marketplaces: per-sale margin with tiered fees, minimum price for a target margin, channel comparison, and sales-report analysis (profit by channel and product, loss-making SKUs). Zero-dependency Python; fees are always supplied by the seller.

## Licença

MIT
