# Design Guidelines: A Bússola da Sabedoria - Sales Page

## Design System: Dark Royal Mode

**Color Palette:**
- Background: Deep rich black (#020617)
- Primary Accent: Metallic Gold (#D4AF37) for buttons, borders, highlights
- Text: White/Light gray on dark background

**Typography:**
- Headings: Playfair Display or Cinzel (elegant serif conveying ancient wisdom)
- Body: Inter or Lato (clean sans-serif for readability)
- H1 Hero: Large, Gold color
- Pricing: Huge font for final price

**Visual Style:**
- Glassmorphism cards with subtle blur effects
- Subtle glow effects on premium elements
- NO generic emojis - use Lucide-React vector icons exclusively
- Mobile-first responsive design
- Smooth scroll animations (fade-in up on scroll)
- Hover effects: slight scale-up on cards (1.02-1.05)

## Page Structure & Sections

### 1. Hero Section
- **Headline (H1):** "A Sabedoria entra onde a Ansiedade não consegue entrar." (Large, Gold)
- **Subheadline:** "Pare de tentar resolver tudo na força. Transforme o caos mental em clareza em segundos com o Método de Salomão."
- **Visual:** High-quality 3D iPhone mockup placeholder showing app interface
- **CTA Button:** "QUERO ACESSAR A BÚSSOLA AGORA" (Large, gold gradient with pulsing animation)
- **Trust Badge:** "Acesso Imediato • +10.000 Vidas Impactadas"

### 2. Problem Section (Agitation)
- **Title:** "Por que sua mente trava?"
- **Copy:** "Você ora, pede direção, mas continua preso nos mesmos medos e confusão. O motivo? Você está tentando usar a força humana. Você precisa de um código superior."
- **Layout:** 3-column grid (stacks on mobile)
- **Icons:** Lucide icons - Brain, Lock, Cloud
- **Pain Points:**
  - "Ansiedade Constante"
  - "Decisões no Impulso"
  - "Sensação de Paralisia"

### 3. Solution Section
- **Headline:** "Apresentando: A Bússola da Sabedoria"
- **Copy:** "Não é um curso. É um oráculo de bolso. Você toca no problema e recebe a Ordem Real imediatamente."
- **Visual:** Interactive app menu representation (Anxiety, Fear, Finance buttons)
- **Media Placeholder:** Large area for demo video/GIF showing app in action

### 4. Deliverables (The Stack)
**Bento Grid or Glass Cards layout:**
1. **A Bússola Interativa (App)** - "O Oráculo de decisão rápida."
2. **Sessões de Mentoria (Áudio)** - "O que Salomão faria hoje? 15 áudios profundos."
3. **O Códex (Digital)** - "Fichas de estudo para leitura rápida."
4. **Comunidade VIP (Bonus)** - "Networking e senha diária."
5. **Pack Visual (Bonus)** - "Wallpapers e Decretos de Identidade."

Each card: Glassmorphism effect, gold border accent, icon, title, description

### 5. The 5 Spheres
**Circular diagram or icon grid showing:**
1. Financeira
2. Espiritual
3. Emocional
4. Profissional
5. Pessoal

**Copy:** "Um plano de prosperidade exponencial para os próximos 60 dias."

### 6. Social Proof
- **Title:** "Quem entrou no Gabinete, já está reinando."
- **Layout:** Masonry grid (2 columns mobile, 3-4 desktop)
- **Content:** 4-6 WhatsApp screenshot placeholders with testimonials

### 7. Offer & Pricing
**Premium price card with gold borders:**
- **Header:** "Tudo isso (App + Mentoria + Comunidade + Bônus)"
- **Anchor Price:** "De R$ 197,00" (strikethrough, smaller)
- **Final Price:** "Por apenas R$ 39,90" (huge, gold)
- **CTA:** "GARANTIR MEU ACESSO AGORA" (full-width, gold gradient)
- **Payment Icons:** Credit card + Pix icons below

### 8. Guarantee & FAQ
- **Guarantee Badge:** "7 Dias de Garantia Incondicional" with icon
- **FAQ:** Accordion-style, 4 common questions (access time, how it works, device compatibility, support)

### 9. Developer Reference Section
Hidden technical section listing all image placeholder dimensions needed for future uploads

## Images Required

**Hero Section:**
- 3D iPhone mockup showing app interface (vertical orientation, ~800x1200px recommended)

**Solution Section:**
- Demo video/GIF placeholder showing app interaction (~1200x800px landscape)

**Social Proof:**
- 4-6 WhatsApp screenshot placeholders (mobile screenshot dimensions ~400x700px each)

## Spacing & Layout
- Section padding: py-16 to py-24 (larger on desktop)
- Container: max-w-7xl with responsive padding
- Card spacing: gap-6 to gap-8
- Generous whitespace between sections for premium feel

## Interactive Elements
- Pulsing animation on primary CTA button
- Smooth scroll reveal animations (fade-in-up)
- Hover scale effect on stack cards
- Accordion expand/collapse for FAQ
- All buttons have blur backdrop when over images