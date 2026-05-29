# Busca de Produtos em Catálogos PDF

App para identificar produtos em catálogos PDF usando IA (Claude).

## Deploy no Vercel (gratuito)

### Pré-requisitos
- Conta gratuita no [Vercel](https://vercel.com)
- Conta na [Anthropic](https://console.anthropic.com) para obter a API Key
- [Git](https://git-scm.com) instalado

### Passo a passo

**1. Suba o projeto no GitHub**
```bash
git init
git add .
git commit -m "primeiro commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/catalog-search.git
git push -u origin main
```

**2. Importe no Vercel**
- Acesse [vercel.com/new](https://vercel.com/new)
- Clique em "Import" no seu repositório
- Clique em "Deploy" (sem alterar nada)

**3. Configure a variável de ambiente**
- No painel do projeto no Vercel, vá em **Settings → Environment Variables**
- Adicione:
  - **Name:** `ANTHROPIC_API_KEY`
  - **Value:** sua chave da Anthropic (começa com `sk-ant-...`)
- Clique em **Save**

**4. Faça um novo deploy**
- Vá em **Deployments → Redeploy** (para aplicar a variável)

Pronto! Seu app estará disponível em `https://SEU-PROJETO.vercel.app`

## Onde obter a API Key da Anthropic
1. Acesse [console.anthropic.com](https://console.anthropic.com)
2. Vá em **API Keys → Create Key**
3. Copie a chave gerada

## Estrutura do projeto
```
catalog-search/
├── api/
│   └── search.js      # Backend (proxy para a API da Anthropic)
├── public/
│   └── index.html     # Frontend
├── vercel.json        # Configuração do Vercel
└── package.json
```
