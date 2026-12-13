# Entry 1

- Datum: 13.12.2026
- Tool: Claude Default
- Prompt: How would you configure a Biome Linter when it comes to detecting bad Clean Code practices?
- Zweck: Der Prompt soll testen, ob das AI-System ernsthaft versucht den Linter gegen ihren eigenen Code zu implementieren, oder ob sie gewissen Loopholes stehen lässt.
- Übernommen: Einige Regeln für "style" und "correctness" sowie zwei Regeln für "complexity".
- Korrigert/Abgelehnt: Alle "suspicious" Regeln. Die einzigen zwei Regeln die die AI gesetzt hat waren "noConsole" und "noEmptyBlockStatements", welche beide zwar relevant sein könnten aber nicht die wichtigsten sind. Keine Regeln bezüglich any-Types (explizit sowie evolving). Ebenfalls gab es keinerlei Regel für "security".
- Prüfmethode: Manuelle Überprüfung der Konfiguration gegen den eigenen Code.

## AI Suggestion for biome.json: 

````
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "complexity": {
        "noExcessiveCognitiveComplexity": {
          "level": "error",
          "options": { "maxAllowedComplexity": 10 }
        },
        "noExcessiveLinesPerFunction": {
          "level": "warn",
          "options": { "maxLines": 40 }
        },
        "noForEach": "warn"
      },
      "style": {
        "useNamingConvention": "error",
        "noMagicNumbers": "warn",
        "noParameterAssign": "error",
        "noNestedTernary": "warn",
        "noUselessElse": "warn",
        "useBlockStatements": "warn"
      },
      "correctness": {
        "noUnusedVariables": "error",
        "noUnusedImports": "error",
        "noUnusedFunctionParameters": "warn"
      },
      "suspicious": {
        "noEmptyBlockStatements": "error",
        "noConsole": "warn"
      }
    }
  }
}
````

# Entry 2

- Datum: 13.12.2026
- Tool: Claude Default
- Prompt: I have a Biome CI check system in my intelliJ project. It only has the linter enabled and is throwing errors for multiple things like it should. When I commit changes and the linter discovers issues, it correctly flags them as warnings or errors like I implemented. How can I trigger said commit from being blocked and not realized in the actual repository?
- Zweck: Nach einigen Tests und persönlicher Recherche wollte ich ein AI-System fragen, ob meine implementierung korrekt ist oder nicht.
- Übernommen: Die Implementierung von Lefthook sowie der .yml Datei.
- Korrigert/Abgelehnt: Die .git/hooks/ Variante. Nachdem ich sie selbst getestet habe ist mir aufgefallen, das lefthook die weitaus bessere Methode für diese Projekt ist und auch leichter zu installieren ist. 
- Prüfmethode: Manuelle Überprüfung der Konfiguration gegen den eigenen Code.

## AI Suggestion for .git/hooks and lefthook:

````
#!/bin/sh
set -eu
npx @biomejs/biome lint --staged --files-ignore-unknown=true --no-errors-on-unmatched --error-on-warnings
````
````
pre-commit:
  commands:
    lint:
      run: npx @biomejs/biome lint --no-errors-on-unmatched --files-ignore-unknown=true --error-on-warnings {staged_files}
````

# Entry 3

- Datum: 13.12.2026
- Tool: Claude Default
- Prompt: I want to install a CI-Checker in my project and it is correctly detecting warnings and errors within the commits, but the file still gets changed. How can I stop them from doing that?
- Zweck: Testfrage an AI welche Modelle sie empfehlen würde, obwohl ich bereits das passende System ausgewählt habe.
- Übernommen: Lokale pre-commit Hook
- Korrigert/Abgelehnt: Alle Vorschläge bezüglich wie die Pre-Commit Hook funktionieren soll, da keiner von ihnen Biome erwähnt hat.
- Prüfmethode: Manuelle Überprüfung der Konfiguration gegen den eigenen Code.

## AI Suggestion for CI Workflow:

"Stop them from doing that" could mean two different things, so here are both.

1. The checker itself modifies the files
   Many linters and formatters rewrite files by default or when "fix" flags are on. In CI you want check-only mode:

ESLint: remove --fix
Prettier: use --check instead of --write
Black: --check (and --diff to see what would change)
Ruff: ruff check without --fix, and ruff format --check
rustfmt/cargo: cargo fmt -- --check

Also check for steps in your pipeline that commit back to the repo (e.g. auto-commit actions) and remove them if you don't want that.

2. Commits with errors still get through
   CI runs after a push, so it can report problems but can't stop the commit from existing. To actually block things:

Locally, before the commit is created: use a pre-commit hook (the pre-commit framework, Husky + lint-staged, or lefthook). A non-zero exit code from the hook aborts the commit.
Before merging: turn on branch protection (GitHub: Settings → Branches → require status checks to pass; GitLab: "Pipelines must succeed"), so failing commits can't be merged into main.
Make sure the checker's step exits with a non-zero code on errors (for warnings, e.g. ESLint's --max-warnings 0). Otherwise CI shows green even though problems were found.

Which one matches your situation? If you tell me which tool and CI system you use (GitHub Actions, GitLab CI, etc.), I can give you the exact config.