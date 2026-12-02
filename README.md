## neoui

> [!IMPORTANT]
> This library is currently unfinished.

This library provides tools for creating user-interfaces, it handles font-rendering, primative shapes, image rendering, layout, input, accessability and window management.

Goals

- <50ms startup time
- Minimal dependencies and fast build times
- Simple API and extensive styling support
- Clear font rendering with sub-pixel antialiasing
- Cross-platform (Windows, macOS)
- No GPU acceleration (simply initializing a GPU context would take ~300-1000ms depending on API)
- Single pass immediate mode without cross frame hashing or widget IDs.
- High performance accessibility support

```rust
use neoui::*;

fn main() {
    let mut ui = ui("Test", 1000, 700);
    while ui.window.open() {
        ui.frame(|ui| {
            if ui.window.pressed(Key::Escape) {
                ui.window.close();
            }

            ui.flow_down(flow(), |ui| {
                ui.text(
                    "This is an example text box.",
                    text()
                        .fillw()
                        .fillh()
                        .radius(100)
                        .content(Alignment::Center)
                        .bg(rgb(34, 46, 155))
                        .fg(rgb(224, 203, 13))
                        .border(red())
                        .border_side(border::TOP | border::BOTTOM)
                        .font_size(32),
                );
            });
        });
    }
}
```

Why create another GUI library?

- To support software rendering
- Allow for complex styling and custom widgets
- Avoid using over-engineered retained mode systems (DOM, Fine grain reactivity, Elm, Component model)

I'm entirely unconvinced that complex retained UI libraries can have better performance than a single pass immediate mode library with damage tracking (unchanged sections of the screen are not re-rendered).
Most of the overhead from a user interface comes from the rendering, not the state management.
A single pass library allows for heavy vectorisation (SIMD) which conventional approaches do not allow for.

There are some limitations, for example centering elements is more difficult because it must be done in a single step. This requires either a fixed width/height, a double layout calculation, or a layout cache after a single frame.

This library is not comparable to `egui` or `IMGUI` since those libraries keep track of widgets across frames and do not support damage tracking.

Accessibility is implemented via a flat per-frame semantic stream and spatial focus tracking with widget IDs or a retained tree.

- Widgets emit semantic nodes each frame (bounds, role, state, depth, and text/hint stored in a linear arena with a text hash).
- Focus is tracked by a 2D spatial cursor and attached each frame by checking
  - same bounds + role/text
  - matching role + text within a 200px radius
  - nearest focusable node if deleted
