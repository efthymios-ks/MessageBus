# JavaScript and TypeScript

Applies to every `.js` and `.ts` file: webview scripts (`// @ts-check` + JSDoc) and the extension host.

## Modules and files

- ESM only. `"type": "module"` for the webview; the extension host is bundled by esbuild.
- Webview JS: kebab-case (`live-view.js`). TypeScript: camelCase, filename matches what it exports.
- Tests: `*.test.ts` / `*.test.js`, co-located with the source.

## Type checking

- `// @ts-check` at the top of every webview JS file.
- JSDoc on parameters and return types when the name doesn't carry it.
- TypeScript is `strict`. Prefer `unknown` + a guard over `any`.

## Variables and names

- `const` only. `let` only where a loop body genuinely reassigns and refactoring would obscure intent.
- Descriptive names: `message`, `element`, `property`. The discard `_` is the only one-letter name.
- Boolean names read as yes/no: `isReady`, `hasPermission`, `canSubmit`.
- Module constants `UPPER_SNAKE_CASE`. Enum-like objects wrapped in `Object.freeze`.

```typescript
const HTTP_STATUS = Object.freeze({
    noContent: 204,
    unauthorized: 401,
});
```

## Syntax

- Single quotes. Backticks for interpolation and multi-line.
- Semicolons always.
- Trailing commas on multi-line arrays, objects, parameter lists and destructures.
- Optional chaining `?.` and nullish coalescing `??`.

## Null and undefined

- **Truthy guard** on an object or non-empty string: `if (!x) { return; }`.
- **Null or undefined** (and nothing else): `if (x == null)`. Loose equality is clean here.
- **Fallback**: `x ?? defaultValue`. Never `x || defaultValue`, which swallows `0`, `''`, `false`.
- **Deep access**: `obj?.inner?.value`.

```typescript
const count = raw.count ?? 0;
const city = order?.customer?.address?.city;

if (candidate == null) {
    return defaultValue;
}
```

## Braces and control flow

Every `if`, `else`, `for`, `while`, `do-while` and `switch` block uses braces, even for one statement. `{` on the same line as the condition.

```typescript
if (lineIndex < 0) {
    return;
}

for (const name of names) {
    results.push(name.trim());
}
```

Prefer independent `if` guards with blank lines between over chained `else if`. Favor early returns. `else if` is for genuinely exclusive branches.

```typescript
if (!variable) {
    return undefined;
}

if (variable.variablesReference <= 0) {
    return convertPrimitive(variable);
}

if (depth >= options.maxDepth) {
    return { $truncated: 'max depth' };
}
```

Replace a complex conditional with an array of options or strategies rather than growing the chain (see **Extensibility via arrays** below).

## Line breaks

Break when any one is true: 3+ parameters/arguments; long or generic types; the line exceeds ~110 columns.

### Parameter lists

`(` on the signature line; each parameter on its own line, 4-space indent; `)` on its own line.

```typescript
export function registerPanelCommands(
    context: vscode.ExtensionContext,
    discovery: ProjectDiscovery,
    runner: Runner,
    tunnels: TunnelSession,
    sidebar: SidebarProvider
): vscode.Disposable[] {
    // ...
}
```

### Call arguments

Same shape when 3+ args, a nested call, or a block lambda. Short calls stay inline. **When broken across lines, label each argument with its parameter name** (C# named-arguments style), either by refactoring the function to accept an options object or by prefixing each line with `/* name: */`.

Preferred, an options object (idiomatic TS, zero runtime cost):

```typescript
await evaluate({
    session,
    frame,
    expression: `(${expression}).ToQueryString()`,
    context: 'repl',
});
```

Fallback, label comments when the signature is external and can't be refactored (vscode / DAP APIs):

```typescript
await evaluate(
    /* session: */ session,
    /* frame: */ frame,
    /* expression: */ `(${expression}).ToQueryString()`,
    /* context: */ 'repl'
);
```

### Method chains

Receiver on its own line; each call on its own line with a leading `.`.

```typescript
const match = names
    .filter(name => name.length > 0)
    .map(name => name.trim())
    .find(name => name.endsWith(suffix));
```

### Boolean conditions

3+ clauses → operators lead the next line; each operand on its own line; `)` on its own line.

```typescript
if (
    typeof candidate.frameId !== 'number'
    || typeof candidate.threadId !== 'number'
    || typeof candidate.session !== 'object'
    || !candidate.session
) {
    return undefined;
}
```

### Ternaries

Short inline. Long break with `?` and `:` leading, 4-space indent under the subject.

```typescript
const label = kind === 'inMemory'
    ? '-- SQL not available for this provider (InMemory)'
    : '-- Not an EF Core query';
```

### Object and array literals

Shorthand properties when the local variable matches the key. One per line in multi-line form, trailing comma on the last line.

```typescript
return { onOpen, onText, onBinary, onClose };

const defaults = {
    tag: 'select',
    inputType: '',
    value: 'l',
    options: [
        { text: 'Small', value: 's' },
        { text: 'Large', value: 'l' },
    ],
};
```

## Functions

- Arrow for callbacks and small helpers. Named `export function` for module-public APIs.
- `async`/`await` only, no `.then()` chains.
- **`Async` suffix on every async function**, like C#: `loadScopesAsync`, `fetchQueryStringAsync`. Call sites read `await loadScopesAsync()`. Exceptions: anonymous arrow callbacks; lifecycle hooks (`activate`, `deactivate`); framework-defined methods whose names are fixed; **thin mirror-wrappers around an external API that keep the external name** (e.g. `evaluate` wraps DAP's `evaluate` request).
- Single-param arrow: no parens, `name => …`. Multi-param: parens required, `(name, index) => …`.
- Block-body arrows reserved for multi-statement callbacks.

```typescript
.filter(name => name.length > 0)
.filter((name, index) => index < limit)
.map(name => {
    const trimmed = name.trim();
    return trimmed.toLowerCase();
});
```

## Guard clauses and blank lines

- Early returns first, blank line before the real body.
- Blank line between methods / top-level functions.
- Blank line before `return`, unless it is the only statement in its block.
- Blank line between independent `if` guards.

## Extensibility via arrays

Prefer a declarative array of options, strategies or hooks over an `if` / `else` chain or a `switch`. New behaviours slot in by appending an entry.

```typescript
const DEFAULT_TEST_ATTRIBUTES = [
    'data-testid',
    'data-test',
    'data-qa',
    'data-cy',
];

export function findTestAttribute(element: HTMLElement): { name: string; value: string } | null {
    for (const name of DEFAULT_TEST_ATTRIBUTES) {
        const value = element.getAttribute(name);
        if (value) {
            return { name, value };
        }
    }

    return null;
}
```

Rules: each entry is self-contained; order is priority; new behaviours slot in without touching existing entries.

## Imports

- One statement per line. Destructures inline when short.
- `node:` built-ins first, then `vscode` / third-party, then relative. No blank line between groups.

```typescript
import path from 'node:path';
import * as vscode from 'vscode';
import { beforeEach, describe, it } from 'vitest';
import { ApiError, api } from '../shared/api.js';
```

## Error handling

- `try` / `catch` with narrow intent.
- Rethrow with context, not with `new Error('...')` that erases the stack.
- Parsers that can fail return a structured fallback. They don't throw.

```typescript
async function readErrorAsync(response: Response): Promise<{ message: string }> {
    try {
        return (await response.json()) as { message: string };
    } catch {
        return { message: 'Unknown error' };
    }
}
```

## Comments

- No comments, see comments.md.
- Sentence case for `//` comments.

## Testing

- Test first, see tdd.md.
- Vitest. Webview environment is `happy-dom`; extension host is Node.
- `describe()` for suites, `it()` / `test()` for cases, `beforeEach()` for setup.
