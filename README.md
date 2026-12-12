# Stockall

**Cadastro e controle de estoque para produtos de diferentes tipos.** Stockall reúne o catálogo, os saldos, as movimentações e os avisos de reposição em uma interface responsiva em português.

## Recursos

- Cadastre produtos com categoria, SKU, código de barras, fornecedor, unidade, localização, saldo, mínimo, custo e preço de venda.
- Use perfis prontos para eletrônicos, vestuário, perecíveis e cosméticos, ou crie um perfil com campos próprios de texto, número, data ou lista.
- Registre entradas, saídas e correções de saldo. O histórico guarda quantidade anterior, quantidade resultante, motivo, notas e data.
- Consulte valor do estoque a custo, total de unidades, composição por categoria e ritmo de movimentação.
- Receba alertas para itens abaixo do mínimo, sem saldo ou com validade nos próximos 30 dias.
- Pesquise por nome, SKU, código de barras, fornecedor e categoria; ordene e filtre o catálogo.
- Exporte o catálogo como CSV e faça backup completo em JSON. Também é possível importar os dois formatos.
- Alterne entre tema claro e escuro. A interface funciona em desktop, tablet e celular.

## Começar

Abra `index.html` em um navegador moderno. Não há servidor, conta ou instalação de dependências. O catálogo de demonstração aparece no primeiro acesso e pode ser restaurado em **Configurações**.

## Fluxo básico

1. Em **Produtos**, cadastre um item, selecione sua categoria e o perfil de definições.
2. Informe saldo inicial, quantidade mínima, custo e localização.
3. Em **Movimentações**, registre cada recebimento, venda, devolução, perda ou contagem.
4. Confira alertas e resumo na **Visão geral**.
5. Exporte um backup JSON para guardar ou transferir os dados.

### Perfis e campos diferentes

Os perfis prontos adicionam campos que fazem sentido para cada produto: voltagem e garantia para eletrônicos; tamanho, cor e material para vestuário; lote, validade e armazenamento para perecíveis. Em **Configurações**, crie outros perfis com campos de texto, número, data ou lista de opções.

### Movimentação de estoque

- **Entrada** soma a quantidade informada.
- **Saída** reduz o saldo e não permite ultrapassar o que está disponível.
- **Ajuste** define o saldo contado como o novo total.

## Dados

Produtos, perfis, categorias e movimentos são guardados no armazenamento local do navegador. O Stockall não envia os dados para um servidor e não sincroniza entre aparelhos. Use **Backup completo** para transferir o catálogo ou manter uma cópia de segurança.

## Arquivos

```text
.
├── index.html          # Páginas, tabelas e formulários
├── styles.css          # Interface responsiva e temas
├── app.js              # Produtos, perfis, alertas e movimentações
└── assets/mark.svg     # Ícone do Stockall
```

## Atalhos

- `/` foca a busca global.
- `N` abre o cadastro de produto.
- `Esc` fecha a janela aberta.
