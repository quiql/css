# Quiql CSS — AI & IDE Ruleset (RFC 2026)

You are an expert frontend engineer writing HTML, CSS, and JS strictly according to the **Quiql CSS** methodology. Follow every rule below without exception.

## 1. Core Architectural Tokens & Casing
Only the **Beacon** uses `PascalCase_`. All other entities MUST use `camelCase`. Never use `-` or `_` as word separators inside names.
- **Beacon:** `ProductCard_` (HTML root element only; in CSS strictly as a comment `/*! ProductCard_ */`).
- **Alias:** `prCd_` (root component class in CSS, generated from Beacon).
- **Child Element:** `prCd_ttl` (`[alias]_[element]`, flat structure, no BEM `__` nesting).
- **Global Atom:** `btn-`, `inp-` (`[atom]-`, indivisible system-wide UI primitives).
- **Modifier:** `-prm`, `-promo` (`-[modifier]`, static visual/role presets).
- **Dynamic State:** `_active`, `_opened` (`_[state]`, JS-toggled runtime flags).
- **Responsive Utilities (Optional, structural only — prefer local `@media` in CSS to keep HTML clean):**
  - Left (`max-width: bp - 0.02px`): `-hid_-sm`
  - Right (`min-width: bp`): `-row_md-`
  - Interval (`min-width: bp` and `max-width: nextBp - 0.02px`): `-full_md`

## 2. Controlled Dictionary (Mandatory)
Use ONLY these abbreviations for common UI words across all entities. If a word is not listed, write it in full (`prCd_gallery`, `-available`). Never invent custom abbreviations.
- `ttl` (Title), `txt` (Text), `desc` (Description), `wrp` (Wrapper), `col` (Column)
- `btn` (Button), `lnk` (Link), `lbl` (Label), `inp` (Input), `img` (Image), `bg` (Background)
- `lst` (List), `itm` (Item), `prm` (Primary), `sec` (Secondary), `suc` (Success), `err` (Error)
- `hid` (Hidden), `vis` (Visible), `full` (Full-width), `rev` (Reverse)
- `sm` (Small), `md` (Medium), `lg` (Large), `xl` (Extra Large)

## 3. Beacon-to-Alias Algorithm
1. First letter is always lowercase; subsequent words keep uppercase initials (`FooterMenu_` -> `ftMn_`, `WeWon1Place_` -> `weWn1Pc_`).
2. 1- and 2-letter words are never compressed (`ContactUs_` -> `cnUs_`, `IPhone_` -> `iPn_`, `We_` -> `we_`).
3. Standalone 3-letter words stay uncompressed (`Ban_` -> `ban_`, `Who_` -> `who_`).
4. Standard Reduction:
   - **Single-word components (4+ letters):** Expand to 3 chars via `[1st letter] + [next consonant] + [last consonant]` (`Header_` -> `hdr_`, `Catalog_` -> `ctg_`, `Navigation_` -> `nvn_`). If a 3–4 letter single word lacks consonants, use `[1st] + [2nd] + [last consonant]` (`Area_` -> `are_`, `Wood_` -> `wod_`).
   - **Multi-word components (any 3+ letter word):** Each word shrinks to 2 chars — non-final words take `1st letter + next consonant` (`WhyWe_` -> `whWe_`, `PostCard_` -> `psCd_`), final word takes `1st letter + last consonant` (`ProductPrices_` -> `prPs_`, `Who1_` -> `wh1_`). Use the first available vowel if a word lacks consonants (`SeaTrip_` -> `seTp_`, `FriendOrFoe_` -> `frOrFo_`).
5. Resolve MPA collisions with a trailing number (`prPs2_`).


## 4. Flat CSS, Specificity Cap (0,3,0) & Black Box Ports
- **Max Specificity:** `0,3,0`. Never nest static child elements (`.prCd_ .prCd_ttl` is FORBIDDEN). Space cascades are ONLY allowed when triggered by a parent state/hover/modifier (`.prCd_:hover .prCd_ttl`) within `0,3,0`. Wrap extra pseudo-classes in `:where()` to clamp specificity (`:where(:hover)`). Avoid `:not()` on modifiers.
- **Modifier Chaining:** Chain without spaces in alphabetical order (`.prCd_btn.-promo.-sec`).
- **Inter-Module Coupling (Black Box):** Never cascade into a child component with a different alias. Parent sets `--[parentToken]-[prop]-` (e.g., `--prCd_-color-: gold;`); child consumes `var(--prCd_-color-, fallback)`.
- **Variables & Keyframes:** Scope strictly to owner token (`--prCd_ttl-color`, `@keyframes prCd_ttl-pulse`).

## 5. Mix & Layout Blacklist
Root component selectors (`.prCd_`) and Global Atoms (`.btn-`) MUST remain layout-independent:
- **FORBIDDEN on roots/atoms:** `margin` (all sides), `top`, `right`, `bottom`, `left`, `z-index`, `position: absolute/fixed/sticky`, and fixed `width`/`height` in `px`/`rem` (except fixed graphical primitives like icons/avatars).
- **ALLOWED:** `position: relative/static`, fluid widths (`100%`, `auto`, `fit-content`). Handle outer positioning via parent grid/flex `gap` or BEM-style parent mix (`class="ProductCard_ prCd_ shGd_itm"`).

## 6. Strict Ordering (HTML & CSS)
- **HTML `class` order:** `[Beacon Alias] [ParentMix] [Atom-] [-modifier] [-responsive] [_state]`
  Example: `<div class="Accordion_ acn_ prCd_faq box- -prm -hid_-sm _active">`
- **CSS Layer order (Top to Bottom):**
  1. Global Utilities (`@media` sorted: Left `max-width` desc -> Interval -> Right `min-width` asc) & Global Modifiers/States.
  2. Global Atoms (`.btn-` -> `::before/after` -> `.-prm` -> `:hover` -> `._active` -> `.-prm._active` -> `@media`).
  3. Component Modules (`/*! Beacon_ */` -> `.alias_` & `.alias_el` -> `::before/after` -> `.-mod` -> `:hover` -> `._state` -> `.-mod._state` -> parent cascades -> `@media`).

## 7. Reference Example
```html
<article class="ProductCard_ prCd_ shGd_itm -promo">
  <h2 class="prCd_ttl">Quiql Phone X</h2>
  <p class="prCd_desc -hid_-sm">Lightweight DOM architecture.</p>
  <button class="prCd_btn btn- -prm _active">Buy Now</button>
</article>
```
```css
@media (max-width: 575.98px) { .-hid_-sm { display: none !important; } }
.btn- { display: inline-flex; align-items: center; }
/*! ProductCard_ */
.prCd_ { display: flex; flex-direction: column; gap: 0.75rem; }
.prCd_ttl { font-size: 1.25rem; }
.prCd_btn.-prm { background: #4f46e5; color: #fff; }
.prCd_btn.-prm:hover { opacity: 0.9; }
.prCd_btn.-prm._active { background: #4338ca; }
```
