# Clarisa Rozenbaum – Landing Nivel Otto (Deploy Ready)

## 1) Editá estos placeholders (buscar en index.html)
- YOUR_EMAIL → tu email de formsubmit (creá en https://formsubmit.co)
- TU_CALENDLY → tu URL de Calendly
- 549XXXXXXXXXX → WhatsApp con código de país/área
- sameAs (Instagram/LinkedIn) en JSON‑LD
- Matrícula profesional (footer/texto)

## 2) Estructura
- /index.html (landing completa, SEO + JSON‑LD + chatbot UI)
- /gracias.html (post‑lead)
- /downloads/libro.pdf (mock para prueba)
- /img/* (placeholders)
- /img/press/* (logos/prensa)
- manifest.webmanifest, robots.txt, sitemap.xml

## 3) Vercel (paso a paso)
1. Subí todo este ZIP a un repo GitHub (o “Import Project” en Vercel).
2. Framework: “Other”. Build/Output: raíz del proyecto.
3. Deploy.
4. En formsubmit: configuralo para redirigir a https://tu-dominio/gracias.html

## 4) Chatbot (conectar “cerebro de Clarisa”)
- En `sendToLLM()` llamá a tu backend (Cloudflare Worker / Vercel Functions / FastAPI) que use OpenAI Assistants.
- Pasá las **instrucciones clínicas** (TCC + sexología, sin diagnósticos, derivación ante riesgo).
- Opcional: usa Chatwoot / Botpress / Tidio: pega el snippet del widget o su endpoint.

## 5) SEO rápido
- Cambiá `<title>` y `<meta description>` con ciudad/país.
- Subí `sitemap.xml` a Search Console.
- Añadí 1–2 artículos en una carpeta /blog (HTML estático).

Listo. Cualquier cosa, decime “ajustes” y lo iteramos.
