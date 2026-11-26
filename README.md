# Infinity Craft — Portal + Infinity AI

Site da comunidade Bedrock com identidade visual baseada no logo e nos recursos do pacote `Infinity_Craft_v4_1.mcaddon`.

## 1. Publicar no GitHub Pages (somente celular também funciona)

1. Crie um repositório público no GitHub, por exemplo `infinity-craft-site`.
2. Envie `index.html` e `logo.png` para a **raiz** do repositório. Não é preciso enviar a pasta `cloudflare-worker` para o site funcionar.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/(root)` e salve.
4. O endereço será similar a `https://seuusuario.github.io/infinity-craft-site/`.
5. Para editar informações do servidor, edite `index.html` e as variáveis/dados no início da seção `<script>`.

## 2. Infinity AI — modo de demonstração local

Por padrão, o `workerUrl` no `index.html` é vazio. O chatbot **funciona sem backend**, respondendo perguntas frequentes a partir de um banco de respostas. **Isso não é IA generativa**, e suas respostas não refletem dados ao vivo.

## 3. Infinity AI — conectar IA generativa de verdade (opcional)

A API do modelo de IA não deve ser chamada com chaves do navegador público. Para ativar:

1. No Cloudflare Dashboard, vá a **Workers & Pages > Create > Worker** e crie um Worker, por exemplo `infinity-ai`.
2. Abra o editor do Worker e substitua o código pelo conteúdo de `cloudflare-worker/worker.js`.
3. Em **Settings > Bindings**, adicione **Workers AI**, com o nome exato `AI`.
4. Em **Settings > Variables and Secrets**, adicione a variável de texto `SITE_ORIGIN` com a ORIGEM do GitHub Pages: `https://seuusuario.github.io` (sem `/infinity-craft-site`, sem barra final). Não inclua tokens neste campo.
5. Faça o deploy do Worker e copie a URL do tipo `https://infinity-ai.seuusuario.workers.dev`.
6. No arquivo `index.html`, altere `workerUrl: ""` para essa URL e envie a alteração ao GitHub.
7. Quando conectado, o site usa o modelo Cloudflare `@cf/meta/llama-3.2-3b-instruct`; se a IA falhar, oferece respostas locais.

Workers AI possui uma franquia diária gratuita e limites de uso; confira o painel Cloudflare antes de disponibilizar para muita gente. Para uma implantação pública, ative proteção contra abusos/rate limiting pelo Cloudflare e revise as informações no prompt.

## Comandos e dados

Os comandos listados vêm do texto de implantação do add-on v4.1; eles **podem não estar ativos** em versões antigas do servidor. Não foram incluídos IP, porta, preços, regras específicas ou eventos com datas porque esses dados não foram fornecidos. O Discord já informado foi configurado como `https://discord.gg/JUx36hhDpB`.

## Arquivos

- `index.html`: site completo, CSS e JavaScript incluídos no mesmo arquivo.
- `logo.png`: marca extraída do resource pack original do Infinity Craft.
- `cloudflare-worker/worker.js`: backend opcional para IA generativa.

Não é necessário banco de dados para a primeira versão. O site não coleta contas nem senhas dos usuários. O histórico do chat fica apenas em memória durante a navegação e não é persistido pelo próprio site; se usar o Worker, as mensagens serão enviadas ao provedor de IA para gerar respostas.
