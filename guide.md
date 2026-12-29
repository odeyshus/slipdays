# Slipdays

A project timeline with critical path and automatic dates. When one task moves, every task that waits for it moves too, and weekends are skipped.

## Install

You need React 18 or newer. The free version is on npm:

```sh
npm install slipdays
```

If you buy a licence, install the file you downloaded instead. Your code stays the same.

```sh
npm install ./slipdays-1.1.0.tgz
```

## Free or paid

| | Free | Paid |
|---|---|---|
| Use it in live products | Yes | Yes |
| Drag, link, zoom, weekends | Yes | Yes |
| Subtasks and percent done | Yes | Yes |
| Later tasks move when one is late | No | Yes |
| Critical path and spare days | No | Yes |
| Holidays | No | Yes |
| Undo and redo | No | Yes |
| "Made with Slipdays" line | Always shown | Removed |
| Source code, updates and email help | No | Yes |

In the free version each task sits on its own `start` date and links do not move it. The rest of this guide describes the paid version. Where the table says No, that part does not work in the free one.

## First chart

```tsx
import { Gantt, useProject } from "slipdays";
import "slipdays/gantt.css";

export function Plan() {
  const project = useProject({
    tasks: [
      { id: "api", name: "API", duration: 6, start: "2027-01-04" },
      { id: "app", name: "App", duration: 7, start: "2027-01-12" },
    ],
    links: [{ from: "api", to: "app" }],
  });

  return (
    <div style={{ height: 400 }}>
      <Gantt
        start="2027-01-04"
        tasks={project.tasks}
        links={project.links}
        onTaskChange={project.changeTask}
        onLinkAdd={project.addLink}
        onLinkRemove={project.removeLink}
      />
    </div>
  );
}
```

The chart fills its parent, so give the parent a height.

Slipdays has no other company's code inside it, makes no network calls, and stores nothing. It works under a strict Content-Security-Policy as long as you load `gantt.css` as a file, which the example above does.

Slipdays ships as an ES module. Bundlers (Vite, Next, and the like) use it as-is. In a Node project that uses CommonJS with `node16`/`nodenext` module resolution, set `"type": "module"` in your package.json, or `"moduleResolution": "bundler"` in your tsconfig.

For speed on big plans, the chart draws only the rows on screen, so a browser print (Ctrl+P) captures the rows in view, not the whole plan. To hand someone a full plan, share the data or scroll and capture each screen.

## Next.js

Import the CSS in `app/layout.tsx`. Put the chart in a file that starts with `"use client"`, because it keeps state.

To work out dates on the server, import the engine on its own:

```ts
import { schedule } from "slipdays/engine";
```

## Tasks

| Field | Meaning |
|---|---|
| `id` | Unique text |
| `name` | Shown on the left |
| `duration` | Whole working days. `0` makes a milestone |
| `start` | Optional `YYYY-MM-DD`. The task will not start before it, but a link can push it later |
| `progress` | Optional percent done, `0` to `100`. It fills the bar |
| `parent` | Optional id of the group the task is in |

### Subtasks and percent done

Give a task the id of another task as its `parent`, and that other task becomes a group. The chart draws the group above its tasks. A group works out its own dates and percent done from what is inside it, and longer tasks count for more. Click a group to close or open it.

```ts
tasks: [
  { id: "house", name: "House", duration: 0 },
  { id: "wire", name: "Wiring", duration: 5, parent: "house", progress: 60 },
  { id: "pipe", name: "Plumbing", duration: 4, parent: "house" },
]
```

A group cannot be dragged or linked. Move or link the tasks inside it.

## Links

| Field | Meaning |
|---|---|
| `from`, `to` | Task ids |
| `type` | `"FS"` (default), `"SS"`, `"FF"` or `"SF"` |
| `lag` | Working days to wait. A negative number overlaps the tasks |

`FS` means "to" starts after "from" finishes. `SS` ties the two starts, `FF` ties the two finishes, and `SF` ties the finish of "to" to the start of "from".

Links drawn with the mouse are always `FS`. Set the other types in your data.

## How dates work

A few things worth knowing, so a date is never a surprise:

- **End dates are inclusive.** A three-day task that starts on a Monday ends on the Wednesday, and its `endDate` is that Wednesday. Three days of work, three days shown.
- **Only working days count.** A task that would land on a Saturday, Sunday or a holiday moves forward to the next working day, and durations step over those days rather than through them. Set your own week and holidays in `calendar`.
- **A milestone marks a finish.** A `0`-day milestone that follows a task reads as the day that task finished, not the day after. Give a milestone its own `start` date instead and it stays on that day.

## Chart props

| Prop | Meaning |
|---|---|
| `start` | First day of the project, `YYYY-MM-DD` |
| `tasks`, `links` | Your data |
| `calendar` | `{ workdays: [1, 2, 3, 4, 5], holidays: ["2027-01-01"] }`. Sunday is `0`. Keep this object outside your component so it is not rebuilt on every render |
| `zoom` | `"day"`, `"week"` or `"month"` |
| `onTaskChange(id, change)` | The user moved or resized a task |
| `onLinkAdd(link)` | The user drew a link |
| `onLinkRemove(link)` | The user deleted a link. Without this, links cannot be selected |
| `onLinkProblems(problems)` | Your data has links that cannot be used. See below |
| `onRefuse(message)` | A link was refused, with the reason in words |

Leave out `onTaskChange`, `onLinkAdd` and `onLinkRemove` and the chart will not change.

To delete a link, click it and press the cross, or press Delete.

## Bad data

If links form a loop, or point to a group or a missing task, the chart leaves those links out, draws the rest, and shows a warning above the chart. Dates can be wrong until the data is fixed. `onLinkProblems` tells your app which links were left out and why.

Two tasks with the same id, a date that is not real, or a duration that is not a whole number cannot be drawn at all. The chart shows a message that says what is wrong, and the rest of your page keeps working. The same holds for a duration or lag beyond about a hundred years, or a date that far away: the chart refuses it instead of locking up. So data from an outside source cannot freeze the page with one huge number.

## Undo

`useProject` returns `undo`, `redo`, `canUndo` and `canRedo`, and keeps the last 100 steps. Connect them to your own buttons or keys. To use your own state instead, pass `tasks` and `links` straight to `Gantt`.

## Dates without the chart

```ts
import { schedule, CycleError } from "slipdays/engine";

try {
  const plan = schedule({ start: "2027-01-04", tasks, links });
  plan.finishDate;                  // "2027-02-10"
  plan.tasks.get("app")?.slack;     // working days it can slip
  plan.tasks.get("app")?.critical;
} catch (e) {
  if (e instanceof CycleError) console.log(e.path); // the tasks that wait for each other
}
```

`schedule` throws if links form a loop, a link points to a group or a missing task, a percent is not from 0 to 100, two tasks share an id, a date is not real, or a duration is not a whole number. To take bad links out first, use `sortOutLinks`, which is also in `slipdays/engine`.

## Colours

```css
.gx {
  --gx-bar: #8fa79d;
  --gx-crit: #d93a12;
  --gx-ink: #14201c;
  --gx-soft: #5c6b65;
  --gx-line: #d9dfdb;
  --gx-ground: #ffffff;
  --gx-off: #f0f3f1;
}
```

Load these after `gantt.css`.

## Keyboard

Arrow left and right move a task by one working day. Hold Shift to change its length. Arrow up and down go to the next task. On a group, left closes it and right opens it. Delete removes the selected link.

Escape while dragging puts the task or link back.

## Licence

The free version may be used in any number of products, as long as the "Made with Slipdays" line stays. A paid licence covers one product, up to 5 developers and any number of customers. It is paid yearly. If you cancel, you keep the version you have. The full terms are in `LICENSE.md`.

## What it is for

Slipdays puts a project plan inside your own app: tasks, subtasks, percent done, links, critical path, and dates that update when something moves. Link types, lag and percent done come from your data. Your users draw links with a mouse or a finger.

It stays small by leaving out resource planning, hours, baselines, PDF export, Microsoft Project files and shared editing. Users can remove a link with the keyboard, but not draw one. It has not been tested with a screen reader or on a real phone yet.
