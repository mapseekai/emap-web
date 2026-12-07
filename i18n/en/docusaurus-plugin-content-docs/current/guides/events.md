---
id: events
slug: /guides/events
title: Events
description: "Subscribe to map and feature events and manage filters and listener lifecycles."
api: ["CameraEvent", "Emap", "EmapEventMap", "EventDispatcher", "EventListener", "FeatureEvent", "FeatureEventFilter", "HandlerConstructor"]
examples: ["feature-attributes","interaction-handlers"]
stability: stable
verifiedVersion: unreleased
---

# Subscribe to map events

<span id="other-emitted-map-events" />
<span id="high-frequency-events" />

Use map events to keep external UI panels synchronized with viewport movement, feature selection, and editing state. Use `map.on()` for recurring updates, `map.once()` for a single delivery, and always remove listeners when your UI component unmounts.

## Subscribe and unsubscribe cleanly

<span id="lifecycle-data-and-layers" />
<span id="editing-diagnostics-and-selection" />
<span id="pointer-and-feature" />

Pass the exact same function reference to `map.off()` that you passed to `map.on()`:

```ts
const onMoveEnd = () => {
  console.log(map.getCenter(), map.getTransform().mx);
};
map.on('moveend', onMoveEnd);

// Run during component teardown:
map.off('moveend', onMoveEnd);
```

If a one-time listener might need to be cancelled before it ever fires, register it with `map.on()` and remove it with `map.off()` rather than relying on `map.once()` with the original callback reference.

## Choose the right event for your task

<span id="feature-event-filters" />
<span id="event-payloads" />

| Category | Event names | Typical use |
| --- | --- | --- |
| Data and CRS changes | `data`, `crschange`, `layerchange` | Refresh layer trees, attribute tables, or CRS badges |
| Camera movement | `move`, `moveend`, `zoom` | Update canvas overlays (`move`) or persist viewport state (`moveend`) |
| Selection state | `selectionchange` | Sync inspector panels and toolbar button states |
| Editing and history | `editmodechange`, `historychange` | Update active tool indicators and Undo/Redo buttons |
| Pointer and feature hits | `mousemove`, `feature:click`, `feature:hover`, `feature:enter`, `feature:leave` | Pick features on click or show hover tooltips |
| Diagnostics and Workers | `error`, `warning`, `validationfailed`, `workerjobstart`, `workerjobend` | Log runtime diagnostics and display background job spinners |

See [Events reference](../reference/events.md) for the exact payload structure of each event. A `data` event indicates a workspace data change, not confirmation that an external file export finished.

## Filter feature events by source and data layer

When listening to `feature:click`, `feature:hover`, `feature:enter`, or `feature:leave`, you can pass a `FeatureEventFilter` as the second argument. Use the [data-layer UUID](../concepts/source-layer.md#native-layer-ids) in the `layers` array to select one source layer. The event returns the same UUID in `ref.layer`.

```ts
const lotLayerId = map.layers.resolve('parcels', { name: 'lots' })?.id;
if (!lotLayerId) throw new Error('Data layer lots was not found');

map.on('feature:click', { source: 'parcels', layers: [lotLayerId] }, (event) => {
  map.select([event.ref]);
});
```

- Every `FeatureEvent` carries `ref` (`{ source, layer, id }`), canvas pixel coordinates (`point`), data coordinates (`lngLat`, expressed in the active project CRS), and `originalEvent`.
- `mousemove` fires across the entire canvas (including empty space), whereas `feature:hover` fires only when the pointer hits a feature. Prefer `feature:enter` and `feature:leave` for hover state transitions so you do not rebuild UI components on every pixel of pointer movement.

## Subscribe to custom events {#custom-events}

Built-in events infer their payload from the event name. For a custom event with explicit type arguments, pass the event name first and the payload type second to `on`, `once`, or `off`. Use your application's own namespace for custom events. The `feature:` prefix is reserved for built-in feature events.

```ts
type RefreshPayload = { sourceId: string };

const onRefresh = ({ sourceId }: RefreshPayload) => console.log(sourceId);
map.on<'app:refresh', RefreshPayload>('app:refresh', onRefresh);
map.fire('app:refresh', { sourceId: 'parcels' });
map.off<'app:refresh', RefreshPayload>('app:refresh', onRefresh);
```

## Combine diagnostic events with explicit error checking

Diagnostic events such as `error`, `validationfailed`, and `workerjobend` are useful for global status bars and logging, but they do not replace `try/catch` blocks or `OpResult.ok` checks at your call site. Always check the return value of `map.ops.*` or `transaction.commit()` to confirm whether a data change was committed.

Interaction handlers are distinct from event listeners. A plugin can call `ctx.interaction.require(name, HandlerClass)` to obtain a registered handler by name. The second argument conforms to `HandlerConstructor` and checks the instance type at runtime. The interaction example below shows how to use the drag-pan and scroll-zoom handlers.

## Runnable examples

- [Feature attributes](/mapseekai/emap/examples/feature-attributes/)
- [Interaction handlers](/mapseekai/emap/examples/interaction-handlers/)

## Implementation sources

<span id="core-methods" />
<span id="more-subscription-options" />
<span id="camera" />

- [`src/engine/core/events.ts`](https://github.com/mapseekai/emap/blob/master/src/engine/core/events.ts)
- [`src/engine/map/map.ts`](https://github.com/mapseekai/emap/blob/master/src/engine/map/map.ts)
