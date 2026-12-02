# 📋 Plano do projeto: assistente q

_Gerado em 02/12/2026, 05:57:53 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 43 |
| Linhas | 82.634 |
| Telas/páginas | 20 |
| Rotas do backend | 0 |
| Chamadas do app | 48 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 0 |

**Linguagens:** Imagem (18), JavaScript (11), HTML (4), Imagem SVG (4), Outros (3), CSS (1), Ícone (1), JSON (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 1 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 47 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 📝 Criar um README.md explicando como rodar
4. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `index.html`

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `/` | assets/index-C4zU3f5W.js |
| `/jurisprudencia` | assets/index-C4zU3f5W.js |
| `/playground` | assets/index-C4zU3f5W.js |
| `/token` | assets/index-C4zU3f5W.js |
| `/comparador` | assets/index-C4zU3f5W.js |
| `/auditoria` | assets/index-C4zU3f5W.js |
| `/consulta` | assets/index-C4zU3f5W.js |
| `/painel` | assets/index-C4zU3f5W.js |
| `/corporativo` | assets/index-C4zU3f5W.js |
| `/pdpj` | assets/index-C4zU3f5W.js |
| `/tramitacao` | assets/index-C4zU3f5W.js |
| `/filtrador` | assets/index-C4zU3f5W.js |
| `/previdenciario` | assets/index-C4zU3f5W.js |
| `/robo-djen` | assets/index-C4zU3f5W.js |
| `/codigo` | assets/index-C4zU3f5W.js |
| `/comunicacoes` | assets/index-C4zU3f5W.js |
| `/configuracoes` | assets/index-C4zU3f5W.js |
| `auditoria.html` | auditoria.html |
| `hub.html` | hub.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
_Nenhum encontrado._

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/chat/completions` | assets/index-C4zU3f5W.js |
| POST | `/api/code/run` | assets/index-C4zU3f5W.js |
| POST | `/api/tts` | assets/index-C4zU3f5W.js |
| POST | `/api/voice-chat` | assets/index-C4zU3f5W.js |
| POST | `/api/doc-templates/upload-docx` | assets/index-C4zU3f5W.js |
| POST | `/api/export/word-with-template` | assets/index-C4zU3f5W.js |
| POST | `/api/jurisprudencia/buscar` | assets/index-C4zU3f5W.js |
| POST | `/api/code-assistant` | assets/index-C4zU3f5W.js |
| POST | `/api/upload/transcribe` | assets/index-C4zU3f5W.js |
| POST | `/api/ai/process` | assets/index-C4zU3f5W.js |
| POST | `/api/ai/refine` | assets/index-C4zU3f5W.js |
| POST | `/api/git-push` | assets/index-C4zU3f5W.js |
| GET | `/api/jwt/status` | assets/index-C4zU3f5W.js |
| POST | `/api/jwt/generate` | assets/index-C4zU3f5W.js |
| POST | `/api/datajud/consulta` | assets/index-C4zU3f5W.js |
| POST | `/api/datajud/consulta-oab` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/advogado/cpf/${R}` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/advogado/oab/${d}/${R}` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/magistrados/${w}` | assets/index-C4zU3f5W.js |
| GET | `/api/pdpj/status` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/test-connection` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/comunicacoes` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/representados` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/habilitacao` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/pessoa` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/test` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/clientes?page=${d}&per_page=20` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/clientes/${h.id}` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/usuarios` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/config` | assets/index-C4zU3f5W.js |
| POST | `/api/djen/gerar-token` | assets/index-C4zU3f5W.js |
| GET | `/api/pesquisa/oab?${A}` | assets/index-C4zU3f5W.js |
| GET | `/api/pesquisa/processo?${A}` | assets/index-C4zU3f5W.js |
| POST | `/api/upload/extract-text` | assets/index-C4zU3f5W.js |
| POST | `/api/cnj/comunicacoes` | assets/index-C4zU3f5W.js |
| POST | `/api/settings/test-ai-key` | assets/index-C4zU3f5W.js |
| GET | `/api/snippets` | assets/index-C4zU3f5W.js |
| GET | `/api/custom-actions` | assets/index-C4zU3f5W.js |
| GET | `/api/ementas` | assets/index-C4zU3f5W.js |
| GET | `/api/ai-history` | assets/index-C4zU3f5W.js |
| GET | `/api/prompt-templates` | assets/index-C4zU3f5W.js |
| GET | `/api/doc-templates` | assets/index-C4zU3f5W.js |
| GET | `/api/processos` | assets/index-C4zU3f5W.js |
| GET | `/api/settings/tramitacao_token` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/notas` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/publicacoes` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/clientes` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/publicacoes` | assets/index-C4zU3f5W.js |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| POST | `/api/code/run` | assets/index-C4zU3f5W.js |
| POST | `/api/tts` | assets/index-C4zU3f5W.js |
| POST | `/api/voice-chat` | assets/index-C4zU3f5W.js |
| POST | `/api/doc-templates/upload-docx` | assets/index-C4zU3f5W.js |
| POST | `/api/export/word-with-template` | assets/index-C4zU3f5W.js |
| POST | `/api/jurisprudencia/buscar` | assets/index-C4zU3f5W.js |
| POST | `/api/code-assistant` | assets/index-C4zU3f5W.js |
| POST | `/api/upload/transcribe` | assets/index-C4zU3f5W.js |
| POST | `/api/ai/process` | assets/index-C4zU3f5W.js |
| POST | `/api/ai/refine` | assets/index-C4zU3f5W.js |
| POST | `/api/git-push` | assets/index-C4zU3f5W.js |
| GET | `/api/jwt/status` | assets/index-C4zU3f5W.js |
| POST | `/api/jwt/generate` | assets/index-C4zU3f5W.js |
| POST | `/api/datajud/consulta` | assets/index-C4zU3f5W.js |
| POST | `/api/datajud/consulta-oab` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/advogado/cpf/${R}` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/advogado/oab/${d}/${R}` | assets/index-C4zU3f5W.js |
| GET | `/api/corporativo/magistrados/${w}` | assets/index-C4zU3f5W.js |
| GET | `/api/pdpj/status` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/test-connection` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/comunicacoes` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/representados` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/habilitacao` | assets/index-C4zU3f5W.js |
| POST | `/api/pdpj/pessoa` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/test` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/clientes` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/clientes/${h.id}` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/usuarios` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/config` | assets/index-C4zU3f5W.js |
| POST | `/api/djen/gerar-token` | assets/index-C4zU3f5W.js |
| GET | `/api/pesquisa/oab` | assets/index-C4zU3f5W.js |
| GET | `/api/pesquisa/processo` | assets/index-C4zU3f5W.js |
| POST | `/api/upload/extract-text` | assets/index-C4zU3f5W.js |
| POST | `/api/cnj/comunicacoes` | assets/index-C4zU3f5W.js |
| POST | `/api/settings/test-ai-key` | assets/index-C4zU3f5W.js |
| GET | `/api/snippets` | assets/index-C4zU3f5W.js |
| GET | `/api/custom-actions` | assets/index-C4zU3f5W.js |
| GET | `/api/ementas` | assets/index-C4zU3f5W.js |
| GET | `/api/ai-history` | assets/index-C4zU3f5W.js |
| GET | `/api/prompt-templates` | assets/index-C4zU3f5W.js |
| GET | `/api/doc-templates` | assets/index-C4zU3f5W.js |
| GET | `/api/processos` | assets/index-C4zU3f5W.js |
| GET | `/api/settings/tramitacao_token` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/notas` | assets/index-C4zU3f5W.js |
| GET | `/api/tramitacao/publicacoes` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/clientes` | assets/index-C4zU3f5W.js |
| GET | `/api/djen/publicacoes` | assets/index-C4zU3f5W.js |

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
_Nenhuma._

## 🤖 IA usada
- api.groq.com
- openrouter.ai
- api.anthropic.com
- api.openai.com
- generativelanguage.googleapis.com
- console.groq.com
- platform.openai.com
- api.openrouter.ai

## 🌐 Serviços de fora que ele acessa
- aistudio.google.com
- api.anthropic.com
- api.groq.com
- api.openai.com
- api.openrouter.ai
- api.perplexity.ai
- api.together.xyz
- api.x.ai
- cdnjs.cloudflare.com
- comunicaapi.pje.jus.br
- console.groq.com
- datajud-wiki.cnj.jus.br
- elevenlabs.io
- generativelanguage.googleapis.com
- goo.gl
- huggingface.co
- ns.adobe.com
- openrouter.ai
- perplexity.ai
- planilha.tramitacaointeligente.com.br
- platform.openai.com
- prosemirror.net
- purl.oclc.org
- radix-ui.com
- stuk.github.io
- together.ai
- unpkg.com
- virtserver.swaggerhub.com
- www.apache.org
- www.perplexity.ai
- www.xfa.org

## 🧹 Arquivos com coisa da Replit
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
4. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 assets/
│  ├─ _commonjs-dynamic-modules-TDtrdbi3.js
│  ├─ index-BgWec8kM.js
│  ├─ index-C4zU3f5W.js
│  ├─ index-DyR0HLhG.css
│  ├─ mammoth.browser-CKl07MBh.js
│  ├─ pdf-gh-BrLFn.js
│  ├─ pdf.worker-BgryrOlp.mjs
│  ├─ tiptap-C0-As83Z.js
│  ├─ ui-oIe3ZHB5.js
│  └─ vendor-B26YdgYl.js
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ _redirects
├─ 404.html
├─ auditoria.html
├─ favicon.ico
├─ favicon.svg
├─ hub.html
├─ hub.webmanifest
├─ icon-192.png
├─ icon-512.png
├─ icon.svg
├─ index.html
├─ manifest.json
├─ manifest.webmanifest
├─ opengraph.jpg
├─ service-worker.js
└─ sw.js
```
