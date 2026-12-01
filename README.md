<div align="center">

# Milly Sweets

**Site bilíngue (inglês e português) da Milly Sweets, confeitaria de doces brasileiros em Worcester, Massachusetts (EUA), com pedidos pelo WhatsApp e Instagram.**

[**miliswet.vercel.app**](https://miliswet.vercel.app)

![React](https://img.shields.io/badge/React-19-2ee59d?style=flat-square&logo=react&logoColor=white&labelColor=0b1220)
![Vite](https://img.shields.io/badge/Vite-7-2ee59d?style=flat-square&logo=vite&logoColor=white&labelColor=0b1220)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-2ee59d?style=flat-square&logo=typescript&logoColor=white&labelColor=0b1220)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-2ee59d?style=flat-square&logo=tailwindcss&logoColor=white&labelColor=0b1220)

</div>

![Página inicial da Milly Sweets](docs/screenshot.png)

## Sobre

Site de cliente feito para a Milly Sweets, que vende doces brasileiros, sobremesas e bolo no pote em Worcester (MA). O objetivo é apresentar a marca e levar o cliente a encomendar pelo WhatsApp ou pelo Instagram: não há carrinho, checkout nem formulário.

O conteúdo usa apenas informações públicas do perfil da loja. Sabores, preços e disponibilidade não são listados como fato; o site orienta o cliente a confirmar tudo direto com a loja. As imagens são ilustrativas e identificadas como tal na página.

## Funcionalidades

- **Página única responsiva** com apresentação, cardápio por categoria (doces brasileiros, sobremesas, bolo no pote), história, como encomendar, perguntas frequentes e rodapé.
- **Alternância de idioma** entre inglês (padrão) e português do Brasil, com os textos dos dois idiomas centralizados em `Home.tsx`.
- **Botões de pedido** que abrem o WhatsApp com mensagem pronta e links para o Instagram `@milly__sweets`.
- **Notas de privacidade e de pedidos/entrega** coerentes com um site que não coleta dados.
- **SEO**: título, descrição e Open Graph em `client/index.html`, com conteúdo comercial no HTML inicial.
- **Imagens locais em WebP** servidas pelo próprio deploy.

## Stack

| Camada | Tecnologia |
|---|---|
| Interface | React 19 + TypeScript |
| Build | Vite 7 |
| Estilo | Tailwind CSS 4 + CSS próprio (`index.css`) |
| Ícones | lucide-react |
| Hospedagem | Vercel (build estático) |

O projeto partiu de uma base full-stack (Express, tRPC e Drizzle em `server/` e `drizzle/`), mantida no repositório, mas o site publicado é **somente front-end**: o build de produção usa `pnpm build:static` e não sobe servidor nem banco de dados.

## Como rodar localmente

Requisitos: Node.js 20+ e pnpm 10 (versão fixada em `package.json`).

```bash
git clone https://github.com/DDMONEEY/Milly-swet.git
cd Milly-swet
pnpm install
pnpm dev:static        # http://localhost:3000
```

| Comando | O que faz |
|---|---|
| `pnpm dev:static` | Servidor de desenvolvimento Vite (mesmo modo do site publicado) |
| `pnpm build:static` | Build estático em `dist/public` (usado na Vercel) |
| `pnpm check` | Checagem de tipos com TypeScript |
| `pnpm test` | Testes (Vitest) da base de servidor |
| `pnpm format` | Formata o código com Prettier |
| `pnpm dev` / `pnpm build` / `pnpm start` | Modo full-stack da base (Express), não usado no site publicado |

## Variáveis de ambiente

**O site publicado não precisa de nenhuma.** As variáveis abaixo são lidas apenas pelo código de servidor da base full-stack (`server/_core/env.ts` e `server/_core/publicConfig.ts`), caso ele venha a ser usado:

| Variável | Para que serve |
|---|---|
| `DATABASE_URL` | Conexão com o banco de dados (Drizzle) |
| `MANUS_PROJECT_ID` | Identificador do projeto na plataforma de origem da base |
| `MANUS_JWT_SECRET` | Chave para assinar o cookie de sessão |
| `MANUS_OAUTH_API_URL` / `MANUS_OAUTH_PORTAL_URL` | Endereços do serviço de login (OAuth) |
| `MANUS_API_URL` / `MANUS_API_KEY` | Endereço e chave da API da plataforma (servidor) |
| `MANUS_API_BROWSER_KEY` | Chave pública da API usada no navegador |
| `OWNER_OPEN_ID` | Identificação do usuário dono do projeto |
| `PORT` | Porta do servidor (padrão 3000) |

## Deploy

Publicado na **Vercel** como site estático. O `vercel.json` define:

- instalação: `pnpm install --frozen-lockfile`
- build: `pnpm build:static && rm -rf dist/public/__manus__` (remove um script de depuração da base)
- saída: `dist/public`
- rewrite de SPA para `/index.html`

Mais detalhes em [`DEPLOY_VERCEL.md`](DEPLOY_VERCEL.md). Cada push na `main` atualiza o site.

## Estrutura

```
client/
  index.html            HTML inicial, título e metadados
  public/images/        Imagens ilustrativas (WebP)
  src/pages/Home.tsx    Página do site, com os textos em inglês e português
  src/index.css         Identidade visual
  src/components/ui/    Componentes de interface da base
server/, drizzle/       Base full-stack (não usada no site publicado)
DEPLOY_VERCEL.md        Passo a passo do deploy
TODO.md, plan.md        Escopo, entregas e pendências de conteúdo
```

As pendências de conteúdo (cardápio real, fotos oficiais, regras de entrega) estão em [`TODO.md`](TODO.md).

---

<div align="center">

Desenvolvido pela [**Quorix Solutions**](https://quorix.com.br).

</div>
