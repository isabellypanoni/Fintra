# Fintra · Tela de cadastro

Tela de cadastro (Criar sua conta) da **Fintra**, aplicativo de finanças pessoais do projeto Fintech da FIAP, recriada a partir do protótipo da Fase 2 com **HTML, CSS e Tailwind CSS**.

![Tela de cadastro da Fintra](dist/img/preview.png)

## Como abrir

Abra o arquivo `dist/index.html` no navegador. Não é preciso instalar nada: o CSS gerado pelo Tailwind já está em `dist/css/styles.css`.

## Estrutura

```
fintra/
├── dist/                 versão final do projeto
│   ├── index.html        tela de cadastro
│   ├── css/styles.css    CSS gerado pelo Tailwind
│   └── img/              favicon e imagem de prévia
├── src/input.css         importação do Tailwind e identidade visual (cores, fontes, componentes)
├── package.json          scripts do Tailwind CLI
└── README.md
```

## Tecnologias

- HTML5 semântico, com formulário e validação nativa (campos obrigatórios, e-mail e senha com no mínimo 8 caracteres)
- Tailwind CSS 4 (Tailwind CLI)
- CSS (cores, fontes e componentes em `src/input.css`)
- Sem JavaScript: o indicador de força da senha muda sozinho enquanto a pessoa digita, usando só CSS (`:placeholder-shown`, `:invalid` e `:valid`)

## Como gerar o CSS de novo

Só é necessário se alguma classe for alterada no HTML.

```
npm install
npm run dev
```

## Identidade visual

| Cor | Hex | Uso |
|---|---|---|
| Floresta | #14392F | painel da marca |
| Verde | #1F6F5C | botão, links e campo em foco |
| Ouro | #C9A24B | detalhes e ilustração do caminho |
| Linha | #E3E7E3 | bordas dos campos |

Fontes: Fraunces nos títulos e Inter nos textos.

## Responsividade

No computador, o painel da marca fica à esquerda e o formulário à direita. No celular, o painel vira um topo compacto e os campos ficam um embaixo do outro.

---

Isabelly Panoni · Análise e Desenvolvimento de Sistemas · FIAP
