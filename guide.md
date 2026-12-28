# Slipdays trial

A project timeline with critical path and automatic dates. When one task moves, every task that waits for it moves too, and weekends are skipped.

![A house plan: the foundation runs 3 days late and the finish moves to 15 February](https://raw.githubusercontent.com/odeyshus/slipdays/main/chart.png)

**[Drag the bars in the live demo](https://odeyshus.github.io/slipdays/)**, no signup.

The trial is free, has every feature and never runs out. It shows a small trial line and is for testing only. To use it in a live product, a licence is $499 a year, or $299 a year for the first 10 teams.

## Install

**The trial is not on npm yet, so the command below does not work yet.**

You need React 18 or newer.

```sh
npm install slipdays@npm:slipdays-trial
```

This installs the trial under the name `slipdays`. If you buy a licence, you swap the package and your code stays the same.

Every feature works and there is no end date. The chart has a line under it that says it is the trial, and `schedule` prints one notice.

## First chart

```tsx
import { Gantt, useProject } from "slipdays";
import "slipdays/gantt.css";

export function Plan() {
  const project = useProject({
    tasks: [
      { id: "found", name: "Foundation", duration: 5 },
      { id: "walls", name: "Walls", duration: 6 },
    ],
    links: [{ from: "found", to: "walls" }],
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

If links form a loop or point to a missing task, the chart leaves those links out, draws the rest, and shows a warning above the chart. Dates can be wrong until the data is fixed. `onLinkProblems` tells your app which links were left out and why.

Two tasks with the same id, a date that is not real, or a duration that is not a whole number cannot be drawn at all. The chart shows a message that says what is wrong, and the rest of your page keeps working. The same holds for a duration or lag beyond about a hundred years, or a date that far away: the chart refuses it instead of locking up. So data from an outside source cannot freeze the page with one huge number.

## Undo

`useProject` returns `undo`, `redo`, `canUndo` and `canRedo`, and keeps the last 100 steps. Connect them to your own buttons or keys. To use your own state instead, pass `tasks` and `links` straight to `Gantt`.

## Dates without the chart

```ts
import { schedule, CycleError } from "slipdays/engine";

try {
  const plan = schedule({ start: "2027-01-04", tasks, links });
  plan.finishDate;                  // "2027-02-10"
  plan.tasks.get("walls")?.slack;   // working days it can slip
  plan.tasks.get("walls")?.critical;
} catch (e) {
  if (e instanceof CycleError) console.log(e.path); // the tasks that wait for each other
}
```

`schedule` throws if links form a loop, a link points to a missing task, two tasks share an id, a date is not real, or a duration is not a whole number. To take bad links out first, use `sortOutLinks`, which is also in `slipdays/engine`.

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

Arrow left and right move a task by one working day. Hold Shift to change its length. Arrow up and down go to the next task. Delete removes the selected link.

## Licence

The trial is free, and for testing only. It may not be used in a live product. The terms are in `LICENSE.md`. See https://odeyshus.github.io/slipdays/ for the paid version.

## What it does not do

No resource planning, hours, baselines, PDF export, Microsoft Project files or shared editing. A link's type and lag cannot be changed on the chart itself. Links can be removed with the keyboard, but drawing one needs a mouse or touch. It has not been tested with a screen reader or on a real phone.
