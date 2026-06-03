Why I did this: I isolated a bug where qdbus-qt6 output contained leading spaces, broke the service target string, and fixed it using xargs. We kept createSplit 0 true as a reliable fallback.

Why it failed: Method A silently failed because the split-view-automatic action token is apparently unrecognized at that specific DBus path in modern Qt6 builds, forcing the execution to hit Method B which only hardcodes a vertical layout (true).
