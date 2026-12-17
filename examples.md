# Two small TypeScript decisions

[Case study](README.md) ? [Architecture](architecture.md)

## Resolve a translation

The API looks for the requested language first. If that translation is missing, the order of the remaining choices is predictable even when a database returns rows in a different order. The local type alias makes this excerpt self-contained.

```ts
type ContentLocale = "fr" | "ar" | "en";

export function pickTranslation<T extends { locale: ContentLocale }>(
  rows: T[],
  requested: ContentLocale,
): T | undefined {
  for (const locale of [requested, "fr", "en", "ar"] as const) {
    const entry = rows.find((row) => row.locale === locale);
    if (entry) return entry;
  }
  return undefined;
}

const rows = [{ locale: "en" }, { locale: "fr" }] as const;
pickTranslation([...rows], "ar")?.locale; // "fr"
pickTranslation([], "fr"); // undefined
```

## Prepare an amount for editing

The web form receives a validated string of integer millimes. Splitting the final three digits preserves exact decimal places without floating-point conversion. The storefront uses a separate locale-aware formatter for display.

```ts
export function editMillimes(value: string) {
  const digits = value.padStart(4, "0");
  return (
    digits.slice(0, -3) + (digits.endsWith("000") ? "" : "." + digits.slice(-3))
  );
}

editMillimes("7");     // "0.007"
editMillimes("1250");  // "1.250"
editMillimes("3000");  // "3"
```
