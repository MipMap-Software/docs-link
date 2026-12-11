---
title: "Action Settings"
sidebar_position: 7
---

## Action Settings

![](/img/en-img/action.jpg)

### Completion Action
The completion action defines the automatic behavior the aircraft performs after successfully finishing the wayline mission. The available options are as follows:

- **Go Home**: After the wayline mission completes, the aircraft flies directly to the takeoff point. If the aircraft is already disconnected when the mission finishes or loses connection during the return flight, it will immediately trigger the RC lost action.
- **Hover at first waypoint**: After the wayline mission completes, the aircraft flies to the first waypoint and hovers there upon arrival. If the aircraft is already disconnected when the mission finishes or loses connection while flying to the first waypoint, it will immediately trigger the RC lost action.
- **Exit wayline mode**: After the wayline mission completes, the aircraft exits wayline mode and hovers at its current position. If the aircraft is already disconnected when the mission finishes, it will immediately trigger the RC lost action.
- **Auto land**: After the wayline mission completes, the aircraft lands immediately at its current position. If the aircraft is already disconnected when the mission finishes or loses connection during landing, it will immediately trigger the RC lost action.

---

### RC Lost Action
The RC lost action defines the automatic behavior when the aircraft loses connection with the remote controller or encounters a loss-of-control event. The available options are as follows:

- **Go Home**: The aircraft flies to the takeoff point immediately after losing the RC connection.
- **Land**: The aircraft lands at its current position immediately after losing the RC connection.
- **Hover**: The aircraft hovers at its current position immediately after losing the RC connection.
- **Continue**: The aircraft keeps executing the planned wayline mission after losing the RC connection.
