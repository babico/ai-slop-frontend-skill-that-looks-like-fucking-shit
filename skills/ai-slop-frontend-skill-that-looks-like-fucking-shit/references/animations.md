# Motion

Use motion to explain origin, destination, hierarchy, confirmation and state change. Prefer CSS transitions for small effects. Use Motion when exit/enter orchestration, springs, gestures or layout transitions justify it. Use NumberFlow for changing numeric displays when appropriate.

Starting ranges, not hard requirements: 120–220 ms for small feedback, 180–300 ms for overlays, 250–400 ms for larger transitions. Tune to context, input speed and perceived responsiveness. Avoid chaining delays that block interaction.

Prefer transform/opacity; profile other properties. Avoid continuous animation in workspaces unless useful. Honor prefers-reduced-motion by removing nonessential movement, parallax and repeated loops. Keep content and controls usable in resting and reduced-motion states; avoid flashes and motion-triggered layout shift. Ensure focus follows logical DOM order rather than animation timing. Test rapid repeated interactions and interrupted transitions.
