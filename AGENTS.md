# DevCleaner project guidelines

DevCleaner is an app to clean stuff that Xcode leaves behind and never removes.
## Project Structure & Module Organization

App lives under `DevCleaner/` and it has following sections:
-  `Base/` for base app files
- `Model/` for logic (cleaning engine)
- `View/` and `View Controllers` for user interface
- `Resources/` for various assets
- `Utilities/` for shared helpers & utilities

## Build and Development Commands
Project file is `DevCleaner.xcodeproj`

Use `mobilebuildmcp-cli` skill for building, testing and interacting with builds.

## Coding Style & Naming Conventions
Follow standard Swift 5 conventions: four-space indentation, trailing commas where Xcode suggests them, and `camelCase` for methods and variables. 
Types live in files that match their names; group related extensions within `Model/Extensions/`. 
Always use `self.` to refer properties of a type.
Always indend `switch` cases.
In file headers, use my name: Konrad Kołakowski and today date.
Avoid putting function parameters, or parts of "if" and other statements in separate lines, unless they're really, really long!
Separate logical code blocks within functions with a line.
**CRITICAL:** Do not rewrite code in unrelated tasks only to change its style.
**CRITICAL:** DO NOT fix whitespaces issues if not directly requested. Including empty lines! 
For import statements: first system imports, then new line separated third-party package imports and last, internal imports.

## Comments
Annotate code regions within types with `// MARK:` blocks as the existing files do. Use `// MARK: -` to split top-level types in files that contain multiple types.
For top-level type markers, use the concrete type name or role (for example `// MARK: Xcode file entry`, `// MARK: - Archive file entry`, `// MARK: Transaction list scope`) for structs, classes, enums, and other top-level types. Do not use a generic marker like `// MARK: Types` when a more specific type marker applies.
If a file contains only one top-level type, do not add a `// MARK:` immediately above that type.
Inside types, prefer broad area markers such as `// MARK: Properties`, `// MARK: Initialization`, or `// MARK: Helpers`. Use specific markers for code regions responsible for specific work.
Do not add a separate `// MARK:` only to separate helper computed properties; keep helper properties in the surrounding properties area. Use `// MARK: Helpers` only when it groups helper methods or a meaningful helper section.

Use comments for code, but sparingly, mostly to separate logic parts of the code, or to explain more complicated or non-obvious parts.
Such commnets starts with lowercase, like this: `// this is a comment in code`.

## Testing Guidelines
This project does not have unit tests, you can write some temporary tests to check your work, but do not retain them in the project.
## Commit & Pull Request Guidelines
Write commits in the existing "Area: Imperative message" style, such as `Model: Handle recurring transaction rollover`. 
Keep messages focused on one change set.
Extra informations put in the second line of commit message (if needed)

Each commit should have a category:
- App: General commits related to app/project/resources configuration
- Model: Commits related to the data model and logic
- Managers: Commits related to various managers
- Utilities: Commits related to different tools and helper code in the app
- UI: Commits related to the interface and views
- Other: Everything else that doesn’t fit into the other categories, e.g. refactoring, files outside the project, documentation, etc.

Branch names should use the “dash” syntax, same as group/folder names. Example: integration/some-fancy-branch
