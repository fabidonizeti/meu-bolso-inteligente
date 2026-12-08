# Meu Bolso Inteligente - Tailwind CSS

Dashboard responsivo de uma fintech, desenvolvido com **HTML5** e **Tailwind CSS 4**, utilizando classes utilitárias, Flexbox, CSS Grid e abordagem Mobile First.

## Estrutura

- `dist/index.html`: página final pronta para abrir no navegador.
- `dist/css/styles.css`: CSS compilado pelo Tailwind.
- `src/input.css`: arquivo de entrada do Tailwind e tema personalizado.
- `package.json`: dependências e scripts de build.
- `package-lock.json`: versões exatas das dependências.

## Como visualizar

Abra diretamente o arquivo `dist/index.html`. O CSS compilado já acompanha o projeto, portanto não é necessário instalar dependências para visualizar a página.

## Como desenvolver

```bash
npm install
npm run dev
```

O comando `npm run dev` monitora alterações e atualiza `dist/css/styles.css`.

Para gerar uma build única:

```bash
npm run build
```

## Tecnologias

- HTML5 semântico
- Tailwind CSS 4 via Tailwind CLI
- CSS Grid e Flexbox por classes utilitárias
- Responsividade Mobile First com breakpoints `md`, `lg` e `xl`

Não foi utilizado JavaScript.
