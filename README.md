# Pao Studio

[工作室官网](https://www.paopao.studio/) 展示 AI 与 Cardano 项目、文章、Pao Pool 委托说明和治理信息。Bubble Studio 是早期名称。

- [项目目录](src/lib/works.ts) 是首页与[项目页](src/app/[locale]/projects/page.tsx)共用的数据源。多语言文案见 [messages](messages/)。
- [治理应用 1.0](docs/prds/v1.0.md) 是早期独立应用的需求记录。官网当前页面以[路由](src/app/[locale]/)为准。

## Development

Use Node.js 22 and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). Run `pnpm build` to check the production build.
