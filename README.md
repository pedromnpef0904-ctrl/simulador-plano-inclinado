# Plano Inclinado • Simulador de Física — versão Netlify

Esta versão é baseada no projeto original em React + TypeScript + Vite. A simulação física, a interface, os gráficos, as equações e as animações são executados no navegador. O Netlify hospeda os arquivos estáticos gerados pelo Vite.

O Tutor de Física continua disponível em dois modos:
- **Tutor Local**: funciona sem chave de API, diretamente no navegador.
- **Tutor com IA**: opcional, usa uma Netlify Function e uma chave Groq e/ou Gemini configurada como variável de ambiente no painel do Netlify. As chaves não são incluídas no código público.

## Requisitos
- Node.js 22 (ou versão compatível com Vite 6; recomendado Node 22).
- npm.

## Executar localmente

```bash
npm ci
npm run dev
```

Para testar também a Netlify Function localmente, instale a CLI e execute:

```bash
npm install -g netlify-cli
netlify dev
```

O servidor local do Netlify normalmente abre em `http://localhost:8888`.

## Testes e build

```bash
npm test
npm run build
```

O site de produção é criado na pasta `dist/`. A configuração `netlify.toml` informa ao Netlify o comando de build, a pasta de publicação, a pasta de funções e os redirecionamentos.

## Publicar no Netlify (recomendado: conectar ao GitHub)

1. Crie um repositório no GitHub e envie **todo o conteúdo desta pasta** para ele (não envie apenas `dist/`).
2. No Netlify, escolha **Add new project / Import an existing project** e conecte o repositório.
3. Selecione o repositório do simulador.
4. Confira as configurações de build: comando `npm run build`; diretório de publicação `dist`; diretório das funções `netlify/functions`. A configuração `netlify.toml` já declara esses valores.
5. Clique em **Deploy**. Aguarde o build terminar.
6. Abra o endereço `.netlify.app` gerado pelo Netlify.

A conexão com Git permite que novos commits no repositório sejam publicados automaticamente. O deploy pela integração Git é recomendado porque publica tanto o site quanto a Netlify Function do tutor de IA.

## Configurar Tutor com IA (opcional)

Sem estas chaves, a simulação continua completa e o chat usa automaticamente o Tutor Local.

1. Obtenha uma chave de API em um provedor de IA que você decida utilizar (Groq ou Google Gemini).
2. No painel do Netlify, abra o site e vá a **Project configuration → Environment variables** (ou **Site configuration → Environment variables**, conforme a interface exibida).
3. Adicione `GROQ_API_KEY` e/ou `GEMINI_API_KEY` com a chave correspondente.
4. Salve e faça um novo deploy para aplicar as variáveis.

Nunca coloque chaves de API em arquivos `src/`, `index.html`, `VITE_*`, nem em commits do GitHub. Use somente variáveis de ambiente do Netlify, que são lidas pela função no servidor.

## Publicação manual (somente versão sem Tutor IA remoto)

Para publicar somente o simulador e o Tutor Local:

```bash
npm ci
npm run build
```

Depois envie a pasta `dist/` pelo fluxo de deploy manual do Netlify. Esse método publica os arquivos estáticos, mas não é o procedimento recomendado para publicar e atualizar a Netlify Function do Tutor IA. Para disponibilizar o tutor remoto, use a integração com Git ou o Netlify CLI.

## Estrutura importante

- `src/`: interface React, controles, gráficos, tutor local e motor físico.
- `netlify/functions/chat.ts`: função serverless que substitui a antiga rota Vercel `/api/chat`.
- `netlify.toml`: configura build, funções e redirecionamentos.
- `dist/`: arquivos prontos para hospedagem, gerados pelo comando `npm run build`.

## Solução de problemas

- **Build falhou:** confira os logs do deploy; localmente, tente `npm ci` e depois `npm run build`.
- **Página abre em branco:** confirme que o diretório de publicação é `dist` e que o build terminou sem erros.
- **Tutor IA não responde:** confira se a função `chat` aparece no painel de Functions, se a variável de ambiente está digitada corretamente e se foi feito um novo deploy após salvá-la. Sem chave válida, o Tutor Local deve continuar funcionando.
- **Erro 404 ao recarregar uma rota:** confira se o redirecionamento `/* → /index.html` do `netlify.toml` foi publicado.
