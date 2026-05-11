# TASK_HERO.md

Create a single `index.html` file containing only the Hero section for the AssinaJá website.

## Page objective

The Hero must sell the idea of a digital certificate platform that is fast, secure and legally valid.

The page must feel premium, trustworthy and modern.

## Main Hero copy

Headline:

`Certificado digital online, rápido, seguro e com validade jurídica.`

Subtitle:

`A AssinaJá simplifica a emissão e assinatura digital para pessoas e empresas, com segurança, praticidade e suporte humano em todo o processo.`

Primary CTA:

`Emitir meu certificado`

Secondary CTA:

`Falar com especialista`

Trust badges:

- `Válido em todo o Brasil`
- `Assinatura com validade jurídica`
- `Ambiente seguro`
- `Suporte humano`

## Hero structure

The Hero must include:

### 1. Header / Navbar

- Logo horizontal on the left using `/assets/logo-horizontal.png`.
- Navigation links:
  - Como funciona
  - Segurança
  - Certificados
  - Suporte
- Main button:
  - Emitir certificado
- Header should be clean, premium and slightly sticky or fixed.
- Use a subtle blur/glass effect if it improves the design.

### 2. Left content

Include:

- Small trust eyebrow, for example:
  `Assinatura digital segura e válida`
- Main headline
- Subtitle
- Two CTA buttons
- Trust indicators below the buttons

The text must be clear, strong and commercial.

### 3. Right visual composition

Create the visual using HTML/CSS, not as one static full image.

The right side should include:

- A premium digital certificate card
- A signed document card
- A fake QR Code visual
- A legal validity seal
- A shield/security icon
- Floating badges:
  - ICP-Brasil
  - Assinado digitalmente
  - Validação segura
  - Pronto em minutos

Use `/assets/icon-app.png` only as a small decorative brand element, not as the main visual.

### 4. Background

Use:

- white or very light gray background
- subtle blue gradient
- subtle gold glow
- thin grid or radial pattern if tasteful
- soft shadows
- elegant borders

Do not overload the page.

## Animation requirements

Use GSAP for premium animations.

Animate:

- navbar fade/down entrance
- headline fade-up with stagger
- subtitle fade-up
- CTA buttons fade-up
- trust badges fade-up
- right-side cards entering with soft movement
- floating badges with subtle looping movement
- soft parallax on the right visual

Animations must be smooth and elegant.

Avoid:

- chaotic movement
- excessive bouncing
- fast animations
- neon effects
- too many animated objects

## Responsiveness

Desktop:

- Hero split layout.
- Text on the left.
- visual composition on the right.

Notebook:

- Keep the same layout, but reduce sizes slightly.

Tablet:

- Allow the visual to move below or become more compact.

Mobile:

- Center the content.
- Stack buttons if needed.
- Place the visual below the text.
- Hide or simplify navbar links.
- No horizontal overflow.
- Logo must remain readable.
- Cards must not break or be cut off.

## Technical requirements

Use these CDN libraries:

- Tailwind CSS
- GSAP
- Lenis
- Lucide Icons
- Google Fonts: Inter and Sora or Manrope

Use semantic HTML where possible.

All CSS and JS must be inside `index.html`.

Do not create extra files.

Do not use React, Vue, npm, Vite or build tools.

## Expected result

A polished, premium Hero section for AssinaJá, ready to be used as the first section of the website.

It should look like a real professional SaaS/legaltech landing page, not a generic mockup.