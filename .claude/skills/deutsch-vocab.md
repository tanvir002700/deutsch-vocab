---
name: deutsch-vocab
description: Operations for the A1_Woerter.html German vocabulary tool — sort all tabs alphabetically and add/maintain the English meanings toggle system.
---

# Deutsch Vocab Tool Operations

You are maintaining `/Users/tahasan/Downloads/Deutsch/A1_Woerter.html`, a single-file interactive HTML German vocabulary reference for the Menschen A1 textbook.

## Operation 1 — Sort All Tabs Alphabetically

Sort every word array in every tab using **German locale sort**. Strip leading articles before comparing so "der Baum" sorts under B, not D.

### Sort pattern for Nomen (arrays with `der`/`die`/`das` entries)

```js
arr.sort((a, b) =>
  a.replace(/^(der|die|das)\s+/i, '')
   .localeCompare(b.replace(/^(der|die|das)\s+/i, ''), 'de', { sensitivity: 'base' })
);
```

### Sort pattern for plain word arrays (Verben, Adjektive, Adverbien, etc.)

```js
arr.sort((a, b) => a.localeCompare(b, 'de', { sensitivity: 'base' }));
```

### Sort pattern for LEKTIONEN arrays (entries like "das Krankenhaus", "die Geschichte")

Same as Nomen — strip `der/die/das/ein/eine` before comparing.

Apply this to **every** data array in the file, across all tabs. Do not sort the MEANINGS object; it is a lookup table.

---

## Operation 2 — Add/Maintain the English Meanings Toggle

The toggle reveals one-word English translations inline, hidden by default, revealed by a single global button.

### CSS (place in `<style>` block)

```css
.meaning-toggle-wrap { display: flex; justify-content: center; margin-bottom: 12px; }
.btn-meaning { padding: 7px 20px; border-radius: 20px; border: 1.5px solid #a0aec0; background: #fff; color: #4a5568; font-size: 0.85rem; font-weight: 600; cursor: pointer; transition: all 0.15s; user-select: none; }
.btn-meaning:hover { background: #edf2f7; }
.btn-meaning.active { background: #667eea; color: #fff; border-color: #667eea; }
.meaning { display: none; font-size: 0.75rem; color: #718096; margin-left: 6px; font-style: italic; }
body.show-meanings .meaning { display: inline; }
```

### HTML button (place once, near the top of the visible UI, before the tab content)

```html
<div class="meaning-toggle-wrap">
  <button class="btn-meaning" id="btnMeaning" onclick="toggleMeanings(this)">👁 Bedeutungen anzeigen</button>
</div>
```

### JavaScript helpers (place **before** any build function call sites — `const` is not hoisted)

```js
// ── MEANINGS ──────────────────────────────────────────────────────────────────

const MEANINGS = {
  // Add entries as: "germanword": "english"
  // Keys are lowercase, no article
};

function getMeaning(word) {
  const key = word.toLowerCase().trim();
  return MEANINGS[key] || '';
}

function meaningSpan(word) {
  const m = getMeaning(word);
  return m ? `<span class="meaning">${m}</span>` : '';
}

function toggleMeanings(btn) {
  const showing = document.body.classList.toggle('show-meanings');
  btn.classList.toggle('active', showing);
  btn.textContent = showing ? '🙈 Bedeutungen verbergen' : '👁 Bedeutungen anzeigen';
}
```

### Build function integration

In each `buildXxx` function, append `${meaningSpan(word)}` after the word in the rendered `innerHTML`.

For **LEKTIONEN** words (which include their article, e.g. "das Krankenhaus"), strip the article before the lookup:

```js
const bare = w.replace(/^(der|die|das|ein|eine)\s+/i, '');
// then use meaningSpan(bare)
```

For all other build functions (Nomen, Verben, Kategorien, Endungen, etc.), the word variable is already bare — use `meaningSpan(word)` directly.

### Critical placement rule

The `const MEANINGS = { ... }` block must appear **before** the first call to any build function that uses `meaningSpan()`. JavaScript `const` declarations are not hoisted; placing MEANINGS after the build calls causes a ReferenceError at runtime.

---

## Notes

- The file is self-contained — no external dependencies, no build step.
- All data arrays live inline in `<script>` tags.
- Build functions are named `buildNomenTable`, `buildSimpleTable`, `buildLektionen`, `buildKategorien`, `buildEndungen`.
- Tab switching is handled by `showTab(tabId)`.
