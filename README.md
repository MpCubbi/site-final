# Sonhos do Mar — Moda Praia Infantil

Site institucional desenvolvido para a **Sonhos do Mar**, uma loja de roupas de banho infantis. O projeto apresenta a identidade da marca, seus produtos, avaliações de clientes e informações de contato, oferecendo uma experiência simples e intuitiva para os visitantes.

O site funciona como uma vitrine digital: os clientes podem conhecer os modelos e suas estampas e, para consultar a disponibilidade ou realizar uma compra, são direcionados à loja oficial na Shopee.

## Objetivo do projeto

Desenvolver um site com aparência profissional, utilizando exclusivamente **HTML5 e CSS3**, aplicando conceitos de estruturação semântica, organização de páginas, estilização e responsividade.

## Tecnologias utilizadas

- **HTML5:** estruturação do conteúdo e organização semântica das páginas.
- **CSS3:** identidade visual, layouts, animações, interações visuais e adaptação para diferentes tamanhos de tela.

O projeto não utiliza JavaScript, frameworks ou bibliotecas externas.

## Páginas do site

| Página | Descrição |
|---|---|
| `index.html` | Página inicial, com apresentação da loja, produtos em destaque e prévia das avaliações. |
| `catalogo.html` | Catálogo dos três modelos de roupas de banho, com preços e opções de estampas. |
| `avaliacoes.html` | Página dedicada aos comentários e avaliações de clientes. |
| `sobre.html` | Apresentação da marca, seu propósito e seus valores. |
| `contato.html` | Informações sobre o atendimento e direcionamento para o chat da Shopee. |

## Produtos apresentados

O catálogo contém três modelos de roupas de banho infantis:

| Produto | Preço | Variações |
|---|---:|---:|
| Biquíni ombro único | R$ 29,90 | 6 estampas |
| Biquíni cropped com amarração | R$ 35,90 | 4 estampas |
| Sunga boxer infantil | R$ 25,90 | 6 estampas |

As variações são apresentadas dentro de cada produto, evitando que cada estampa seja tratada como um produto separado.

## Funcionalidades

- Navegação entre páginas por meio de um menu compartilhado.
- Layout responsivo para diferentes resoluções de tela.
- Catálogo com imagens, descrições e preços.
- Seleção visual de estampas utilizando campos `radio` e seletores CSS.
- Menu adaptável para dispositivos móveis, utilizando checkbox e CSS.
- Efeitos de interação em links e elementos da interface.
- Imagens com carregamento otimizado por meio do atributo `loading="lazy"`.
- Links externos para a loja oficial da Sonhos do Mar na Shopee.

## Organização dos arquivos

```text
sonhos-do-mar/
│
├── index.html
├── catalogo.html
├── avaliacoes.html
├── sobre.html
├── contato.html
│
├── css/
│   └── style.css
│
└── imagens/
    ├── logo/
    │   ├── favicon.png
    │   ├── logo.png
    │   └── logo-cabecalho.png
    │
    ├── produtos/
    │   └── imagens dos produtos e suas variações
    │
    └── banners/
        └── imagens utilizadas na apresentação visual
```

## Identidade visual

A identidade visual foi construída a partir de uma proposta minimalista e infantil, utilizando principalmente:

- Branco como cor predominante.
- Azul-céu em tons suaves.
- Elementos visuais leves e delicados.
- Fotografias dos produtos como parte central da apresentação.
- Tipografia e espaçamentos pensados para facilitar a leitura.

## Recursos de HTML e CSS aplicados

**HTML:**
- Elementos semânticos, como `header`, `nav`, `main`, `section`, `article` e `footer`.
- Hierarquia de títulos com `h1`, `h2` e `h3`.
- Links internos e externos com `a`.
- Imagens com atributos `src`, `alt` e `loading`.
- Campos de seleção com `input` e `label`.
- Atributos de acessibilidade, como `aria-label` e `aria-labelledby`.

**CSS:**
- Variáveis personalizadas com `:root`.
- Flexbox e CSS Grid para organização dos layouts.
- Pseudoclasses como `:hover`, `:focus-visible` e `:checked`.
- Pseudoelementos como `::before`.
- Transições e transformações com `transition` e `transform`.
- Posicionamento com `relative`, `absolute` e `sticky`.
- Responsividade com `@media`.
- Ajustes de acessibilidade com `prefers-reduced-motion`.

## Limitações do projeto

O site foi desenvolvido como uma vitrine institucional e não possui funcionalidades de comércio eletrônico próprio.

Por isso, não conta com:
- Carrinho de compras.
- Finalização de pedidos.
- Sistema de pagamentos.
- Banco de dados.
- Cadastro ou autenticação de usuários.
- Gerenciamento automático de estoque.
- Envio de formulários ou atendimento integrado.

As compras e o atendimento são realizados diretamente pela Shopee.

## Observações

O conteúdo apresentado tem como referência a loja Sonhos do Mar. Informações que ainda dependem de confirmação, como determinados dados de avaliações e textos institucionais, devem ser revisadas antes de uma publicação comercial definitiva.

## Loja oficial

[Sonhos do Mar na Shopee](https://shopee.com.br/sonhosdomar)

---

Desenvolvido como projeto acadêmico, com foco na aplicação prática de HTML5 e CSS3.
