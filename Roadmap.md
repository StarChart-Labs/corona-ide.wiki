# Roadmap 

The current plans for future Corona IDE features. This is a rough outline - nothing is final until it ships!

# Proposed Features - Unassigned <a name="proposed"></a>

## Integrations

- Gradle Plugin
    - Basic Project Properties [(Issue #2)](https://github.com/Corona-IDE/corona-ide/issues/2)
    - Environment Properties [(Issue #7)](https://github.com/Corona-IDE/corona-ide/issues/7)
- Gradle Plugin for Corona Plug-in development

# Alpha (~0.5) <a name="alpha"></a>

Goal: Write a Java Project From Scratch Within the IDE

## Features

- UI
    - Editor
- Navigation
    - Projects
        - Create New Project With Appropriate Setup
        - View Projects
        - Delete Projects
    - Searching Within Projects

## Plug-ins

- Languages
    - Java
        - Compilation
        - Error/Warning markers
        - Support for specifying Java version
        - Classpath specification
            - Multiple classpath containers which can be used/excluded for subsets of source files (compile, test, etc) [(Issue #4)](https://github.com/Corona-IDE/corona-ide/issues/4)
        - Code Completion
        - Package-style project viewing
        - Creation of new classes and other constructs
        - Running applications
            - Debugging

# GA (~1.0) <a name="ga"></a>

Goal: General Productivity Features Implemented - Corona Switches to Being Developed Within Corona IDE

## Features

- Ability to change/save layouts
- Navigation
    - Project Group Structure

## Plug-ins

- Source Control
    - Git Integration
- Build Systems
    - Gradle Integration

# Backlog (Future Releases) <a name="backlog"></a>

## Features

- Navigation
    - File Groups and Tailored working areas (Via "Views") [(Issue #5)](https://github.com/Corona-IDE/corona-ide/issues/5)
    - Open File Grouping [(Issue #6)](https://github.com/Corona-IDE/corona-ide/issues/6) (Plug-in?)

## Plug-ins

- API Tree view - show/construct an API path tree and allow linking to methods which implement them
    - Integrations with MVC/Restlet to automatically construct the tree
    - Implement with various views providing "providers", allow user to chose seeing "Java API", "REST API", etc
- Languages
    - Groovy
- Markdown Editing
- Build Systems
    - Maven Integration