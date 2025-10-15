# SUPERA — Landing de Riscos Psicossociais (Demo)

Landing estática e **funcional** (HTML + JS puro) para captação de leads do programa **SUPERA** (GRO/NR‑1).

## ✨ Recursos
- Formulário com **validação de e‑mail corporativo** e **consentimento LGPD**
- **Painel de Leads** (localStorage) + **Exportar CSV**
- **Configuração de Webhook** (Zapier/Make/HubSpot/RD Station/Airtable)
- 100% **estático** (deploy fácil na Vercel/Netlify/GitHub Pages)

## 📁 Estrutura
```
supera-landing/
├─ index.html   # página completa (UI + JS + integração)
└─ README.md    # este guia
```

## 🚀 Deploy (Vercel)
1. Crie um repositório no GitHub: `supera-landing`
2. Adicione `index.html` e `README.md`
3. Acesse https://vercel.com/new → importe o repositório → **Deploy**

A Vercel detecta como site **estático** automaticamente.

## 🌐 Domínio & SEO
- Em **Settings → Domains**, adicione `supera.seudominio.com.br`
- Opcional: adicione metatags e favicon no `<head>` do `index.html`

## 🔗 Integração (Webhook)
- Clique em **Config** no canto inferior direito da página e cole a URL do seu webhook (ex.: Zapier/Make).
- A cada envio de formulário, disparamos um `POST` com `Content-Type: application/json`:
```json
{
  "nome": "Fulano",
  "email": "fulano@empresa.com",
  "empresa": "Empresa X",
  "colaboradores": "51–200",
  "interesse": "Diagnóstico (GRO/NR-1)",
  "consent": true,
  "createdAt": "2025-10-15T12:00:00.000Z"
}
```

> **Observação:** Como é um projeto estático, a URL de webhook é armazenada no `localStorage` do navegador, definida pelo próprio usuário no botão **Config**.

## 🛡️ LGPD
- O formulário exige **consentimento** explícito para contato.
- Os dados ficam em **localStorage** até você integrar um webhook. Se usar um backend próprio, implemente **retenção**, **direito de exclusão** e **política de privacidade**.

## 🧪 Testes rápidos
- **Leads Demo**: preenche a lista com exemplos para você ver o painel em ação.
- **Exportar CSV**: baixa a planilha com os leads.
- **Limpar**: apaga os leads armazenados localmente.

## 🛠️ Customização
- Copys e seções podem ser adaptados no `index.html` (procure os títulos e textos).
- Para uma versão em **React/Next.js** (com componentes, SSR/ISR, analytics), abra uma issue ou solicite a conversão.

---

Feito com 🤝 para acelerar a implantação do SUPERA.
