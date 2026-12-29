# The language, across repos

The full reference is the website's language guide: `repos/website/src/pages/docs/language.md` (https://lucy.spooky.click/docs/language/). This page is the short version, plus the list of every place the syntax is written down, since a syntax change has to reach all of them.

## In brief

```lucy
use './util.js' { log, getUsers, Order }

machine checkout {
  action logIt = log
  guard canPay = :hasFunds

  event pay(Order)
  event delay

  initial state idle {
    pay => canPay => logIt => assign(total, :sum) => paying
    on(delay) => idle
  }

  state paying {
    @entry => action(:showSpinner) => assign(status, 'paying')
    @exit => action(:hideSpinner)
    invoke(getUsers) {
      done => assign(users) => paid
      error => idle
    }
    delay(30s) => idle
  }

  final state paid {}
}
```

- **Keywords:** `use`, `machine`, `state`, `initial`, `final`, `action`, `guard`, `event`, `input`, `assign`, `invoke`, `delay`, `on`, `spawn`, `send`, `append`, `remove`, `clear`, `trim`, `view`, `stop` only before a `(`, and the built-in events `@entry` and `@exit`; `part` in a view's `{part(name)}`, and the attribute prefixes `on:`, `set:` and `ref:` in a view; `each` only in an `append`, and `item` only in the block of the spawn in an `each`. `event` and `input` are keywords only where a declaration can go, so they still work as an event's name in a state. In values, `true`, `false` and `null` are literals, and `self`, `parent`, `event` and `context` start references.
- **References:** an identifier names something from `use`, a named `action` or `guard`, or a machine in the file. A `:symbol` names a function supplied when the machine is created, in the option for its kind (`actions`, `guards`, `assigns`, `delays`, `services`).
- **Machines:** `machine name { ... }`, or top-level states for one unnamed machine. A machine inside a state is a nested state; its states are addressed by dotted path, of any depth (`idle.errored`, `live.b.two`).
- **Transitions:** `event => guard... => action... => target`. No event name means immediate. `delay(200)`, `delay(2s)`, `delay(:fn)` fire after a time; units are `ms`, `s`, `m`. `on(name)` is the long form, for events named like keywords. A transition leaves its state and enters the target, except where the target is inside the state that handles it: `go => live.b` in `live` is internal, so `live` isn't left (no `@exit`/`@entry`, its timers and invoke carry on) and only the state active inside it is. A target written through an ancestor (`live.b` from `live.a`) stays in the nearest state holding both. A target that is the state itself or an ancestor is left and entered again. There's no way to force re-entry on the way to a child.
- **Actors:** `assign(ref, spawn(machine))` keeps a child; `send(ref, event)` and `send(parent, event)` pass events, with the data of the event being handled, or with a value as a third argument: `send(parent, removed, self)`, `send(parent, told, 'hello')`. `parent` is whatever created the machine. `send` takes the key that holds the machine, `send(link, ...)`; `send(context.link, ...)` is an error, so there's one way to write it.
- **Values:** Lucy names values and never computes them. Wherever a value goes (the second argument of `assign`, a line of a spawn's or an invoke's block, the data of a `send`, a view's binding), it is a literal (`'text'` or `"text"` with JavaScript's `\n`, `\t`, `\\`, `\'` and `\"` escapes; a number, `0`, `-1`, `2.5`; `true`, `false`, `null`), a path of any depth (`event.data`, `event.data.user.name`, `context.user.name`, where a name after the first may be missing and the value is then `undefined`), `self`, `parent`, `item` in an `each`, or a function (from `use`, or a `:symbol` in `assigns`) called with `(context, event)`. A guard takes a function, or a key or a path whose value is tested: `guard(event.data.ok)`, and `guard(done)` is `guard(context.done)` when no function is called `done`. `!` is the one operator, on a key or a path in a guard or a view's binding: `guard(!done)`, `hidden={!running}`; not on a function. Arithmetic, comparisons, `&&`/`||`, `?:`/`??`, template strings and calls with arguments are errors that say so: name a host function instead. Guards in a row are their `&&`.
- **Lists:** `append(key, spawn(machine))` adds what it spawns to a list in the context, and `remove(key, value)` stops a machine and takes it out, the value being a path (`event.data`, `context.key`, or deeper). `clear(key)` stops every machine in the list and empties it; `trim(key, 100)` keeps the newest 100 and stops the rest (the count is a whole number above 0, written in the source). `append(key, each(source, spawn(machine) { text = item.message }))` makes and starts a machine per element of an array, in order, the source being a path or a function; `item` is the element in the spawn's block, and functions there are still called with `(context, event)`. Replacing a list is `clear`, then `append`. A list changes only through these four: `assign` to a key that `append` fills is an error, as are `clear` and `trim` of a key nothing appends to. `append`, `remove`, `clear` and `trim` are keywords where an action goes (a named `action` can be one: `action wipe = clear(lines)`), so a state can't be called any of them and be a target; an event can.
- **Stopping a kept machine:** `stop(key)` stops the machine a key holds and sets the key to `null`, as `clear` does for a list: `exit => stop(link) => idle`. The key must be one some `assign(key, spawn(...))` in the machine spawns into; `stop` of a list (use `remove` or `clear`), of a key nothing spawns into, of `context.key` (write `stop(key)`, as for `send`), and of `self`, `parent` or a path are errors. A key that holds nothing is only set to `null`, and what shows it in a view through a path (`{link.state}`) is set again. `stop` is a keyword only before a `(`, so a state called `stop` is still a target and an event can be called `stop`.
- **Inputs:** a named machine declares what its creator has to supply, `input name` or `input name(Type)`; they are keys of its context. An input can have a default, a literal: `input label(string) = 'Untitled'`, `input count = 0`; then a creator may leave it out, and it is optional in the `.d.ts` (typed from the literal when it has no type). A spawn gives inputs in a block, one `name = value` to a line, the value being any of the values above: `spawn(machine) { title = event.data` / `label = 'Clicks' }`. The compiler warns about a same-file spawn that leaves out an input without a default or gives an undeclared one.
- **Symbols at a spawn:** a line in the block that starts with a symbol gives the machine one of its `:symbols`: `:canDelete = :canDeleteTodo` or `:log = log`. The right side is a function from `use` or one of the spawning machine's own symbols, handed over without being called. It is code, and never goes in the context. Same-file machines only.
- **Invoke:** `invoke(fn) { done => a` / `error => b }` runs a function that returns a promise while the state is active. `invoke(machine) { ... }` is a spawned machine that lives as long as the state, so its block also takes a spawn's lines, `name = value` and `:name = function`; what the machine sends its parent, the state handles as its own events.
- **Views:** `view { ... }` in a named, top-level machine is HTML that shows its context: `{key}` as text, `attr={key}` as an attribute, `on:event={name}` to send the machine an event with the DOM event as its data, `{key}` on a list of machines (from `append`) to show their views, and `{part(name)}` where a state's part goes. `view(name) { ... }` in a state is that part, shown while the machine is in the state; a part can show a list of machines too, and a list shows in one place only (a second is a warning). `value={key}` on a `<textarea>` or `<select>` binds its value (a textarea's text, a select's chosen option), on the server too; `{key}` inside a textarea is an error, and a literal `value="..."` on one is its text. A machine whose view is an `<option>` marks itself `selected` when a select it's listed in has its value. A binding is a key, a path from one (`{user.name}`, `{todos.length}`), either negated (`hidden={!running}`), or a literal (`{'text'}`, `hidden={true}`), which is part of the markup; never an expression. A quoted attribute can have bindings in its text, a mixed attribute: `class="cell cell--{status} {focus}"`, `href="/u/{user.id}?tab={tab}"`. Each is a key, a path or a literal (folded in when compiled, so `{'{'}` writes a brace: a `{` in a quoted attribute is always a binding), shown as text is: nothing for `null` and `undefined`, anything else as its string, `true` and `false` as words. A flag is a key holding its modifier or `null` (`assign(focus, 'cell--focused')`). The attribute is always there, its text as written, and is set again as a whole when a key in it is assigned. No `!` in one, and `checked`, `selected`, `indeterminate`, `on:` events and a `<textarea>`'s or `<select>`'s `value` can't be mixed; each is an error that says what to write. In the text, `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&nbsp;` and numeric references are decoded, a lone `&` is itself, and other named references are errors. Attribute names with a colon are Lucy's when they start with `on:`, `set:` or `ref:`, so a plain name is always HTML's; any other prefix is HTML's too (SVG's `xlink:href`), and `set:` with any name but `html` is an error. `set:html={key}` makes a key's value the element's content as HTML, unescaped by design, so it's only for HTML the host trusts: `<pre set:html={highlighted}></pre>`. It takes a key or a path (no literal, no `!`, not mixed), on an element that is empty in the view and isn't void, a `<textarea>` or a `<select>`. A string is the HTML, a DOM node in the browser goes in as it is, `null` and `undefined` show nothing, and the content is set again as a whole when the key is assigned; on the server a value that isn't a string makes `render()` throw a `TypeError`. `ref:name` names an element (`<textarea ref:editor>`; a value is an error, and a name is used once in a machine's view and its parts), and every host function the machine calls with `(context, event)` (actions, guards, assigns, delays, services) gets the machine's refs third: `focusEditor(context, event, refs)` calls `refs.editor.focus()`. Each machine, one in a list too, has its own refs; a ref in a part is `null` while the part isn't shown, and every ref is `null` on the server. The `.d.ts` types them as `CellRefs`, each element's DOM type or `null`. A machine that names no refs calls its functions with `(context, event)` only. `clear`, `trim` and an `each` change a shown list's nodes as `append` and `remove` do. Whitespace follows JSX's rule; `<!-- -->` comments are dropped.
- **Comments:** `//` to end of line.
- **Events:** a named machine can declare its events, `event name` or `event name(Type)`, where the type is that of `event.data`. A type is a single name, built into TypeScript or imported with `use` (then left out of the JavaScript import). Declarations are optional; with them the compiler warns about undeclared and unhandled events, and the `.d.ts` gets the machine's event types. Not allowed at the top level, in a file's unnamed machine, or in a machine nested in a state. There is no other type syntax.

## Where the syntax lives

| Place | What it is |
| --- | --- |
| `repos/liblucy/src/core/parser/` | The real grammar: a hand-written parser. `keyword.c` lists the keywords; one file per construct. |
| `repos/liblucy/test/snapshots/` | An `input.lucy` and `expected.js` per feature. |
| `repos/lezer-lucy/src/lucy.grammar` | Lezer grammar, used by codemirror-lang. Tests in `test/*.txt` (`npm test`). |
| `repos/codemirror-lang/src/lucy.ts` | Highlighting tags and completion on top of the Lezer grammar. |
| `repos/lucy-prism/lib/lucy.js` | Prism grammar (regex based). The website highlights with it. |
| `repos/lucy-vscode/syntaxes/lucy.tmLanguage.json` | TextMate grammar for VS Code. |
| `repos/tree-sitter-lucy/grammar.js` | tree-sitter grammar, for Helix, Neovim, Zed and other tree-sitter editors, with an external scanner (`src/scanner.c`) for the `=>` that starts a line. Queries (Helix's capture names) in `queries/`. Tests in `test/corpus/` (`npm test`). |
| `repos/website/src/pages/docs/language.md` | The reference people read. |
| `repos/website/src/examples/` | Home page examples; the `.js` files are real `lucyc` output. |

liblucy's parser is the authority. The others were last brought in line with it in 2021, so check each against the parser rather than assuming they agree.
