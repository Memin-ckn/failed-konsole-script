Why I did it: I used kdotool to mimic our X11 approach for window state detection and attempted to trigger the native split-view-automatic action directly via the DBus interface to avoid virtual keyboard simulations.

Why it failed: Due to Wayland's strict security model, kdotool commands consistently failed or returned empty values, and the exact object path/method name for triggering a raw action string via QAction.trigger_ didn't catch the actual native action.
