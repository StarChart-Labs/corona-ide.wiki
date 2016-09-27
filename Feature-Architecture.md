# Feature Architecture

### How do you know what should be part of Corona IDE and what should be a plug-in?

In general, "core" functionality within Corona IDE should have a broad range of applications, beyond a single language or system. Things like the core project model and main UI definitions are part of Corona IDE's core.

Things like Java language support, Git source control, and searching functionality, while integral to using the IDE, have a specific domain where they are useful, and are therefore candidates for plug-ins