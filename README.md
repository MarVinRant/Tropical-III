# Pizzaria Tropical

Landing page responsiva da Pizzaria Tropical, recriada em React + Vite a partir do cardápio oficial e da página de referência.

## Visão geral

O projeto apresenta o cardápio digital da pizzaria com:

- busca por sabor e ingrediente;
- filtros por pizzas salgadas, doces, beirutes e bordas;
- cards com fotos ilustrativas temporárias;
- carrinho persistido no navegador;
- resumo do pedido enviado para o WhatsApp;
- layout responsivo para celular, tablet e desktop;
- suporte a substituição futura das imagens por fotos reais.

## Stack

- React 19
- Vite 8
- JavaScript (ES Modules)
- CSS responsivo
- pnpm

## Executando localmente

```bash
pnpm install
pnpm dev
```

Depois, abra o endereço exibido pelo Vite no terminal.

## Build de produção

```bash
pnpm build
pnpm preview
```

O build gera os arquivos finais na pasta `dist/`.

## Estrutura

```text
.
├── src/
│   ├── assets/       # Imagens do hero e fotos temporárias do cardápio
│   ├── data.js       # Produtos, ingredientes e preços
│   ├── main.jsx      # Componentes e comportamento da aplicação
│   └── styles.css    # Identidade visual e responsividade
├── index.html
└── package.json
```

## Imagens do cardápio

As imagens atuais são ilustrativas e foram geradas por IA para servir como placeholders visuais. Elas estão organizadas por categoria e podem ser substituídas individualmente em `src/assets/` sem alterar a lógica dos cards.

## Deploy

O projeto é compatível com Vercel. O comando de build é `pnpm build` e a saída é a pasta `dist/`.

## Licença

Projeto desenvolvido para a Pizzaria Tropical. Uso e publicação conforme autorização do proprietário.
