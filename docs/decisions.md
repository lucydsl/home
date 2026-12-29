# Decisions

Choices that shape more than one repo, newest first. Add an entry when one is made; don't rewrite old ones, add a new entry that supersedes them.

## 2026-12: `is(state)` tests a state, the machine's own or a kept machine's; `aria-` and `data-` attributes write booleans as words

The updated website port found the case the actors entry left open. The playground's tab bars are machines kept in keys and the panels are the parent's, so each tab state assigned every tab's class and `aria-selected` as literals (4 states × 8 assigns for the output tabs), sent the parent a `showX` event, and the parent kept six `hideX` flags. That event comes after the current one, so going to a problem's line had to show the panel itself before placing the caret. No binding could ask which state a machine is in; `{link.state}` shows it as text but can't test it.

**`is(state)`** is true while the machine is in that state, `is(key, state)` while the machine kept in `key` is. It goes where a guard's test or a binding goes: `guard(is(outputTabs, run))`, `aria-selected={is(js)}`, `hidden={!is(sourceTabs, lucy)}`.

- **It names a state; it computes nothing.** `!` is allowed, as on a key; nothing else. A nested state is its dotted path (`is(live.compiling)`), and `is` of a parent state is true in any of its children.
- **Bindings follow it.** A binding with `is` is set again when the state changes, a kept machine's too, so the parent's view is current by the time its next event runs.
- **Only a machine kept in a key** (`assign(key, spawn(x))`), not a list, which has no one state. A key holding nothing makes it false. The state must exist: for a same-file machine an unknown name is a compile error.
- **On the server** it reads the machines as they render, so the HTML matches.
- **Not a mixed attribute's modifier:** in quoted text a boolean is a word, so `class="tab {is(js)}"` is an error that says so. Style the state the attribute already says (`[aria-selected=true]`) or keep a flag; a `class:name={...}` toggle is not added.
- XState calls these `matches` and `stateIn`; Lucy's one name covers both, and reaching into a kept machine is Lucy's own.

**`aria-*` and `data-*` attributes write `true` and `false` as words,** as React does, since they're strings (`aria-selected="false"` means something; a missing one may not). Other attributes keep the HTML rule: `true` is present and empty, `false` removes it. A small break: `data-open={true}` was `data-open=""`.

**Not added:** tags on states, and testing a machine in a list.

## 2026-12: A factory's first type argument says which side it's on: `createCell<'ssr'>()`

The website port (home#27) left server code with two casts: `createCell({ context } as never).start() as unknown as CellServerMachine`. A `.lucy` module is compiled twice (the browser's machine has `dom` and `nodes`, the server's `render()`, and with hydration the browser's factory requires `hydrate`), but TypeScript checks the import once, against one `.d.ts`, and can't know which side the calling code is on. The call says it, in the types only.

- **Each factory's first type parameter is the side,** `'dom' | 'ssr'` (the compiler's target names), before `TContext` and `TEvent`. The options and the machine type follow it: `createCell<'ssr'>(...)` takes no `hydrate` and returns `CellServerMachine`.
- **The default is `'dom'`,** so browser code is unchanged.
- **A string literal, not an imported type,** since a module's declarations stand alone.
- **Types only:** nothing at run time, in the plugin or the bundler. Nothing checks the side is right; it replaces a cast with one honest word.
- **A break, accepted before 1.0:** `createCell<MyContext>()` becomes `createCell<'dom', MyContext>()`. With a side given, the context isn't inferred from what's passed (TypeScript infers all type arguments or none), so its keys are typed as declared, as for a partial context.
- **For now:** chosen as the simplest thing that removes the casts; it can be revisited if a better shape turns up.

## 2026-12: Astro slots are context keys, shown with `set:html`

The website port (home#28) wanted a small machine around the mobile menu, wrapping the sidebar Astro renders, but `@lucy/astro` ignored slots. Lucy gets no `{slot}` of its own: it would do what `set:html` (home#18) already does, and only one host has slots. It's the integration's job, as components are.

- **`@lucy/astro` passes each slot in as a context key:** the default slot as `children` (Astro's own name for it), a named slot as the key of its name (`slot="footer"` is `footer`). A prop with a slot's name is an error that says so, so neither wins quietly.
- **The view places it with `set:html`:** `<nav set:html={children}></nav>`. On the server the slot's HTML is written there; with hydration the browser keeps those nodes, islands inside them included; without hydration the plugin passes the same HTML in the browser and `set:html` puts it back.
- **A machine that doesn't use the key** ignores the slot, as before.
- **Not covered:** machines in Markdown. The site's Markdown step runs outside Vite and can't import a `.lucy` file; that stays with the site.

## 2026-12: `send` to a list sends to every machine in it

The website port (home#28) has a notebook whose "Run all" sends `run` to every cell, done with a loop in JavaScript. `send(key, event)` took a key holding one machine; now the key can hold a list (filled by `append`), and the event goes to every machine in it: `runAll => send(cells, run)`.

- **The same syntax.** The compiler knows whether a key holds one machine or a list, so there's no new keyword.
- **In list order, over a copy** of the list taken when the `send` runs, so a machine removed, or one appended, while it goes out is neither skipped nor sent twice.
- **The data is as for one machine:** the data of the event being handled, or a third argument (`send(cells, run, self)`).
- **A reply comes in order.** A machine that sends to its `parent` while this goes out is queued, as the parent handles one event at a time.
- **An empty list** sends nothing.
- **Not decided, on purpose:** sending to some of a list (that's a filter, which is computing), and machines the page hydrated that aren't in a list (adopting them, also from home#28).

## 2026-12: Independent parts are actors, not parallel states; a view shows a machine kept in a key

The website port (home#26) wanted parallel (orthogonal) states: a cell's run lifecycle alongside its editor's focus, the playground's two tab groups alongside its compile flow. Only one of each could be states, so the rest became context flags combined by host functions (six per tab group).

**No parallel states.** What regions give over actors is convenience: one shared context, every region getting each event without forwarding, and testing another region's state. They also bring their own semantics (region order, an event two regions handle, entry and exit across regions, a region's final state), which is the growth Lucy avoids. An independent part is a machine of its own: the parent spawns it into a key, it holds its own states and context, and talks to the parent with `send`.

**A view shows a machine kept in a key.** What stopped that in the port is that a view could show a list of machines but not one machine in a key. Now `{key}`, where some `assign(key, spawn(machine))` spawns into the key, shows that machine's view, as `{key}` does for a list:

- **The machine has a view,** or it's an error, as for a list.
- **It shows in one place,** in the view or a part; a second is a warning, as for a list.
- **Assigning another machine to the key** puts its view where the old one was; `stop(key)` takes it out, and a key holding nothing shows nothing.
- **On the server** the machine's `render()` is written in place, and with hydration the browser takes it over where it is, as for a list's machines.
- The child's own events (`on:click` in its view) go to the child, so nothing is forwarded through the parent.

**Not decided, on purpose:** a way for the parent to test which state a kept machine is in (for a guard or a class). The child owns its markup, or can send the parent an event when it changes; this waits for a case that needs more.

## 2026-12: `@entry` runs wherever the machine starts, server included

The website port (home#23) found that the ssr target runs the initial state's `@entry` when it starts the machine to render it, so start-up that needs the browser (localStorage, the address, an editor) throws there. That's by design: a machine starts the same way everywhere, and the server is a fine place for setup. Lucy adds no `@hydrate` entry and no built-in `guard(server)`. Code that must only run in the browser is the host's to guard, with its own guard function (`inBrowser = () => typeof document !== 'undefined'`) or an event the page sends after hydrating.

## 2026-12: A view shows HTML from the host, and host functions get the view's elements, through `set:html` and `ref:`

A view showed only text, so the website port (home#18) had no way to show what the host makes that isn't text (Prism-highlighted code, an SVG diagram) and no way for a host function to reach the view's own elements (focus the editor after a reset, scroll a log to its end, restart an animation). Every interactive part of the site hit it. The workarounds were patching the server's HTML as a string, walking the DOM from `event.target` or `document.querySelector` (wrong with two machines on a page, or no event), and CSS tricks. Both additions only pass things between the view and the host: nothing is computed in Lucy.

**Names with a colon are Lucy's.** `on:` was the only one; `set:` and `ref:` join it, so a plain name is always plain HTML and can't clash with an attribute a custom element has. Other prefixes pass through as HTML, as SVG's `xlink:href` must. `set:` with any name but `html` is an error, kept for later.

**`set:html={key}`** (the name Astro uses) makes the key's value an element's content, unescaped.

- **A key or a path,** as any binding; no literal (that would be markup, so write it in the view) and no `!`. Not in a mixed attribute.
- **The element is empty** in the view; children are an error. Not on a void element, nor on a `<textarea>` or `<select>`, whose content is their `value`.
- **The value:** a string is the HTML; in the browser a DOM node is put in as it is (an SVG from a layout function), so host-made nodes need nothing of their own; `null` and `undefined` show nothing. On the server it must be a string, and anything else is an error from `render()`.
- **Set again as a whole** when the key is assigned, as other bindings are. With hydration the browser keeps what the server rendered until then.
- **Not escaped, by design:** the host says the HTML is safe. The docs say so plainly.

**`ref:name`** names an element, and every host function the machine calls with `(context, event)` gets the machine's refs as a third argument: `focusEditor(context, event, refs)` with `refs.editor.focus()`.

- **A name, not a binding:** `<textarea ref:editor>`; a value is an error. A name is used once in a machine's view and its parts.
- **Each machine has its own refs,** so two machines on a page don't mix them up, and a function needs no event to find one. A machine in a list has its own, not its parent's.
- **A ref in a part is `null`** while the part isn't shown, and every ref is `null` on the server.
- **The declarations name them,** so `refs.editor` is typed.
- **Not decided, on purpose:** refs on the machine itself (`machine.refs`) for code outside it, and passing the machine instead of its refs. Refs as an argument is the narrowest that covers the port.

## 2026-12: Mixed attributes, stop(key), and declarations that fit how machines are made

Three gaps the website port found. About a dozen host functions only built class strings (home#29). A machine couldn't stop the one it kept in a key without spawning another into it (home#30). And the `.d.ts` wanted every key a machine ever assigns in the context it starts with, had no defaults for its type arguments, and had nothing to name a server machine with (home#27), which cost about six `as unknown as` casts.

**Mixed attributes (home#29).** A quoted attribute can have bindings in its text: `class="cell cell--{status}"`, `href="/docs/{page.slug}"`.

- **What goes in the braces:** a key, a path from one, or a literal, as anywhere else in a view. This is naming values in text, not computing: no operators, no calls, and no logic about whether a part is there.
- **A part shows as text does:** null and undefined show nothing, and anything else is its string, so `true` and `false` show as words. A flag that adds a modifier is a key that holds the modifier or null: `focus => assign(focus, 'cell--focused')`, `blur => assign(focus, null)`, with `class="cell {focus}"`. The attribute is always there, its text exactly as written around the parts: no spaces are trimmed or collapsed.
- **No `!` in one.** `{!open}` gives true or false, which would show as the word. That's an error that says so: bind the whole attribute instead (`hidden={!open}`).
- **A literal is folded into the text** when compiled, so `{'{'}` writes a brace. Before this a brace in a quoted attribute was kept as it was, so a value with a brace in it now needs that.
- **Updated per key, as a whole.** When a key in the attribute is assigned, the attribute is set again from the context, right after the assign (after the run, for a run), as any binding is. Nothing is compared or cached. On the server it is part of `render()`'s string; with hydration the browser keeps what the server rendered and sets it again on the next assign.
- **Not on booleans or form values:** `checked`, `selected`, `indeterminate`, an `on:` event, or `value` on a `<textarea>` or `<select>` can't be mixed. Each is an error that says what to write. On other elements `value` is set as the property, as a bound one is.
- **Not decided, on purpose:** a toggle binding (`class:name={key}`, also suggested in home#29). A key holding the modifier or null covers flags for now, and a toggle is a second way to do the same thing.

**`stop(key)` (home#30).** An action that stops the machine kept in a key, like `clear(list)` for a list.

- **It stops the machine and sets the key to `null`,** so nothing holds a stopped machine. A key that holds nothing is fine: it's then only set to null.
- **The key holds one machine:** some `assign(key, spawn(...))` in the machine spawns into it. A key that `append` fills is an error that points at `remove` and `clear`; so is a key nothing spawns into (the machine didn't make what's in it), `stop(context.key)` (write `stop(key)`, as for `send`), and anything that isn't a key (`self`, `parent`, `event.data`).
- **The view:** a view can't show a single spawned machine yet, so nothing is taken out. What shows the key through a path (`{link.state}`) is set again, as after an assign.
- **`stop` is a keyword only before a `(`**, unlike `clear` and the other list operations, as a state called `stop` is common enough (a traffic light's) to keep as a target. An event can still be called `stop`.
- **Not decided, on purpose:** whether `assign(key, value)` over a key holding a running machine should be an error, as assigning over a list is. It would be the consistent rule, but it waits for the port to show whether it's needed.

**Declarations (home#27).**

- **The context a machine is given is partial.** `TContext` is still the type of the whole context, but the `context` option is `Partial<TContext>` and the machine's inputs: `createClock({ context: {} })` type-checks, and inputs without a default are still required. When the whole context is given, its type is inferred from it; when only part is, each key is `any`, unless `TContext` is given as a type argument.
- **Every type parameter has a default,** the same as its constraint, on the options and the machine as on the factory, so `CellMachine` can be named bare: `const cells: CellMachine[]`.
- **A machine with a view also has a server type,** `CellServerMachine`, with `render()` in place of `dom` and `nodes`, in the declarations for every target (for `ssr` the same as `CellMachine`). The `ssr` target's own declarations already had `render()`. The trouble is `@lucy/vite` writing the browser's declarations for a module that's also built for the server, which no single `.d.ts` can type both ways. With the server type, the server code still casts, `as unknown as CellServerMachine`, since neither type fits the other, but it names a type that follows the machine.
- **Not decided, on purpose:** declarations a module built for both targets can be checked against on both sides, without a cast. That's a question of how `@lucy/vite` and `@lucy/astro` write and resolve declarations, not of the compiler.

## 2026-12: A transition to one of a state's own children is internal

The website port (home#21) had `go => live.b` handled by `live`, and the compiler left `live` and entered it again on the way, so `live`'s `@entry` ran each time, its timers restarted and its invoke began again. The playground moved its start-up out of `@entry` to get around it. Released in liblucy 0.13.0 (liblucy#107).

- **Internal for proper descendants.** When the target is inside the state that handles the transition, that state isn't left: its `@exit` and `@entry` don't run, and its timers and invoke carry on. Only the state active inside it is left, then the target is entered. This is SCXML's `type="internal"`, and XState v5's default (`reenter: false`), the conventional statechart answer.
- **Through an ancestor too.** A target written through an ancestor (`live.b` from `live.a`) stays in the nearest state that holds both the source and the target.
- **Self and ancestor targets still re-enter.** A transition to the state itself, or to one of its ancestors, leaves it and enters it again, as in SCXML.
- **Dotted targets of any depth,** `live.b.two`. The parser had read only one dot, though the rest of the compiler took any.
- **Not decided, on purpose:** a way to force re-entry on the way to a child ("leave and enter `live`, then go to `live.b`"). There is none now. A `reenter`-like form could come later, when something needs it.

Also from the port (home#32): **`send` takes the key that holds the machine,** `send(link, ...)`, and `send(context.link, ...)` is an error that says so, rather than a second accepted spelling, so there is one way to write it. A machine named by any other path (`event.data`, `context.a.b`) can't be sent to.

## 2026-12: A list is emptied, trimmed and made from an array by operations, like append

The website port (home#19, home#25) kept a "generation" machine for every list it had to replace (a machine, a handshake, a key and two actions each), lost its log's cap, and filled each list from an array with a loop of a state, an index and three host functions. Assigning a list was no answer: the view didn't follow, and the old machines kept running. Lists stay operations in the language, so the compiler knows each change to a list and makes exactly that change to the view, and the machine still owns everything in its lists.

- **`clear(key)`** stops every machine in the list, takes their views out, and leaves the list empty.
- **`trim(key, 100)`** keeps the last 100, the newest, and stops and takes out the rest. The count is a positive whole number, a literal: a value named, not computed, so it fits "Lucy names values". It is for logs with a cap; dropping the oldest one at a time (`shift`) was turned down, as it needs a host function to know when.
- **`each(source, spawn(machine) { ... })`** makes one machine per element of an array, and goes where a spawn goes in `append`: `append(problems, each(context.diagnostics, spawn(problem) { text = item.message }))`. `append` still takes only what spawns, so nothing gets into a list that the machine didn't make. The source is a value that isn't a literal: a path (`context.items`, `event.data`) or a function from `use` or a `:symbol`.
- **`item` is the element**, in the block of the spawn in an `each`, and only there: `item`, or a path from it, `item.message`, as `event.data` is a path from the event. A reserved name, like `self`, `parent` and `event`, rather than a name the source binds (`each(d in diagnostics, ...)`), which would be new syntax for one place. Functions in the block are still called with the context and the event, not the element: an array whose machines need more than its fields is shaped in the host first.
- **No index.** What a machine needs from its place in the array, the host puts in the element.
- **Replacing is `clear` then `append`:** `compiled => clear(problems) => append(problems, each(...))`. No replace form and no assign of a list: one way to empty a list, and the old machines stopped, always. An `each` that runs again adds again.
- **Misuse is an error:** `assign` of a value to a key that `append` fills (it would leave the machines running and the view as it was: use `clear`), and `clear` or `trim` of a key nothing appends to.
- **The view follows each, on every target:** the DOM takes out or adds exactly the machines' nodes; `render()` on the server renders the list as it is, so a list made from an array as the machine starts is in the HTML; with hydration the list is made again in the server's place, as before.
- **Not decided, on purpose:** keyed updates (an array that changes keeping the machines whose element is the same, instead of new ones), a list of values in a view with no machine per element (`{#each}`), mixed kinds of machine in one `each` (a machine whose states are the kinds does it today), and sending to every machine of a list. Each waits for a real need.

## 2026-12: Lucy names values; it never computes them

The website port (home#24) needed about 300 one-line host functions, most of them constants, negations, or one field of the event. Expressions would remove them, but a language with operators keeps growing until it is a general-purpose one, which Lucy is not meant to be. The line is drawn at computing: Lucy can name any value, and the host computes.

- **Literals are values:** strings, numbers, `true`, `false` and `null`, wherever a value goes: an assign, a spawn or invoke block, a view binding. This revises "no literals" in the spawn input entry and "values are keys" in the views entry.
- **Paths are references:** `event.data.done`, `context.user.name`, as deep as needed. Still a reference, never a call.
- **Inputs can have a default,** a literal only: `input label(string) = 'Untitled'`.
- **`!` is the one operator,** on a key or path in guards and bindings: `guard(!done)`, `hidden={!running}`. Negation is a view of a boolean, not a computation, and it was the commonest host function.
- **No other operators, ever:** no arithmetic, comparisons, `&&`/`||`, template strings, or calls with arguments. Those stay in the host, named.
- **Other needs are met by structure, not expressions:** counting through an array is a list made from an array (home#25), and a class built from keys is a mixed attribute (home#29), keys in text with no logic.

## 2026-11: Views, compiled to the exact DOM changes

A machine can hold a view. The compiler knows every place a key is assigned and every state, so it emits the DOM change for each, with nothing compared at run time. Prototyped in local repos, then built in liblucy#97.

- **A view belongs to the machine:** `view { }` in a top-level, named machine. A state's markup is a part, `view(name) { }` in the state, placed where the view has `{part(name)}`, made the first time and kept.
- **Values are keys, never expressions.** `{key}`, `attr={key}`. Derived values (`{:fullName}`) were considered and left out for now, for the code they'd cost.
- **Events are `on:event={name}`,** any DOM event, unambiguous; JSX's `onClick` and the like were considered and turned down. The DOM event is the Lucy event's data. `preventDefault` is up to an action.
- **The template is a fragment, cloned** (as Solid does), so a view needn't have one root element. `machine.dom` is the fragment and `machine.nodes` its top-level nodes.
- **The DOM changes right after the assign** of the key it shows, as if it were a hidden action. A run of assigns updates once, after the run.
- **Where the view runs is a compile-time target,** `dom` or `ssr` (`render()`, a string). Hydration is an opt-in compile option for both sides, `--hydrate`, so that without it there is no code for it and with it a machine that hydrates has no template: no output carries another's code. A machine the module spawns still builds its own view, as it can be made after the page loads.
- **Assigns in runs.** Two or more assigns in a row copy the context once; each sees the ones before it; a throw leaves none of them. One assign alone stays inline, as it's shorter.
- **Frameworks get components from their plugin, not the compiler.** `@lucy/vite`'s `components` option appends `export { createGreeter as Greeter }` and a props-typed declaration; the compiler knows nothing of it. Making props the factory's options (`context={{...}}`) was turned down as worse to write.
- **The Astro integration is its own repo,** lucydsl/astro, like the other integrations.
- **Not decided, on purpose:** state and spawned children across the server–browser boundary (the server renders the machine as it starts, and the browser starts it again), which is the same question as saving a machine's state.

## 2026-11: An invoked machine is a spawned machine scoped to a state

`invoke` was two features under one word, and the machine one had fallen behind `spawn`: it couldn't be given inputs or symbols.

- **One block.** The invoke's block holds its transitions and, for a machine, the lines of a spawn's block: `name = value` and `:name = function`. They can't be confused, as transitions use `=>`. The nested form, `invoke(spawn(x) { ... }) { done => ... }`, was turned down.
- **One mechanism.** The compiler creates an invoked machine with the code that creates a spawned one, so the checks on inputs and symbols apply to both.
- **Events from the machine are the state's own.** What it sends its parent is handled by ordinary transitions of the state. Only `done` is in the block.
- **Invoked functions are unchanged.** They compile to short code, and are the shorthand for running an async function while a state is active.
- **Not decided, on purpose:** what a machine finishes with (`done` from a machine has no data), and whether the state can send to the machine it invoked.

## 2026-11: Code and data stay separate, and both are given in Lucy at the spawn

A machine's context is data; its `:symbols` are code. Putting functions in the context, so that a symbol named a context key and the `actions`/`guards`/`assigns`/`delays`/`services` options went away, was considered and turned down.

- **Why separate:** so that a machine's state can one day be saved and restored, as XState's can, which needs a context that holds no functions. The split came from XState, whose options the old compiler filled, but XState 5 keeps it for this reason, and the code belongs to a kind of machine while the context belongs to one instance.
- **The language comes first.** What a spawned machine needs is said in Lucy, where it is spawned, not through an option that JavaScript passes. A JavaScript-side API is never the primary way to do something; at most it is what the root machine's host can't avoid.
- **Syntax:** in a spawn's block, `name = value` is an input and `:name = function` is a symbol. The sigil is the difference, on the page.
- **No kind on the line.** The compiler knows whether the spawned machine uses the symbol as a guard, an action or anything else, so the line doesn't say.
- **Passing on is explicit.** A machine gives a child one of its own symbols by naming it, and that symbol is then one its own creator has to supply. Nothing reaches a child that a line didn't give it.
- **Same-file machines only**, as the compiler has to see how the symbol is used.

## 2026-11: Lists of machines are operations in the language

To keep more than one spawned machine, a machine uses `append(key, spawn(machine))` and `remove(key, value)`, not a function that builds the list in JavaScript.

- **A list, not a map.** Removal is by reference: the child sends `self`, and the parent removes `event.data`. A map keyed by id would need a key at every spawn.
- **No broadcast.** `send` goes to one machine; sending to a list waits until something needs it. The host reads the list and sends to its machines directly.
- **`append` takes a spawn only**, so the machine always owns what is in its lists, and `remove` only stops what the list holds.
- **A finished machine stays** in the list until it is removed.
- **`append` and `remove` are reserved where an action goes.** A state can't be called either and be a target; an event can.
- **Known edge:** a child that tells its parent it is removed from inside its own transition can be stopped mid-transition, which clears its listeners before its last notification. A system that delivers messages itself would fix this.

## 2026-11: A machine has only what it names; spawn input is a block of references

Decided ahead of building input for spawned machines (the roadmap's actor work):

- **Nothing passes from a parent to a child implicitly.** A machine has what its own `machine { }` block names, and whoever creates it supplies that. A parent's actions and guards don't reach the machines it spawns. The compiler has one interface per machine for this (liblucy#85), and warns about a child that needs options nothing supplies.
- **A child may know its parent's event names.** `send(parent, event)` treats the parent as an interface: any machine that accepts those events can be the parent, and so can the host, through the `parent` option.
- **Input is declared like events:** `input name(Type)` in the machine's block, with the type optional and passed through to TypeScript. Inputs are the machine's initial context, which revises "context gets no declaration" for these keys only.
- **It is supplied in a block after the spawn,** one `name = value` per line, no commas: `spawn(todoItem) { title = event.data }`. `=` and not `:`, which is the symbol sigil.
- **A value is a reference, not an expression:** `event.data`, `context.name`, `self`, `parent`, or a function (from `use` or a `:symbol`) called with `(context, event)`. No operators, literals or deeper paths; those can be added later.
- **No implicit sender.** A parent learns which child sent an event from the event's data, which a data argument for `send` will supply (`send(parent, removed, self)`).
- **Warnings, not errors,** for a spawn that omits a declared input or passes an undeclared one, as with events.

## 2026-11: A machine is an actor: one event at a time, with a queue

A running machine is treated as an actor, and the work on actors (parent references, input for spawned machines, invoke) builds on that. The first piece is the mailbox:

- **Run to completion.** An event sent to a machine during a transition is queued and handled afterwards, in order.
- **Synchronous, not a microtask.** The outermost `send` drains the queue before it returns, so the API is unchanged: `machine.send('x'); machine.state` still works.
- **Only where it can matter.** The queue is emitted for machines that call code they don't own during a transition. A machine without one keeps the old behaviour when a listener sends during a notification: the nested send runs at once.
- **Not decided here:** dropping events sent after `stop()`, which would change every machine's output.
- **Actor references stay opaque in the language.** Lucy code only does `send(ref, event)`, so a reference could later be an id resolved by a system instead of an object.

## 2026-11: Declarations are always on, and TypeScript is a second output format

Making the `.d.ts` opt-in (`--experimental-dts`, `dts: true`) was a mistake: types are the reason to declare events, and nobody is worse off for having the file. From liblucy 0.7:

- **No option.** `lucyc` writes the `.d.ts` beside whatever it writes, and `compile()` always returns `{ js, dts }`. `--experimental-dts` and `dts: true` are accepted and ignored. The C API's `lucy_result_set_options` is gone.
- **JavaScript stays the default.** It runs anywhere with no build step, and the snapshots keep it readable.
- **TypeScript is a format, not a replacement.** `lucyc --ts` and `compile(source, name, { format: 'ts' })` give one `.ts` module with the types inline, for projects that want a single file to check in or run directly. It is typed at its exports and uses `any` inside, under `// @ts-nocheck`; see [output.md](output.md).
- **The Vite plugin writes `toggle.lucy.d.ts`**, on by default (`@lucy/vite` 0.2.0). TypeScript finds that name for `import './toggle.lucy'` with no configuration; `toggle.d.lucy.ts` needs `allowArbitraryExtensions`.

## 2026-11: Vite is the one supported build tool

`@lucy/vite` (vite-plugin) is the only build tool plugin that is documented and kept up with the compiler. It is written for Vite 8's Rolldown: a `transform` hook with a hook filter for `.lucy` ids, so other modules never reach the plugin, and it still works back to Vite 6.3. The Rollup and Snowpack plugins are left as they are, out of the docs; they may be updated later.

## 2026-11: Typed events are declared per machine, with a type name for their data

A machine declares its events with `event name` or `event name(Type)` (liblucy#80). This settles the open questions in the roadmap's typed-events idea:

- **Per machine, not per file.** Declarations go in a `machine { }` block and cover that machine and the machines nested in its states. They aren't allowed at the top level, so nothing depends on a file's unnamed machine, which may be removed.
- **The payload stays under `event.data`.** An event's type is the type of its `data`, so the JavaScript and `send({ type, data })` are unchanged. Sending a DOM event straight in as the event isn't a goal.
- **Types are passed through, not parsed.** A type is one name: built into TypeScript, or imported with `use`, in which case the JavaScript leaves it out of the import and the `.d.ts` imports it with `import type`. Anything richer is named in a `.ts` file. There is no `use type`.
- **One type per event name** within a machine, since whoever sends an event doesn't know what state the machine is in.
- **Warnings, not errors**, for transitions on undeclared events and declared events no state handles, so a machine can be annotated gradually. A machine with no declarations isn't checked.
- **Context gets no declaration.** The `.d.ts` instead checks that the `context` passed in can hold what `assign(key)` stores from an event's data.

## 2026-11: The site is at lucy.spooky.click

The project no longer holds lucylang.org, so that domain should appear nowhere: not in readmes, package metadata, docs or install scripts. The site is https://lucy.spooky.click/, and the install script is https://lucy.spooky.click/install.sh.

## 2026-11: The website is Astro, on a Cloudflare Worker, styled with Tideway

The site moved from Eleventy to Astro and is served as a static-assets Worker. Pushing to `main` deploys; pull requests get previews. Its CSS follows [Tideway](https://tidewaystyle.com/): tokens, semantic colour roles, flat BEM. The design ("a statechart, printed at night") is described in the website's readme.

## 2026-11: The VS Code extension publishes from CI too

lucy-vscode's `release.yml` runs `vsce publish --oidc` on a `v<version>` tag. The `lucylang2` publisher has a trusted publishing policy for that repository and workflow file, so, as with npm, there is no token to keep (Azure DevOps PATs are retired on 2026-12-01 anyway). First used for 0.2.0.

## 2026-11: Publish to npm from CI, with trusted publishing

The four published packages (`@lucy/liblucy`, `@lucy/lezer-lucy`, `@lucy/codemirror-lang`, `@lucy/prism`) publish from a `release.yml` workflow in their repo when a `v*` tag is pushed. npm trusts that workflow file in that repo (OIDC), so there are no tokens. The workflow's filename and the repo are fixed on npmjs.com: renaming either breaks publishing until the trusted publisher is deleted and added again there.

## 2026-11: Build wasm with wasi-sdk, not Emscripten

The wasm module is built with a pinned wasi-sdk and loaded by a small hand-written loader, giving one `lucy.wasm` with no imports and no generated glue code. Emscripten's toolchain is large, its output changes between versions, and the compiler needs none of what it provides beyond libc. Merged as liblucy#78.

## 2026-11: Compile to plain JavaScript, not XState

Up to 0.5.x the compiler emitted XState machine configs. It now emits self-contained JavaScript (see [output.md](output.md)): no dependency, only the code a machine needs, readable output, short stack traces. This is a breaking change for users and is why the next release is 0.6.0. The API was renamed with it: `compileXstate` became `compile`.

## 2026-11: One arena per compile; the library never prints

In liblucy, everything a compile allocates comes from one arena freed at the end, there are no mutable globals, and the library reports errors and warnings as diagnostics on the result instead of printing. The public C API is `src/core/lucy.h`. Details are in liblucy's `src/README.md`.

## Standing

- **liblucy's parser is the authority on syntax.** Grammars elsewhere follow it.
- **Compiler output is covered by snapshots.** Changing it is always deliberate.
- **License:** BSD-2-Clause.
