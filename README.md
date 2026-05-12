# Alcance Mídias — Landing Page

Site de captação de leads para produtores de eventos musicais.

## Estrutura

```
alcance-midias-lp/
├── index.html          → Landing page principal
├── obrigado.html       → Página de obrigado pós-cadastro
├── vercel.json         → Configuração de rotas do Vercel
├── apps_script_leads.js → Código para colar no Google Apps Script
└── README.md
```

---

## ⚙️ Configuração antes de subir

### 1. Seu número do WhatsApp
Nos dois arquivos abaixo, substitua `5561999999999` pelo seu número real:
- `index.html` → procura por `WHATSAPP_NUM`
- `obrigado.html` → procura por `5561999999999` no botão

Formato: `55` + DDD + número, sem espaços ou traços.
Exemplo: `5561998765432`

### 2. URL do Google Apps Script
Em `index.html`, substitua o valor de `APPS_SCRIPT_URL`:
```js
const APPS_SCRIPT_URL = 'COLE_AQUI_A_URL_DO_SEU_APPS_SCRIPT';
```
Veja instruções para obter essa URL mais abaixo.

---

## 🚀 Deploy — GitHub + Vercel

### Passo 1 — Criar repositório no GitHub
1. Acesse [github.com](https://github.com) e clique em **New repository**
2. Nome sugerido: `alcance-midias-lp`
3. Deixa **Public** ou **Private** (os dois funcionam no Vercel)
4. Clica em **Create repository**

### Passo 2 — Subir os arquivos
Se tiver Git instalado no computador:
```bash
git init
git add .
git commit -m "primeiro deploy"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/alcance-midias-lp.git
git push -u origin main
```

Ou pela interface do GitHub:
1. Clica em **uploading an existing file**
2. Arrasta todos os arquivos da pasta
3. Clica em **Commit changes**

### Passo 3 — Conectar ao Vercel
1. Acesse [vercel.com](https://vercel.com) e faça login com sua conta GitHub
2. Clica em **Add New → Project**
3. Seleciona o repositório `alcance-midias-lp`
4. Clica em **Deploy** — não precisa mudar nenhuma configuração
5. Em ~30 segundos seu site está no ar com URL automática

### Passo 4 — Domínio personalizado (opcional)
No painel do Vercel → Settings → Domains → adiciona seu domínio.

---

## 📊 Integração com Google Sheets

### Criar a planilha
1. Cria uma planilha em [sheets.google.com](https://sheets.google.com)
2. Linha 1 com os cabeçalhos: `Data | Nome | WhatsApp | Evento | Tipo`

### Criar o Apps Script
1. Na planilha: **Extensões → Apps Script**
2. Apaga o código existente
3. Cola o conteúdo do arquivo `apps_script_leads.js`
4. Salva (Ctrl+S)

### Publicar como Web App
1. Clica em **Implantar → Nova implantação**
2. Tipo: **App da Web**
3. Executar como: **Eu**
4. Quem pode acessar: **Qualquer pessoa**
5. Clica em **Implantar**
6. Copia a URL gerada e cola em `index.html` no campo `APPS_SCRIPT_URL`

---

## ✅ Checklist final antes de publicar

- [ ] Número do WhatsApp atualizado em `index.html`
- [ ] Número do WhatsApp atualizado em `obrigado.html`
- [ ] URL do Apps Script colada em `index.html`
- [ ] Planilha do Sheets criada com cabeçalhos corretos
- [ ] Deploy feito no Vercel
- [ ] Testou o formulário e verificou se o lead aparece na planilha
