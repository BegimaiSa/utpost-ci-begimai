# CI-pipeline

```mermaid
flowchart LR
  B[branch + commit] --> PR[pull request]
  PR --> Q[Kvalitet: lint · format · test]
  PR --> BU[Bygg]
  Q --> S{gröna?}
  BU --> S
  S -->|ja| M[merge]
  S -->|nej| F[fixa, pusha igen]
```

## Tider (första körningen)

| Steg           | Tid                           |
| -------------- | ----------------------------- |
| npm ci         | 12 s (Kvalitet) / 11 s (Bygg) |
| lint           | 1 s                           |
| format:check   | 0 s                           |
| test           | 2 s                           |
| build          | 1 s                           |
| Hela körningen | 25 s (jobben körs parallellt) |

npm ci tar längst tid eftersom varje jobb startar på en ny maskin och installerar alla beroenden från noll.

## Ruleset på main

- All kod måste in via PR – direkt push till main och force push är blockerade.
- Kvalitet och Bygg måste vara gröna och branchen uppdaterad mot main innan merge.
- Bypass-listan är tom – reglerna gäller alla, även repo-ägaren.
