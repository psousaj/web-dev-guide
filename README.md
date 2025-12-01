# Desenvolvimento Web — Guia Completo (Semântica, Acessibilidade, SEO, Performance, Testes e QA)

Este README serve como **guia prático** para criação de sites bem estruturados, acessíveis, rápidos e otimizados para SEO.

---

# 🚀 1. PLANEJAMENTO E ESTRUTURA SEMÂNTICA

Antes de escrever código, defina a estrutura da página.

## ✔ Estrutura base recomendada

```html
<header></header>
<nav></nav>

<main>
  <h1>Título da Página</h1>

  <section>
    <h2>Seção</h2>
  </section>

  <article>
    <h2>Artigo</h2>
  </article>

  <aside></aside>
</main>

<footer></footer>
```

---

# 🚀 2. HTML5 SEMÂNTICO (EVITE DIV PRA TUDO)

## 🎯 Estrutura de página

* `<header>` — topo da página ou seção
* `<nav>` — menus e navegação
* `<main>` — conteúdo principal
* `<section>` — agrupamento de conteúdo temático
* `<article>` — conteúdo independente
* `<aside>` — conteúdo lateral / complementar
* `<footer>` — rodapé

## 🎯 Conteúdo

* `<figure>` / `<figcaption>` — imagem + legenda
* `<time>` — datas/horários
* `<mark>` — destaque no texto
* `<address>` — informações de contato
* `<blockquote>` / `<q>` — citações
* `<code>` / `<pre>` — código / texto pré-formatado
* `<details>` / `<summary>` — conteúdo recolhível

## 🎯 Formulários

* `<form>`, `<label>`, `<fieldset>`, `<legend>`, `<input>`, `<textarea>`, `<select>`, `<option>`, `<button>`

---

# 🚀 3. ACESSIBILIDADE (A11Y) E ARIA

ARIA (**Accessible Rich Internet Applications**) fornece semântica adicional para tecnologias assistivas.

## ✔ Atributos ARIA mais importantes

### aria-label

```html
<button aria-label="Abrir menu">
  <svg aria-hidden="true">...</svg>
</button>
```

### aria-labelledby

```html
<h2 id="t">Configurações</h2>
<button aria-labelledby="t"></button>
```

### aria-describedby

```html
<input aria-describedby="help">
<p id="help">Digite seu email.</p>
```

### aria-hidden

```html
<span aria-hidden="true">*</span>
```

### aria-live

```html
<div aria-live="polite" class="sr-only" id="status"></div>
```

### aria-expanded

```html
<button aria-expanded="false">Menu</button>
```

### aria-current

```html
<a aria-current="page">Página atual</a>
```

---

# 🚀 4. ESTILIZAÇÃO (CSS/Tailwind)

* Use `focus:` e `focus-visible:` para foco acessível
* Evite remover outline
* Evite layouts totalmente absolutos
* Use grid/flex de maneira semântica

```html
<button class="px-4 py-2 rounded-lg bg-indigo-600 text-white hover:bg-indigo-700 focus:ring-2">
  Comprar
</button>
```

---

# 🚀 5. PERFORMANCE (IMAGENS, MINIFICAÇÃO, CACHE, PRELOAD)

## Imagens Otimizadas

```html
<picture>
  <source srcset="img.avif" type="image/avif">
  <source srcset="img.webp" type="image/webp">
  <img src="img.jpg" alt="Descrição da imagem" loading="lazy">
</picture>
```

## Preload (Fonts, JS, CSS, Images)

```html
<link rel="preload" href="/fonts/myfont.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/css/main.css" as="style">
<link rel="preload" href="/js/main.js" as="script">
<link rel="preload" href="/img/hero.jpg" as="image">
```

## Minificação

* Minifique HTML, CSS, JS com ferramentas como **esbuild**, **terser**, **cssnano**, **html-minifier**

## Habilitar Cache

Exemplo de headers:

```
Cache-Control: public, max-age=31536000
ETag: "hash-do-arquivo"
```

---

# 🚀 6. SEO TÉCNICO

## Robots e Sitemap

```html
<meta name="robots" content="index, follow">
<link rel="sitemap" type="application/xml" title="Sitemap" href="/sitemap.xml">
```

## Canonical

```html
<link rel="canonical" href="https://meusite.com/produtos/cadeira-x">
```

## JSON-LD Schema

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Cadeira X",
  "image": "https://meusite.com/img/cadeira-x.jpg",
  "description": "Cadeira confortável",
  "brand": {
    "@type": "Brand",
    "name": "Marca Y"
  }
}
</script>
```

## Outras práticas SEO

* `<title>` e `<meta name="description">` exclusivos por página
* Headings estruturados corretamente
* Links com texto claro
* Estrutura de navegação limpa

---

# 🚀 7. TESTES

## Acessibilidade

* Lighthouse
* axe DevTools
* Screen readers (NVDA, VoiceOver)

## SEO

* Google Lighthouse
* PageSpeed Insights

## Performance

* WebPageTest
* GTMetrix
* Core Web Vitals

---

# 🚀 8. REVISÃO DE QUALIDADE (QA)

Checklist de QA antes do deploy:

* Navegação via teclado funcional
* Labels conectados a inputs
* Headings na ordem correta
* Contraste mínimo de 4.5:1
* Imagens essenciais têm `alt`
* Ícones com `sr-only`
* Zoom 200% sem quebrar layout
* Todos links e botões funcionam
* Layout responsivo

---

# 🚀 9. DEPLOY + OBSERVABILIDADE

* Use **CDN** para assets
* Ative **compressão** (gzip, br)
* Monitore erros JS (Sentry, LogRocket)
* Acompanhe **Core Web Vitals**
* Configure logging e alertas

---

# 🚀 10. MANUTENÇÃO CONTÍNUA

* Atualize bibliotecas regularmente
* Monitore SEO e acessibilidade
* Revise performance e Core Web Vitals
* Teste novas versões em staging antes do deploy
* Mantenha CI/CD atualizado e testes automatizados
