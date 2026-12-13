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

