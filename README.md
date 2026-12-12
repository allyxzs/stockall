# Stockall

**Um espaço de trabalho simples e cuidadoso para cadastrar produtos e acompanhar o estoque.**

O Stockall ajuda pequenos negócios a manterem catálogo, saldo, custo, localização e histórico em um só lugar. Produtos diferentes podem ter definições diferentes: um eletrônico pode guardar voltagem e garantia; uma peça de roupa, tamanho e material; um alimento, lote e validade.

## Prévia da interface

A identidade visual usa tons de papel, verde profundo e cores discretas para sinalizar situações. Os quadros abaixo são prévias renderizadas a partir das telas e dos componentes atuais do Stockall.

![Prévia da visão geral do Stockall](assets/previews/visao-geral.png)

| Catálogo de produtos | Cadastro com campos flexíveis |
| --- | --- |
| ![Prévia do catálogo de produtos](assets/previews/catalogo.png) | ![Prévia do formulário de cadastro](assets/previews/cadastro-produto.png) |

### Passeio pelas telas

![Demonstração em GIF das telas de resumo, catálogo e cadastro](assets/previews/tour-stockall.gif)

## O que você pode fazer

### Catálogo de produtos

- Cadastrar produtos com nome, categoria, perfil, SKU, código de barras, fornecedor e foto opcional por URL.
- Definir quantidade, unidade de medida, estoque mínimo, custo, preço de venda e localização física.
- Abrir o detalhe de um item para consultar saldo, valor em estoque, fornecedor, localização e campos adicionais.
- Editar, excluir e alternar entre tabela e cartões.
- Pesquisar por nome, SKU, código de barras, fornecedor ou categoria.
- Filtrar por categoria e disponibilidade; ordenar por nome, data, quantidade ou valor.

### Perfis para produtos diferentes

Use os perfis incluídos ou crie os seus em **Configurações**. Cada perfil pode adicionar campos de texto, número, data ou lista de opções.

| Perfil | Exemplos de definições | Indicado para |
| --- | --- | --- |
| Geral | Campos básicos do catálogo | Itens variados |
| Eletrônicos | Marca, voltagem e garantia | Aparelhos e acessórios |
| Moda e vestuário | Tamanho, cor e material | Roupas e acessórios |
| Perecíveis | Lote, validade e armazenamento | Alimentos e bebidas |
| Cosméticos | Volume, tipo de pele e validade | Cuidados pessoais |

### Movimentações e alertas

- Registrar **entradas**, **saídas** e **ajustes** de saldo.
- Guardar data e hora, quantidade anterior, saldo resultante, motivo, observação e responsável.
- Impedir saídas maiores que o saldo disponível.
- Acompanhar itens abaixo do mínimo, sem unidades e com validade próxima.
- Consultar o ritmo de entradas e saídas e as movimentações recentes no painel inicial.

### Importação, exportação e backup

- Exportar e importar produtos em CSV.
- Exportar ou restaurar um backup JSON com produtos, categorias, perfis e movimentos.
- Incluir a URL da foto no CSV exportado.

## Começar

Abra `index.html` em um navegador moderno. O Stockall não precisa de instalação ou de uma conta. Um catálogo de exemplo é carregado no primeiro acesso; os dados podem ser restaurados em **Configurações**.

## Fluxo sugerido

1. Abra **Produtos** e escolha **Novo produto**.
2. Selecione uma categoria e o perfil que corresponde ao item.
3. Informe saldo, unidade, mínimo para reposição, custo e localização.
4. Use **Movimentações** para registrar recebimentos, vendas, devoluções, perdas ou contagens.
5. Acompanhe os avisos em **Alertas** e faça um backup em **Configurações**.

## Atalhos

| Tecla | Ação |
| --- | --- |
| `/` | Focar a busca global |
| `N` | Abrir o cadastro de produto |
| `Esc` | Fechar a janela aberta |

## Dados e privacidade

O catálogo fica no armazenamento local do navegador. Esta versão não sincroniza dados entre dispositivos e não envia informações para um servidor. Para transferir o estoque, exporte um backup JSON e importe-o no outro navegador.

## Compatibilidade

Interface responsiva para desktop, tablet e celular. O aplicativo funciona em navegadores atuais com JavaScript e armazenamento local habilitados.

## Estrutura do projeto

```text
.
├── index.html                    # Telas, tabelas, janelas e formulários
├── styles.css                    # Identidade visual, temas e adaptação a telas
├── app.js                        # Catálogo, perfis, alertas e movimentações
└── assets/
    ├── mark.svg                  # Símbolo do Stockall
    └── previews/                 # Prévia visual e passeio animado
```

## Limites desta versão

- Os dados pertencem ao navegador em que foram cadastrados; limpar os dados do navegador pode removê-los.
- A URL da foto precisa estar acessível no navegador para que a imagem apareça.
- CSV é voltado ao catálogo de produtos; o backup JSON também preserva categorias, perfis e movimentações.

## Licença

Ainda não definida.
