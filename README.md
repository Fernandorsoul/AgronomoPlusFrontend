# AgronomoPlus Frontend

Interface web de gestão rural desenvolvida com React, TypeScript e Vite. O painel reúne telas de cadastro de pessoas, propriedades e plantios, além de áreas para análise de solo, finanças, estoque, animais e vendas.

## Executar localmente

Use Node.js 22 ou 24 com npm. Na raiz do projeto, execute:

```sh
npm ci
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000). O painel inicial permite explorar a interface. As telas que consultam a API, como pessoas, propriedades e plantios, precisam de um backend compatível para carregar e gravar dados. Este repositório contém o frontend.

## Conectar a API

Crie um arquivo `.env.local` com base no [exemplo](.env.example) e ajuste a URL se necessário:

```dotenv
VITE_API_BASE_URL=http://localhost:5299/api
```

Inclua o prefixo `/api` na URL quando ele fizer parte das rotas do servidor. Se frontend e backend estiverem em origens diferentes, configure o CORS do backend para aceitar a origem do frontend. Reinicie o Vite após mudar a configuração. O valor de `VITE_API_BASE_URL` é público no código gerado.

## Gerar o build

```sh
npm run build
```

O Vite grava os arquivos estáticos na pasta `build/`.
