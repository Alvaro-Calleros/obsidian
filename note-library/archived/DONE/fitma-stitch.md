# Fitma — Stitch Project Context

## Project Info

| Field | Value |
|---|---|
| Project ID | `4703392783581899640` |
| Title | FitMa Landing Page |
| Stitch URL | https://stitch.withgoogle.com/projects/4703392783581899640 |
| Origin | TEXT_TO_UI_PRO |
| Visibility | PUBLIC |
| Created | 2026-03-23 |
| Last Updated | 2026-03-23 |

---

## Design System — "The Vitality Blueprint"

**Philosophy:** High-end editorial fitness SaaS. Digital Curator aesthetic — intentional asymmetry, massive white space, premium typographic hierarchy. No photos of people, no cluttered layouts.

### Colors

| Token | Hex | Use |
|---|---|---|
| Primary (Lime) | `#AFF33E` | CTAs, progress bars, active states |
| Secondary (Slate) | `#334155` | Navigation, secondary actions |
| Background | `#FBFCF8` | Warm off-white, main background |
| Surface | `#FFFFFF` | Content cards |
| Surface Container Low | `#F3F4F0` | Section backgrounds |
| On Surface (text) | `#0F172A` | Titles, max legibility |
| On Surface Variant | `#64748B` | Metadata, supporting labels |
| Error | `#BA1A1A` | — |

**No-Line Rule:** No 1px borders for sectioning. Use background color shifts instead.

### Typography

| Level | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | Poppins | 3.5rem | 500 | Hero headlines, major stats |
| Headline | Inter | 1.75rem | 700 | Section headers, card titles |
| Title | Inter | 1.125rem | 500 | Navigation, sub-headers |
| Body | Inter | 0.875rem | 400 | Body text, descriptions |
| Label | Inter | 0.75rem | 500 | Button text, tags, captions |

- Body font: Inter
- Headline font: Plus Jakarta Sans
- All copy in **Mexican Spanish**, sentence case for headlines

### Components

**Buttons**
- Primary: bg `#AFF33E`, text `#0F172A`, radius 14px, padding 16px 32px
- Secondary: bg `#334155`, text `#FFFFFF`, radius 14px
- Tertiary/Ghost: no bg, Inter 500, `#334155`

**Cards**
- Radius: 20px
- Padding: 24px internal
- No divider lines — use vertical whitespace (2.75rem) instead

**Inputs**
- bg `#FFFFFF`, border 1px `#E2E8F0`, radius 14px
- Focus: border 2px `#AFF33E`

**Fitness-Specific**
- Vigor Chips: radius 9999px, bg `#F0FDF4` for positive status
- Progress Bars: 8px height, bg `#C2CAB0`, fill `#AFF33E`

**Elevation / Shadows**
- No drop shadows on standard elements
- Floating (modals, dropdowns): `rgba(15, 23, 42, 0.06)` 24px blur, 8px Y
- Glassmorphism (nav, FAB): backdrop-blur 12px, `rgba(255, 255, 255, 0.8)`

---

## Logo Assets

| Asset | Screen ID | Dimensions | Use |
|---|---|---|---|
| Logo completo (ícono + "Fitma") | `14100014388384543289` | 1031×305 | Desktop navbars, landing, auth |
| Solo ícono | `4617551360487097011` | 324×265 | Compact mobile navbars if needed |

---

## Screens

### Desktop

| Screen ID | Title |
|---|---|
| `47085279bef34e4195851d8bf00b06c2` | FitMa Dashboard |
| `cedd12cf5a394e419497c601a5a89aa7` | FitMa Mis Clientes |
| `9c6466ffc9dd4eac8d75eb8ff2b97d1d` | FitMa Detalle de Cliente |
| `28cf25f2a0bb48c2b344416e47d4e186` | FitMa Agregar Cliente - Datos |
| `79c2287266e0416eacee843439ae9021` | FitMa Agregar Cliente - Plan Alimento |
| `e673bc0d528642eb8422ad2aee8ce2ef` | FitMa Agregar Cliente - Invitación |
| `3cab94cd202d435ebf5d68c0fef0fc7a` | Login de Coach |
| `183d061e007e4c9fa54f85baf831144b` | Registro de Coach |
| `39139a7f86474c548d82e2b7e3e6127e` | Onboarding de Coach |
| `96f17ac7d6254eb38fd41864b94dbdde` | Verificación de Email |

### Mobile

| Screen ID | Title |
|---|---|
| `e7159f45ecca48e4995695411bf97f61` | FitMa Landing Page |
| `b9e8e2d1ebee4e32b1e45ccfe41186d6` | FitMa Landing Page (variant) |
| `cb3508e133ce48c4a7b9c0eb39df0d99` | Login Cliente Móvil |
| `1aa28033ef8244208540f1f044c627a3` | Activación de Cuenta |
| `17b6a3ea624b4e14974bdfafe1d008c6` | Mi Progreso |
| `9a4611ddc2d54b9ab7d3001e55e235e4` | Historial de Días |
| `a0bad97bf54c4ad78241cb7992fb9ad1` | Diario del Día |
| `7515e39c074b4af8bb601e91fadd9f06` | Perfil del Cliente |

---

## Stack (when building in code)

- **Frontend:** Next.js + TypeScript + Tailwind CSS
- **Each Stitch screen has an `htmlCode.downloadUrl`** — use as layout reference when translating to React components
- **Design tokens → Tailwind config** — map named colors above to `tailwind.config.ts`

---

## Notes

- Navbar logos updated via Claude Code + Stitch MCP on 2026-03-23 (all 18 screens)
- Stitch HTML output is the source of truth for layout; adapt to React/Tailwind when coding
- Copy language: Mexican Spanish throughout
