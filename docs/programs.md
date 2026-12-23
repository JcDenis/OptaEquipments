# Programs

[← Back to contents](README.md)

The **Programs** page sets when the lines of a plant are heated automatically.

![Programs page](images/programs.png)

Only the lines having at least one equipment with a heating command component are listed. They are grouped by **schedule type**, one table per type.

## How it works

- Each plant has **teams** (Morning, Afternoon, Night, Day, Saturday) with a start and an end time.
- Each plant also has **schedule types** (for example *3x8* or *Weekly*), set in the [Tree](tree.md#schedule-types) page. A schedule type lists the **slots** a line can run on: some teams of the plant and up to 4 **free slots** (days of the week, start and end time, for example *Monday 05:00 - 09:00*).
- Each line has one schedule type. For each line, you switch on the slots of its type that work on it. While one of these slots is running, the heating of the line is switched on; otherwise it is switched off.
- Morning, Afternoon, Night and Day teams apply from Monday to Friday, the Saturday team applies on Saturday. A free slot applies on its days; a slot ending after midnight belongs to the day it starts.
- On a **holiday** of the plant, no slot is running.
- A running equipment is never switched off by the program.
- A line without schedule type is not driven by the program: give it a type in the [Tree](tree.md#schedule-types) page.

When schedule types appeared, every plant got a type *Équipes* with its 5 teams, given to all its lines: the programs set before stay the same.

## Using the tables

| Button | Meaning |
|---|---|
| ► in a slot column | The line is heated during this slot. Click to disable. |
| X in a slot column | The line is not heated during this slot. Click to enable. |
| Auto in the Automatic column | The program drives the heating of the line. |
| Manual in the Automatic column | The program is suspended for this line (manual mode). |

The slots are switched day by day, for example by the team leader during the previous shift, to stop a line on a given day.

The **Automatic** button is reserved to technical managers and administrators. Other users see it greyed.

Click the name of a line to open the [Detail](detail.md) page on this line.

The team schedule and the holidays of the plant are recalled under the tables. They are set in the [Tree](tree.md#teams-schedule-types-day-change-and-holidays) page.
