Why I did this: Since native DBus split actions weren't firing, I attempted to write a client-side layout parser by querying window dimensions via kdotool windowgeometry to manually feed the boolean argument into createSplit.

Why it failed: Under Wayland, kdotool windowgeometry cannot query accurate display coordinate buffers or pixel dimensions due to compositor isolation rules; the parsed strings returned null, which broke the conditional logic and caused the script to exit silently.
