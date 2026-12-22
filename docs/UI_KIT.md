# UI Kit

Shared primitives live in `agriculture-shopping/components/ui/`.  
**Rule:** build screens from this kit; if you need a new primitive, add it here and document it in this file.

Stack: **TypeScript** + **Tailwind** + CSS variables from `app/globals.css`.

## Design tokens

Define in `globals.css` (names can match):

| Token | Role |
|-------|------|
| `--color-bg` | Page background |
| `--color-surface` | Panels / inputs |
| `--color-text` | Primary text |
| `--color-muted` | Secondary text |
| `--color-primary` | Green accent (actions, links) |
| `--color-earth` | Warm earth support |
| `--color-steel` | Machinery / neutral accent |
| `--color-danger` | Errors / destructive |
| `--color-border` | Hairlines / input borders |
| `--font-sans` | Vazirmatn |

**Direction:** Prefer greens, earth, steel. Avoid purple gradients, cream+terracotta serif defaults, heavy glows, and pill spam.

## Primitives (MVP)

Implement these first (Phase **C1** split in [PHASES.md](../PHASES.md)):

### Layout / feedback

| Component | File | Responsibility |
|-----------|------|----------------|
| `Button` | `Button.tsx` | Primary / secondary / ghost / danger; sizes `sm` `md` `lg`; `type`, `disabled`, `loading` |
| `Input` | `Input.tsx` | Text input + optional label + error text (Persian) |
| `Textarea` | `Textarea.tsx` | Same pattern as Input |
| `Select` | `Select.tsx` | Native select styled; label + error |
| `Badge` | `Badge.tsx` | Status / category chip (neutral, success, warning, danger) |
| `EmptyState` | `EmptyState.tsx` | Title, description, optional CTA slot |
| `Spinner` | `Spinner.tsx` | Small loading indicator |
| `Alert` | `Alert.tsx` | Inline info / success / error message |

### Commerce-facing (still kit-level)

| Component | File | Responsibility |
|-----------|------|----------------|
| `Price` | `Price.tsx` | Renders ریال via `formatRial` |
| `QuantityInput` | `QuantityInput.tsx` | − / value / + ; min/max |
| `ProductCard` | may live in `components/product/` | Uses Button, Price, Badge — OK outside `ui/` if it is product-specific |

**Convention:** Generic controls in `components/ui/`. Domain composites (`ProductCard`, `OrderStatusBadge`) in feature folders but still use kit primitives.

## Button variants

```ts
type ButtonVariant = 'primary' | 'secondary' | 'ghost' | 'danger';
type ButtonSize = 'sm' | 'md' | 'lg';
```

- `primary` — main CTA (افزودن به سبد، پرداخت)
- `secondary` — secondary actions
- `ghost` — header / low emphasis
- `danger` — delete / cancel order

## Form field pattern

Every field component should support:

```ts
type FieldProps = {
  label?: string;
  error?: string;
  hint?: string;
  id: string;
  // plus native props
};
```

Show `error` in Persian below the control; set `aria-invalid` when error is set.

## Badge usage

| Status / meaning | Badge tone |
|------------------|------------|
| pending | warning |
| paid / available | success |
| shipped | neutral/steel |
| delivered | success |
| cancelled / unavailable | danger |
| category labels | neutral |

## Empty states

Use `EmptyState` for: empty cart, no search results, no orders, empty admin lists. Always include a next action when possible (e.g. بازگشت به فروشگاه).

## What not to do

- Do not copy-paste one-off Tailwind button styles in pages — use `Button`
- Do not put business fetch/storage inside `components/ui/*`
- Do not add icon libraries unless needed; if added, wrap once (e.g. `Icon`) and document here
- Do not use cards in the **home hero**

## Checklist for a new primitive

1. Add component under `components/ui/`
2. Export from `components/ui/index.ts`
3. Type props in TypeScript
4. Add a one-line row to the tables above
5. Prefer tokens over raw hex in classNames
