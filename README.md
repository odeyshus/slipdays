<img src="logo.png" width="72" alt="Slipdays logo">

# Slipdays

A Gantt chart you put inside your own React app. There's a free version on npm. The paid version warns you when linked tasks clash. Turn on one setting and every later task moves too, so you see the new launch date.

![The API task is dragged three days later. The tasks after it move, and the launch goes from 21 January to 26 January.](late-task.gif)

**[Try it in your browser](https://slipdays.pages.dev/)**, no signup.

## Free or paid

The free version draws the plan, with every task in one colour. The paid version also works out the dates and shows in orange which tasks decide the launch.

![In the free version, a late task leaves the others where they were. In the paid version, they move by themselves.](free-and-paid.png)

| | Free | Paid |
|---|---|---|
| Use it in live products | Yes | Yes |
| Drag, link, zoom, weekends | Yes | Yes |
| Subtasks and percent done | Yes | Yes |
| Warns when linked tasks clash | No | Yes |
| Later tasks move when one is late | No | Yes, one setting |
| Critical path and spare days | No | Yes |
| Holidays | No | Yes |
| Undo and redo | No | Yes |
| "Made with Slipdays" line | Always shown | Removed |
| Source code, updates and email help | No | Yes |

[See the price](https://slipdays.pages.dev/#price), or [compare it with SVAR, DHTMLX, Bryntum and Syncfusion](https://slipdays.pages.dev/compare).

## Put it in your app

You need React 18 or newer.

```sh
npm install slipdays
```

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

The same code works in both versions. The [guide](guide.md) covers the rest.

## Questions and bugs

Open an [issue](https://github.com/odeyshus/slipdays/issues). This repository holds the guide and pictures, not the source code.

Copyright 2026 Emmanuel Odey. All rights reserved. The free npm package has its own licence. No other licence is given to copy or reuse the Slipdays code. Licences for other people's work are in `THIRD-PARTY.txt`.
