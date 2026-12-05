# StateMachineGraphVisualizer

`guru.nicks.commons.statemachine.StateMachineGraphVisualizer` — module `statemachine-starter`.

Interface that renders a state machine's transition graph as an image (or text) using GraphViz. Implement it alongside `StateMachineAware` in a service and expose `renderStateMachineGraph(Format)` via a REST endpoint for debugging or documentation.

## Overview

- Type parameters: `<S>` state type, `<E>` event type.
- `getStateMachineFactory()` — the only abstract member; the factory supplies the transitions to draw.
- `renderStateMachineGraph(Format format)` — returns `Pair<ContentType, byte[]>`: text for SVG/DOT, binary for PNG, etc.
- `static ContentType getStateMachineGraphContentType(Format format)` — `PNG` → `image/png`, `SVG` / `SVG_STANDALONE` → `image/svg+xml` (`ContentType.IMAGE_SVG`), everything else (JSON, DOT, ...) → `text/plain`.
- `getStateMachineGraphLinkColor()` — overridable link color, default `#B6B5D8`.
- `createStateMachineGraphNode(S state)` — overridable node styling: ellipse shape, filled style, fill color `#D6CADD`, margin `0.7,0.0` (keeps link labels apart).
- Enum states render as their `name()`, enum events as lowercase `name()`; the graph sets `overlap=false` to prevent node overlaps.

## Quick Start

```java
import guru.nicks.commons.statemachine.StateMachineGraphVisualizer;

import guru.nidi.graphviz.engine.Format;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.statemachine.config.StateMachineFactory;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class OrderGraphService
        implements StateMachineGraphVisualizer<OrderState, OrderEvent> {

    @Getter(onMethod_ = @Override)
    private final StateMachineFactory<OrderState, OrderEvent> stateMachineFactory;

    public byte[] asPng() {
        return renderStateMachineGraph(Format.PNG).getRight();
    }
}
```

## Examples

### Serving the graph over HTTP

```java
import guru.nicks.commons.statemachine.StateMachineGraphVisualizer;

import guru.nidi.graphviz.engine.Format;
import lombok.RequiredArgsConstructor;
import org.apache.http.entity.ContentType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
public class OrderGraphController {

    private final OrderGraphService orderGraphService;

    @GetMapping("/internal/orders/state-machine.png")
    public ResponseEntity<byte[]> graph() {
        var rendered = orderGraphService.renderStateMachineGraph(Format.PNG);
        return ResponseEntity
                .ok()
                .contentType(ContentType.create(rendered.getLeft().getMimeType()))
                .body(rendered.getRight());
    }
}
```

### Choosing the format by content type

```java
import guru.nicks.commons.statemachine.StateMachineGraphVisualizer;

import guru.nidi.graphviz.engine.Format;
import org.apache.http.entity.ContentType;

ContentType png = StateMachineGraphVisualizer.getStateMachineGraphContentType(Format.PNG);   // image/png
ContentType svg = StateMachineGraphVisualizer.getStateMachineGraphContentType(Format.SVG);   // image/svg+xml
ContentType dot = StateMachineGraphVisualizer.getStateMachineGraphContentType(Format.DOT);   // text/plain
```

### Custom colors

```java
import guru.nicks.commons.statemachine.StateMachineGraphVisualizer;

import guru.nidi.graphviz.attribute.Color;
import org.springframework.stereotype.Service;

@Service
public class BrandedGraphService
        implements StateMachineGraphVisualizer<OrderState, OrderEvent> {

    @Override
    public Color getStateMachineGraphLinkColor() {
        return Color.rgb("4A90D9");
    }
}
```

## Notes

- Rendering builds a fresh machine via `getStateMachineFactory().getStateMachine()` to collect transitions — it does not touch any running or persisted machines.
- GraphViz rendering happens in-process (`Graphviz.fromGraph(...)`); PNG output requires the GraphViz native machinery available to the `guru.nidi.graphviz` library.
- `renderStateMachineGraph` throws `RuntimeException` (wrapping `IOException`) if rendering fails.
- `ContentType` comes from `org.apache.http.entity.ContentType` — `getLeft().getMimeType()` feeds Spring's `ContentType.create(...)` directly.

## See Also

- [StateMachineAware](StateMachineAware.md) — the service interface this visualizer usually complements
- [StateMachineLoggingMonitor](StateMachineLoggingMonitor.md) — runtime observability of the same machine
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
