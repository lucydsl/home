# Roadmap

What's in flight and what's known to be wrong, across repos. Last updated 2026-12-29. Issues in each repo are the detail; this is the overview. Remove items when they're done.

## In flight

- **liblucy 0.7: declarations always on, TypeScript output.** Shipped in liblucy 0.7.0 and on the website. `@lucy/vite` 0.2.1 writes `.lucy.d.ts` by default and takes liblucy `^0.7.0`.
- **Actors.** Making a running machine a proper actor, in steps (see [decisions.md](decisions.md)). 1: the event queue, released in liblucy 0.7.1 (liblucy#84). Before the rest, each machine's interface (what its creator has to supply) became one thing in the compiler, which the factory, the declarations and the checks read: released in liblucy 0.7.1 (liblucy#85). A machine has only what its own block names; nothing passes from a parent to a child implicitly. 2: parent references for spawned and invoked machines, and stopping a child whose key is spawned into again: released in liblucy 0.7.2 (liblucy#88). 3: input for spawned machines, `input name(Type)` and the block after `spawn(machine)`: released in liblucy 0.8.0 (liblucy#90), with `@lucy/lezer-lucy` 0.3.0, `@lucy/codemirror-lang` 0.3.0, `@lucy/prism` 1.7.0, lucy-vscode 0.3.0, `@lucy/vite` 0.2.2 (which takes liblucy `^0.8.0`) and the website. A data argument for `send` (`send(parent, removed, self)`) followed in liblucy 0.8.1, with `@lucy/lezer-lucy` 0.3.1, `@lucy/prism` 1.7.1, lucy-vscode 0.3.1 and the website. Lists of machines, `append(key, spawn(machine))` and `remove(key, value)`, followed in liblucy 0.9.0, with `@lucy/lezer-lucy` 0.4.0, `@lucy/codemirror-lang` 0.4.0, `@lucy/prism` 1.8.0, lucy-vscode 0.4.0, `@lucy/vite` 0.2.3 (which takes liblucy `^0.9.0`) and the website. Giving a spawned machine its symbols, `:name = function` in the spawn's block, followed in liblucy 0.9.1, with `@lucy/lezer-lucy` 0.4.1 and the website. Still to do: giving symbols to a machine from another file. 4: an invoked machine is a spawned one that lives as long as its state, given its inputs and symbols in the invoke's block: released in liblucy 0.9.2, with `@lucy/lezer-lucy` 0.4.2 and the website. Left for later, undecided: what a machine finishes with (`done` carries no data from a machine), and a way for the state to send to the machine it invoked. Invoked functions are unchanged.

- **Views.** `view { }`, `view(name) { }`, the `ssr` target and `--hydrate`, and assigns in runs: released in liblucy 0.10.0 (liblucy#97), with `@lucy/lezer-lucy` 0.5.0, `@lucy/codemirror-lang` 0.5.0, `@lucy/prism` 1.9.0, lucy-vscode 0.5.0, tree-sitter-lucy (tree-sitter-lucy#1) and `@lucy/vite` 0.3.0 (targets, `hydrate` and `components`, taking liblucy `^0.10.0`). `@lucy/astro` 0.1.0, a new repo (astro#1), published by hand the first time, with trusted publishing set up for later releases. The website has a Views page, views on the home page, Astro on the install page, and demos (website#22). Known limits: no showing a single spawned machine, markup the HTML parser restructures (a `<p>` in a `<p>`, tables without `<tbody>`) breaks the walk, `stop()` leaves DOM listeners in place, and the server renders a machine as it starts (nothing waits for an invoke).

- **Fixes from porting Lyceum.** Released in liblucy 0.11.0: a nested machine's transitions can target states outside it, leaving every state on the way out (liblucy#98, home#15); an unknown target is an error at its line (liblucy#99); warnings are at their place in the source and returned from `compile()`, with `print: false` (liblucy#100); an import that shares a name with the output's own is renamed in the output, not shadowed (liblucy#101, home#16). With `@lucy/vite` 0.4.0, which reports warnings at their file and line and every error in the build error, and `@lucy/astro` 0.1.1, the first release through its own workflow. Website: website#23.
- **Values and lists, from the website port.** Released in liblucy 0.12.0: literals wherever a value goes, paths of any depth, `input name(T) = literal` defaults, and `!` on a key or a path in guards and view bindings, with errors for anything that computes (liblucy#104, home#24); `clear(key)`, `trim(key, n)` and `append(key, each(source, spawn(x) { ... }))` with `item`, so a list is emptied, trimmed, replaced (`clear` then `append`) and made from an array (liblucy#105, home#19, home#25). An `assign` of a whole list is now an error, so the view never falls out of step with a list. With `@lucy/lezer-lucy` 0.6.0, `@lucy/codemirror-lang` 0.6.0, `@lucy/prism` 1.10.0, lucy-vscode 0.6.0, tree-sitter-lucy (tree-sitter-lucy#2), `@lucy/vite` 0.4.1 (which takes liblucy `^0.12.0`), `@lucy/astro` 0.1.2 and the website (website#31).
- **More fixes from the website port.** Released in liblucy 0.13.0 (liblucy#107): a transition to one of a state's own children is internal, so the state isn't left and entered again (home#21, see [decisions.md](decisions.md)), and dotted targets of any depth parse (`live.b.two`); `send(context.key, ...)` is an error that says to write `send(key, ...)` (home#32); `value={key}` on a `<textarea>` or `<select>` works on every target, and a list of option machines in a select is marked on the server through `render(selected)` (home#22); a view whose top level has a list, a part or a key's text has a `nodes` getter, so a spawned machine whose view is only a list keeps what it appends as it starts (home#20); lists in parts, and view warnings at their line instead of 0:0 (home#31). With `@lucy/vite` 0.4.2 (which takes liblucy `^0.13.0`) and the website (website#32); the grammars needed no change.
- **Mixed attributes, `stop(key)` and declaration fixes, from the website port.** Released in liblucy 0.14.0 (liblucy#110, see [decisions.md](decisions.md)): bindings in a quoted attribute's text, `class="cell cell--{status} {focus}"`, so a `{` in a quoted attribute is now a binding and `{'{'}` writes a brace (home#29); `stop(key)`, which stops the machine a key holds and sets the key to `null` (home#30); and declarations whose `context` option is partial with inputs still required, with a default for every type parameter, and a `XServerMachine` type with `render()` for machines with views (home#27). Partly done for #27: server code still casts (`as unknown as XServerMachine`, and `as never` on options the browser's hydrate declarations type), as a module built for both targets has one `.d.ts`; that is for `@lucy/vite` and `@lucy/astro` to solve. With `@lucy/lezer-lucy` 0.7.0, `@lucy/codemirror-lang` 0.7.0, `@lucy/prism` 1.11.0, lucy-vscode 0.7.0, tree-sitter-lucy (tree-sitter-lucy#3), `@lucy/vite` 0.4.3 (which takes liblucy `^0.14.0`; `@lucy/astro` 0.1.2 takes it as it is) and the website (website#33).
- **HTML from the host and refs to a view's elements, from the website port.** Released in liblucy 0.15.0 (liblucy#112, home#18, see [decisions.md](decisions.md)): `set:html={key}` makes a key's value an element's content, unescaped (a string as HTML, a DOM node in the browser as it is), and `ref:name` names an element, given to every host function the machine calls as a third argument, `(context, event, refs)`, and typed in the `.d.ts`. Names with a colon are Lucy's when they start with `on:`, `set:` or `ref:`. With `@lucy/lezer-lucy` 0.8.0 (Lucy's prefixes are a `LucyPrefix` node), `@lucy/codemirror-lang` 0.8.0, `@lucy/prism` 1.12.0 and lucy-vscode 0.8.0, which highlight `on:`, `set:` and `ref:` as keywords, tree-sitter-lucy (tree-sitter-lucy#4, a test: its markup is HTML), `@lucy/vite` 0.4.4 (which takes liblucy `^0.15.0`; `@lucy/astro` 0.1.2 takes it as it is) and the website (website#34, waiting to be merged).

## Known bugs in liblucy

- A top-level `action` or `guard` followed by a `machine { }` block fails to parse ("Unknown top-level identifier" at the machine's first state). Declare them inside the machine instead.
- `lucyc` prints warnings to stdout, where they mix with the compiled output. They do say where they are now (`file:line:column:`), and `compile()` returns them rather than only printing them.
- Kept on purpose for now, marked `// Known bug:` in the source: multi-line comments, tabs and CRLF handling.

## Behind the compiler

- **Syntax support:** lucy-prism and lucy-vscode haven't been checked against the parser since 2021, apart from `event`. The Lezer grammar is up to date as of `@lucy/lezer-lucy` 0.2.0: every valid `.lucy` input in liblucy's tests parses with it. `input` and the spawn block are in all four as of `@lucy/lezer-lucy` 0.3.0, `@lucy/codemirror-lang` 0.3.0, `@lucy/prism` 1.7.0 and lucy-vscode 0.3.0; in lucy-prism and lucy-vscode that is the only part checked.
- **Bundler plugins:** `@lucy/vite` (vite-plugin) is the supported one. The rollup and snowpack plugins target liblucy 0.1 and XState output; they're out of the docs and may be updated later.
- **lucy-repl** targets liblucy 0.2. A playground on the website could use the wasm build directly: it is one `lucy.wasm` with no imports.

## Ideas

Not planned, and not thought through. Each is here so it isn't lost.

### More for views

- Derived values in a view (`{:fullName}`), left out for their cost.
- State and spawned children across the server–browser boundary, so the browser can take over a machine where the server left it, not as it starts. The same question as saving a machine's state.
- A server render that waits for invokes, for data loaded before the HTML is sent.
- Refs on the machine itself (`machine.refs`) for code outside it, and other `set:` names, which are errors kept for later (see the 2026-12 `set:html` and `ref:` entry in [decisions.md](decisions.md)).
- Showing a single spawned machine, and a toggle binding (`class:name={key}`; see the 2026-12 mixed attributes entry in [decisions.md](decisions.md)).
- One declaration file that server and browser code can both check against, without a cast (home#27): how `@lucy/vite` and `@lucy/astro` write and resolve declarations for a module built for both targets.
- Keyed updates of a list made from an array, a list of plain values in a view (`{#each}`), and sending to every machine of a list (see the 2026-12 lists entry in [decisions.md](decisions.md)).

### `system { }`: actors by id

From the maintainer, 2026-11, borrowing from [actordom](https://github.com/matthewp/actordom): a `system { }` block that defines a system of actors, in which an actor is a string id, and a machine can communicate with any actor in the system without holding a direct reference to it.

Nothing about it is designed. What has been done with it in mind:

- **References are opaque in the language.** Lucy code only spawns, sends to, appends and removes a reference; it never reads a machine's state or calls its methods. So a reference could become an id without a `.lucy` file changing.
- **No implicit sender.** A machine says who it is by sending `self`, which is a reference like any other.
- **The context holds no code.** Symbols are given beside the context, never in it (see [decisions.md](decisions.md)), so a context could be sent or saved. It does still hold machine references, which would have to be ids first.

What it would have to answer, none of it decided:

- What goes in the block, and how a machine or a file belongs to a system.
- How an id is made, and whether a machine can be given a known one.
- Who delivers events. A system with its own delivery would fix the known edge where a machine stopped from inside its own transition misses its last notification, and is where sending to a machine that isn't there yet, or any more, gets an answer.
- Who owns an actor's lifetime when anything can address it: the machine that spawned it, as now, or the system.
- Whether a system can span a boundary (a worker, a server), as actordom's does. Symbols are functions and can't cross one.
- How it relates to saving and restoring a machine's state.

