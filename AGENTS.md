# Your Reputation (26.x Jade-Port)

Inoffizieller Fabric-Port von [`Aton-Kish/your-reputation`](https://github.com/Aton-Kish/your-reputation) (`upstream`, Basis `1.21-jade`, MIT-Lizenz) unter `OctoMiku01/your-reputation` (`origin`), Mod-ID `reputation`. Ein Jade-Plugin, das Spielern ihren Ruf bei Dorfbewohnern, Snitch-Hinweise und wütende Eisengolems im Tooltip anzeigt – gepflegt für Minecraft 26.3 und 26.2.

## Tech-Stack & Architektur

- **Plattform:** Java 25, Gradle (Groovy DSL, `build.gradle`), non-remapping Fabric Loom `1.19.2`, Fabric API (`0.164.0+26.3` auf `main` / `0.161.0+26.2` auf `mc/26.2`).
- **Abhängigkeiten:** Jade über Modrinth-Maven (`26.3.5+fabric` auf `main`, `26.2.11+fabric` auf `mc/26.2`).
- **Entrypoint (`atonkish.reputation`):**
  - `ReputationPlugin` (`jade`, `@WailaPlugin` / `IWailaPlugin`): registriert Server-Daten- und Client-Komponenten-Provider für `Villager` und `IronGolem` und entfernt den doppelten Standard-Objektnamen bei Dorfbewohnern.
- **Paketstruktur (`src/main/java/atonkish/reputation/`):**
  - `provider`: `VillagerReputationProvider`, `VillagerSnitchProvider`, `IronGolemProvider`.
  - `mixin` (`src/main/resources/reputation.mixins.json`): `VillagerEntityMixin`, `IronGolemEntityMixin`, `TrackIronGolemTargetGoalMixin` sowie Interfaces unter `entity/passive/` (`VillagerEntityInterface`, `IronGolemEntityInterface`).
  - `util` & `nbt`: `ReputationStatus`, `util/cache/` (`CacheConfig`, `IronGolemCache`, `VillagerCache`), `nbt/ModNbtHelper`, `ReputationMod`.
- **Lokalisierung & Metadaten:** `src/main/resources/fabric.mod.json` und 9 Sprachdateien unter `src/main/resources/assets/reputation/lang/` (`de_de`, `en_us`, `ja_jp`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_hk`, `zh_tw`).
- **Ruf-Stufen (`ReputationStatus`):** `Friendly` (`>= 100`), `Trustworthy` (`1..99`), `Neutral` (`0`), `Suspicious` (`-99..-1`), `Hostile` (`<= -100`, aktiviert Snitch-Hinweis & Iron-Golem-Aggro).

## Build, Test & Ausführung

```powershell
.\gradlew.bat build      # Baut Jar + Sources-Jar unter build\libs\your-reputation-<mod>+jade.<mc>.jar
.\gradlew.bat runClient  # Startet Dev-Client (inkl. Jade) zum In-Game-Test
.\gradlew.bat runServer  # Startet Dev-Server
```

- **CI:** `.github/workflows/build.yaml` baut Pull Requests gegen `main` und `mc/*` mit Java 25.
- **Automatisierte Tooltip-Tests:** Falls ein Fabric Client-Gametest (`fabricApi.configureTests`) für Tooltip-Screenshots genutzt wird, diesen nur in einer separaten Scratch-Kopie ausführen (nicht ins Repo committen). Spielerblick im Test clientseitig über `player.lookAt` setzen, da serverseitiges `/tp ... facing` nicht zuverlässig greift.

## Branches, Versionierung & Release

- **`main`**: Minecraft 26.3 (`mod_version=0.3.0+jade.26.3`, Loader `0.20.1`).
- **`mc/26.2`**: Minecraft 26.2 (`mod_version=0.3.0+jade.26.2`, Loader `0.19.5`) – aktive Spielversion des Nutzers, wird parallel gepflegt.
- **Quellcode-Parität:** Die Java- und Ressourcen-Quellen beider Branches sind identisch; lediglich `gradle.properties` unterscheidet sich zwischen `main` und `mc/26.2`.
- **Releases:** GitHub Releases unter `OctoMiku01/your-reputation`, Tags `v<ver>-<mc>` (`v0.3.0-26.3` als Latest, `v0.3.0-26.2` nicht als Latest), Assets `your-reputation-<ver>+jade.<mc>.jar` + `-sources.jar`. Upstream-Publish-Tasks wurden bewusst entfernt.

## Wichtige Konventionen & Besonderheiten

- **`AGENTS.md` immer mitpflegen:** Sie ist die geräteübergreifende Erinnerung für dieses Projekt. Bei jeder Änderung an Architektur, Befehlen, Versionen, Branches, Entscheidungen oder Stolperfallen im selben Commit aktualisieren und Veraltetes ersetzen statt nur anzuhängen; keine Secrets oder privaten Daten eintragen. Gepusht wird nur nach Freigabe des Nutzers.
- **Kein dauerhafter Git-Worktree:** Der Nutzer möchte genau einen Projektordner für beide Branches; für Branch-Arbeit keinen permanenten Worktree anlegen.
- **Attribution & Support:** MIT-Lizenz; `fabric.mod.json` nennt `OctoMiku01` als Autor und `Aton-Kish` als Contributor. Bugs des 26.x-Ports gehören in dieses Fork-Repo, nicht an Upstream.
- **Parallele Pflege:** Änderungen immer für beide Branches (`main` und `mc/26.2`) nachziehen; kein Support-Ende für 26.2 ankündigen.
- **Git & Push:** Erst lokal bauen und testen; Commits/Tags nur nach ausdrücklicher Freigabe des Nutzers pushen oder releasen.
