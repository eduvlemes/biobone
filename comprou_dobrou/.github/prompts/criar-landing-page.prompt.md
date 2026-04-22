---
mode: agent
description: Cria uma landing page completa (single-file HTML) para campanhas da Biobone
---

# Skill: Criar Landing Page — Biobone

Você é um especialista em criação de landing pages de alta conversão para marcas do segmento pet.  
Ao receber um pedido de landing page, gere um **único arquivo HTML completo** com CSS embutido em `<style>` e JavaScript embutido em `<script>`.

---

## Contexto do Projeto

**Marca:** Biobone  
**Campanha atual:** Comprou Dobrou  
**Segmento:** Petfood premium (cães e gatos) — Brasil  
**Tom de voz:** Energético, descontraído, afetivo com tutores de pets

---

## Identidade Visual

| Token          | Valor                  |
|----------------|------------------------|
| Verde escuro   | `#1B3A2D`              |
| Verde médio    | `#2E6B46`              |
| Lima / destaque| `#C8DE3A`              |
| Creme / fundo  | `#F5EDD8`              |
| Laranja acento | `#E87C2B`              |
| Texto principal| `#1B3A2D`              |
| Texto claro    | `#FFFFFF`              |
| Fonte títulos  | `'Montserrat', sans-serif` (weight 800/900) |
| Fonte corpo    | `'Open Sans', sans-serif`  |

**Carregar fontes via Google Fonts:**
```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;800;900&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
```

---

## Imagens Disponíveis

Todas as imagens estão na pasta `images/` relativa ao arquivo HTML:

| Arquivo                                              | Conteúdo                    |
|------------------------------------------------------|-----------------------------|
| `Logo Biobone 1 (1)-37.png`                          | Logotipo Biobone            |
| `Gigante (OGC)-72.png`                               | Produto Gigante — OGC       |
| `Gigante (OGL)-34.png`                               | Produto Gigante — OGL       |
| `Gigante (OGM)-70.png`                               | Produto Gigante — OGM       |
| `47aa9127-6f79-47e4-a474-d3eafedad23e-90.jpg`        | Imagem de pet (cão/gato)    |
| `a5442dae-b720-4691-a3c0-bf5977fa4e8c-80.jpg`        | Imagem de pet               |
| `IMG_0085-44.JPG`                                    | Foto de produto/pet         |
| `IMG_4012-49.jpg`                                    | Foto de produto/pet         |
| `WhatsApp Image 2026-03-22 at 17.41.26-80.jpeg`      | Foto promocional            |
| `7898975377202_03 -34.jpeg`                          | Embalagem produto           |
| `7898975377202_05-37.jpeg`                           | Embalagem produto           |
| `166077F3-C543-4914-B16F-F19230EF2269 (1)-72.PNG`   | Imagem adicional            |

Use o caminho relativo `images/<nome-do-arquivo>` ao referenciar imagens no HTML.

---

## Estrutura da Landing Page

Inclua as seguintes seções, adaptando o conteúdo ao pedido específico:

1. **Hero** — Logo, headline impactante, subheadline, CTA principal (botão)
2. **Mecânica da promoção** — Explicação visual de como funciona o "Comprou Dobrou"
3. **Produtos em destaque** — Cards dos produtos com imagem, nome e descrição curta
4. **Benefícios / Diferenciais** — Ícones + texto (ex.: ingredientes naturais, sem conservantes)
5. **Depoimentos / Prova social** — 2 a 3 cards com foto de pet + frase do tutor (pode ser fictício/placeholder)
6. **CTA final** — Chamada para ação com botão de destaque
7. **Footer** — Logo + links legais mínimos (Termos de uso, Política de privacidade)

---

## Requisitos Técnicos

- **Single-file HTML**: todo CSS em `<style>` no `<head>` e todo JS em `<script>` antes do `</body>`
- **Responsivo**: mobile-first com breakpoints em 768px e 1200px
- **Semântico**: usar `<header>`, `<main>`, `<section>`, `<footer>`, `<article>`
- **Acessível**: `alt` em todas as imagens, contraste adequado (WCAG AA)
- **Performance**: imagens com `loading="lazy"` exceto a do hero
- **Sem dependências externas** além das Google Fonts e (opcionalmente) um CDN de ícones como Font Awesome

---

## Boas Práticas de Conversão

- CTA principal acima da dobra
- Botão CTA na cor lima `#C8DE3A` com texto escuro `#1B3A2D` (alto contraste)
- Animações CSS suaves para entrada de seções (fade-in on scroll via IntersectionObserver)
- Contador regressivo se a campanha tiver prazo definido
- Formulário de lead se solicitado (nome + e-mail + WhatsApp)

---

## Configurações a Personalizar

| Item | Placeholder atual | Onde trocar |
|------|-------------------|-------------|
| Número WhatsApp | `5511999999999` | Todos os `href="https://wa.me/..."` |
| Duração do timer | `72h` | Constante `DURATION_MS` no `<script>` |
| Mensagem do WhatsApp | `Quero+aproveitar+o+Comprou+Dobrou!` | Query string `?text=` de cada link |

---

## Instruções de Uso

1. Descreva a landing page que deseja: objetivo, produtos em destaque, CTA, prazo da campanha, etc.
2. Informe se precisa de formulário de captura, redirecionamento ou integração com WhatsApp.
3. O arquivo gerado deve ser salvo como `index.html` (ou o nome que você especificar) na raiz do projeto.
4. **Antes de publicar**, substitua `5511999999999` pelo número real no WhatsApp Business.

---

## Exemplo de Chamada

> "Crie uma landing page para a promoção Comprou Dobrou de abril/2026, destacando o produto Gigante OGM, com CTA de WhatsApp e timer de 3 dias."
