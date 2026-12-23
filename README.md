# The navigation layer

The browser side of Thias: a chat box you drop into an existing web app, so people can ask for what they want instead of hunting through menus.

You type "show me last month's invoices". Your backend turns that into a short list of steps, and this library runs them on the page: go here, click this, type that, highlight the thing you asked about.

The planner is not in this repo. You bring the model and the server. What's here reads the page, checks each step, carries it out and draws the chat UI.

## What's in it

| File | Job |
|---|---|
| `PageSnapshot` | Summarises the visible page as JSON (headings, table columns, buttons, links, form labels) so a model doesn't need raw HTML |
| `NavigationExecutor` | Runs a plan step by step: `navigate`, `click`, `input`, `waitFor`, `highlight`, `clickRow`, `askUser` and a few others |
| `SafetyLayer` | Checks every step before it runs |
| `GraphManager` | Holds a map of the app's pages and which clicks are allowed on each |
| `RouteObserver` | Notices route changes in single-page apps |
| `LinkCrawler` | Collects internal links so the map can grow |
| `ui/` | A Cmd/Ctrl+K palette and chat widget in a Shadow DOM, built with Preact |

## Running it

It isn't on npm yet, so build it from source:

```bash
git clone https://github.com/sid-vj/thenavigationlayer.git
cd thenavigationlayer
npm install
npm run build
```

Then give the UI a runtime. This one has a hard-coded plan in place of a model, which is enough to watch it work:

```ts
import { UIManager, NavigationExecutor, SafetyLayer, GraphManager, type ChatRuntime } from '@thias/navigation';

const client = {
    get: async (_url: string) => ({}),
    post: async (_url: string, _body: unknown) => ({}),
};
const events = { track: (name: string, props?: Record<string, any>) => console.log(name, props) };
const executor = new NavigationExecutor(new SafetyLayer(new GraphManager(client)), events);

const runtime: ChatRuntime = {
    auth: { getPublicKey: () => null },
    client,
    // Replace with a call to your own planner.
    fetchIntent: async () => ({
        plan: [
            { id: '1', action: 'answer', text: 'Here is the export button.' },
            { id: '2', action: 'highlight', selector: '[text-match="Export"]' },
        ],
    }),
    executePlan: (steps, query) => executor.executePlan(steps, query),
    track: events.track,
    onAgenticLoop: null,
};

new UIManager(runtime).mount(); // then press Cmd/Ctrl+K
```

## What the safety layer does and doesn't do

Read this before pointing it at anything that matters.

- Unknown actions are rejected.
- Navigation to another origin is blocked.
- A `click` on a CSS selector only runs if your page map allows it.
- A `click` by visible text (`[text-match="..."]`) skips the page map.
- A same-origin URL that isn't in the map logs a warning and still loads.
- `input`, `highlight` and `clickRow` aren't checked against the map. `input` also presses Enter, which can submit a form.
- Buttons labelled delete, remove, destroy, clear or drop are left out of the snapshot. That is a keyword filter, not a permission system.
- Nothing here redacts personal data. Do that before a snapshot reaches a model.

Your server still has to enforce who is allowed to do what.

## Rough edges

- When a plan crosses a full page load, the remaining steps are saved to `sessionStorage` as `thias_pending_plan`. Resuming them is up to the host app.
- There are no tests.
- Errors always print to the console. Call `Logger.setDebug(true)` for the rest.

## License

MIT
