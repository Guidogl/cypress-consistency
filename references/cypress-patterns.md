# Cypress patterns — deep reference

Target: Cypress 12+ (current 13/14 share the idioms). Read this when a SKILL.md rule needs
justification, when migrating an older suite, or when deflaking.

## 1. Migration map: legacy → modern

| Legacy (do not write) | Modern replacement | Changed |
| --- | --- | --- |
| `cy.server()` + `cy.route("POST", url).as(...)` | `cy.intercept("POST", url).as(...)` | removed in 12 |
| `cypress.json` | `cypress.config.js` `defineConfig({ e2e: {...} })` | 10 |
| `cypress/integration/**` specs | `cypress/e2e/**.cy.js` | 10 |
| `Cypress.Cookies.preserveOnce` / `defaults` | `cy.session()` | removed in 12 |
| UI login in every test | `cy.session(id, setupFn, { validate })` | 12 stable |
| `cy.wait(5000)` | `cy.wait("@alias")` / retrying `.should` | always wrong |
| `.then(() => expect(...))` for DOM state | `.should(($el) => expect(...))` | retry semantics |
| `before` for per-test state | `beforeEach` (test isolation resets the page) | 12 default |

## 2. The command queue, precisely

`cy.*` calls enqueue work and return immediately. The test function body runs to completion
*first*; then Cypress executes the queue. Consequences:

```js
// WRONG: runs before any command executes
let token;
cy.getCookie("auth").then((c) => (token = c.value));
cy.request({ headers: { Authorization: token } });   // token === undefined

// RIGHT: stay in the chain
cy.getCookie("auth").then((c) => {
  cy.request({ headers: { Authorization: c.value } });
});

// or alias it
cy.getCookie("auth").its("value").as("token");
cy.get("@token").then((token) => { ... });
```

- Return values of commands are **chainers**; `const el = cy.get(...)` stores a chainer that
  re-queries when chained — it is not a snapshot, and using it like an element is a bug.
- Mixing in real Promises: return the Promise from `.then()` and Cypress awaits it. Don't
  `await` Cypress commands; the queue is not awaitable by design (test code must stay
  deterministic and serial).
- `cy.wrap(value)` brings plain values/Promises into the chain;
  `cy.wrap(fetch(...))` awaits it.

## 3. Retry-ability rules

- **Queries retry** (`cy.get`, `cy.contains`, `.find`, `.its`) together with the assertions
  chained *directly* on them, until pass or timeout (default 4s, `defaultCommandTimeout`).
- **Actions do not retry** (`.click`, `.type`); they run once after actionability checks
  (visible, not covered, not disabled, not animating).
- Only the **last query before the assertion** is retried:

  ```js
  // WRONG: .then breaks the retry chain
  cy.get("li").then(($lis) => expect($lis).to.have.length(3));
  // RIGHT
  cy.get("li").should("have.length", 3);
  // RIGHT (complex, still retried)
  cy.get("li").should(($lis) => {
    expect($lis.eq(0)).to.contain.text("First");
  });
  ```

- `.should(callback)` must be **idempotent and side-effect free** — it may run many times.
- Detached-element fix: perform the re-render-triggering action, then re-query fresh:

  ```js
  cy.get("[data-cy=add]").click();
  cy.get("[data-cy=row]").should("have.length", 2);   // fresh query post-render
  ```

## 4. Network: cy.intercept

```js
// Observe (spy) — keep the real backend
cy.intercept("GET", "/api/items").as("getItems");

// Stub — deterministic data
cy.intercept("GET", "/api/items", { fixture: "items.json" }).as("getItems");

// Dynamic stub / assertion on request
cy.intercept("POST", "/api/items", (req) => {
  expect(req.body).to.include({ sku: "A1" });
  req.reply({ statusCode: 201, body: { id: 99, ...req.body } });
}).as("createItem");

cy.visit("/items");
cy.wait("@getItems").its("response.statusCode").should("eq", 200);
```

- Register **before** the action that fires the request; an intercept added after `visit`
  misses the initial load.
- Routes are matched **last-registered-first**; a later broad intercept can shadow an
  earlier specific one within a test.
- `cy.wait("@x")` yields the interception: assert on `request.body`, `response.statusCode`.
  Repeated calls need `cy.wait(["@x", "@x"])` or `@x.2` style (`cy.get("@x.all")`).
- `times:` option limits how many calls a stub handles; `middleware: true` for shared
  header injection.
- Choose spy vs stub deliberately per suite: stub for UI logic determinism, spy/real for
  smoke and contract confidence.

## 5. Sessions and auth

```js
Cypress.Commands.add("login", (email) => {
  cy.session(
    email,
    () => {
      cy.request("POST", "/api/login", { email, password: Cypress.env("PW") })
        .then(({ body }) => window.localStorage.setItem("token", body.token));
    },
    { validate: () => cy.request("/api/me").its("status").should("eq", 200) },
  );
});
```

- The setup function runs once per unique key per run; `validate` re-checks cached
  sessions and re-runs setup when stale.
- `cacheAcrossSpecs: true` shares it across spec files.
- Keep exactly **one** spec that exercises the real login UI; everywhere else, session.

## 6. Selectors and custom commands

- Priority: `data-cy` → `data-testid` → role/label (`cy.findByRole` via
  `@testing-library/cypress` if the project uses it) → stable semantic CSS. Never
  positional (`nth-child`) or generated class hashes.
- `cy.contains(selector, text)` scopes text matching — prefer it over bare
  `cy.contains(text)` in dense pages.
- Custom commands for *domain verbs* (`cy.login`, `cy.addToCart`), not for wrapping single
  built-ins. Type them in `cypress/support/commands` and keep them chain-friendly
  (return the chain).

## 7. Configuration and structure

```js
// cypress.config.js
const { defineConfig } = require("cypress");
module.exports = defineConfig({
  e2e: {
    baseUrl: "http://localhost:3000",
    setupNodeEvents(on, config) {
      on("task", { "db:seed": (data) => seed(data) });
    },
  },
  retries: { runMode: 2, openMode: 0 },
});
```

- `baseUrl` set once; `cy.visit("/cart")` everywhere — no absolute URLs in specs.
- `cy.task` for Node-side work (DB seeding, reading email inboxes); the browser context
  cannot touch the filesystem or DB directly.
- `Cypress.env()` for secrets via `CYPRESS_*` environment variables — never literals.
- Run-mode retries (≤2) are a flake *detector*, not a fix; investigate anything that
  needs a retry to pass.

## 8. Anti-pattern checklist (review pass)

1. `const x = cy...` or `await cy...` — restructure into chains.
2. Numeric `cy.wait` — replace with aliased intercept waits or assertions.
3. `cy.route`/`cy.server`/`preserveOnce` — migrate (removed).
4. Login through UI in `beforeEach` — `cy.session` + request login.
5. `if`/`else` on DOM state — control app state instead.
6. Assertions inside non-retried `.then` on freshly-rendered DOM — `.should`.
7. Tests reading state left by earlier tests — make each test self-seeding.
8. Asserting nothing after `cy.wait("@alias")` — add status/body assertions.
9. Selectors coupled to styling — introduce `data-cy` attributes in the app.
10. `cy.visit` of a cross-origin URL mid-test without `cy.origin`.
