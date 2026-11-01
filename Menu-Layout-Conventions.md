# Menu Layout Conventions

Rules for building menu pages. Menus are Web Components in `js/custom/menu-<name>.js`. Their content is an HTML string, so edit those files rather than the HTML pages when changing menu items.

## 1. Component file

- File name: `menu-<name>.js`. Class name: `Menu<Name>`. Tag: `<menu-<name>>`.
- The `constructor` only calls `super()`.
- `connectedCallback()` assigns `this.innerHTML = <name>MenuContent`.
- Register the element with `customElements.define("menu-<name>", Menu<Name>);`.
- Declare the content constant after the `define` call. Precede it with `//language=HTML` for IDE highlighting. End it with `` `; ``.
- Indent with 4 spaces inside the template.

```js
class MenuBrunch extends HTMLElement {
	constructor() {
		super();
	}

	connectedCallback() {
		this.innerHTML = brunchMenuContent;
	}
}

customElements.define("menu-brunch", MenuBrunch);

//language=HTML
const brunchMenuContent = `
    ...
`;
```

## 2. Page layout

Every menu uses a two-column layout:

```
.flex-container
  .menu-column          (left)
    .menu-section
      h3.menu-header
      h4 + p pairs
  .menu-column          (right)
    .menu-section ...
```

- One `.flex-container` with exactly two `.menu-column` children.
- Each category is a `.menu-section` with one `h3.menu-header`.
- Items are flat `<h4>` / `<p>` sibling pairs. Do not use lists or per-item wrappers.
- Balance the two columns by hand.
- Mark each column with `<!-- LEFT COLUMN -->` and `<!-- RIGHT COLUMN -->`. Mark each section with a comment such as `<!-- SMALL BITES -->`. The comment must match the section's header.

**Exception:** a menu may begin with a standalone `.menu-section` outside the `.flex-container`, as a full-width header block. The Happy Hour menu does this for its HAPPY HOUR pricing block.

## 3. Item markup

```html
<h4>ITEM NAME<span>$14</span></h4>
<p>COMMA, SEPARATED, INGREDIENTS</p>
```

- Name goes in the `h4`. The price goes in a trailing `<span>`.
- The description goes in the `p`.
- Use lowercase tag names (`h4`, `span`, `p`).
- Separate items with a blank line.

## 4. Content style

- All text is uppercase.
- Prices: `$N`. For two sizes use `$N/M`, such as `$18/34` for 6 and 12 pieces or `$11/40` for glass and bottle. Promotions may use text, such as `$2 OFF`.
- Put quantities and origins in parentheses, such as `(4 PC.)` or `(CA)`. Put a space after every comma.
- Do not leave empty elements, such as an empty `<p></p>`, or empty sections. Omit a description when an item has none.
- Do not repeat a section header unless the menu requires it.

## 5. Checklist for a new or changed menu

1. The component name, tag, file name and content constant all match.
2. There are two columns and every section has one header.
3. Comments match their sections, and tags are lowercase and balanced.
4. Text is uppercase, prices follow the format above, and there are no typos.
5. `node --check js/custom/menu-<name>.js` passes, and the page renders on mobile and desktop.
6. The component table in `CLAUDE.md` is updated.
