# Copilot instructions for GameDevWeek1

Overview
- This repository is a collection of small, standalone C# challenge solutions (e.g. `Challenge1`..`Challenge9`). Many files contain a fenced `csharp` code block rather than a `.cs` file. There is no solution `.sln` or project file at repo root.

Key patterns (what to expect)
- Each challenge file typically contains two classes: a `Result` class with the function you are meant to implement, and a `Solution` class with a `Main` method that reads input and writes output.
  - Example: `Challenge1` defines `Result.simpleArraySum(List<int> ar)` and `Solution.Main` that reads lines, builds `ar`, and calls the `Result` method.
- I/O contract: the `Solution.Main` code reads from `Console.ReadLine()` and writes using a `TextWriter` pointed at the `OUTPUT_PATH` environment variable. Do not change the signature of the `Result` methods without also updating `Solution.Main` or your test harness.
- File format: repository files like `Challenge1` include markdown fenced blocks (```csharp ... ```). Before compiling, strip the fence lines and save the inner content into a `.cs` file.

Build / Run guidance (project-specific)
- There is no global build. To run a single challenge locally (PowerShell + .NET SDK installed):

```powershell
# create a temporary console project
dotnet new console -o tmp

# strip markdown fences and write the code to Program.cs
Get-Content ..\Challenge1 | Where-Object { $_ -notmatch '^```' } | Set-Content tmp\Program.cs

Set-Location tmp
dotnet run
```

- If you prefer a single-file compile with `csc`, remove the fence lines and save as `Challenge1.cs`, then run `csc Challenge1.cs` (or use `dotnet` to compile/run).

Editing guidelines for AI agents
- Preserve the external behaviour: keep `Result` method signatures and `Solution.Main` I/O logic unless intentionally changing the I/O harness.
- Avoid adding or assuming project-level files (no implicit `*.sln` or `*.csproj` exist). If adding a project file, include explicit instructions in your change and make it minimal—prefer a temporary `dotnet new console` scaffold for testing instead.
- When creating new challenge files, save them with a `.cs` extension and use the same `Result`+`Solution` structure when applicable. If refactoring across multiple challenges, modify one at a time and keep changes isolated.

Repository-specific conventions
- File names are plain (e.g. `Challenge4`) and include fenced code blocks; treat those files as single-file challenge sources, not as Markdown documentation.
- Examples to inspect: `Challenge1`, `Challenge2`, `Challenge9` (open these to see the typical structure and common helper patterns such as `List<T>`, LINQ conversions, `String.Join` output formatting).
- Assets are in `Media/` — these are unrelated to compilation and can be left unchanged.

What NOT to do
- Do not assume a test runner or CI configuration exists. Do not create sweeping repo-wide build changes without user approval.
- Do not change the `OUTPUT_PATH` usage unless adding a matching test harness or explaining how to run tests locally.

When proposing a patch (recommended checklist)
- Reference the challenge filename(s) you changed (e.g. `Challenge3`).
- Explain how to run the updated code locally (include the PowerShell `dotnet` snippet above if you used it to test).
- If you add files, include the exact file path and extension (e.g. `Challenge3.cs`).

If anything here is unclear or you want the agent to take a specific next step (create `.cs` files, add a minimal `README` per challenge, or scaffold a solution/project), ask and I'll update the instructions.
