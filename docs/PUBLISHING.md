# Publicacion De Artefactos Drake

Este repo es la base publica de dependencias para los plugins de DrakesCraft Labs. La regla practica:

1. Compila el plugin o libreria en su repo fuente.
2. Publica el jar aqui con `scripts/Publish-DrakeArtifact.ps1` o con el manifest `catalog/drake-artifacts.json`.
3. Haz commit y push de los archivos generados en este repo.
4. En el plugin consumidor, apunta a `https://maven.drakescraft.cl/`.
5. Valida con una cache Maven/Gradle temporal limpia.

## Publicar Un Artefacto

```powershell
.\scripts\Publish-DrakeArtifact.ps1 `
  -ArtifactFile "..\standalone-audit\NetworksV6-drake\target\NetworksV6-Drake-v11-SNAPSHOT.jar" `
  -ArtifactId "NetworksV6-drake" `
  -Version "11-SNAPSHOT" `
  -Description "Jar compilado de NetworksV6 Drake"
```

El script genera un POM minimo independiente, publica el jar en formato Maven y recalcula checksums.

## Publicar Desde Manifest

```powershell
.\scripts\Publish-DrakeManifest.ps1 -ManifestPath .\catalog\drake-artifacts.json
```

El manifest es la lista controlada de artefactos Drake que queremos exponer como base descargable. Se puede ir ampliando con los plugins del monorepo y los repos independientes.

## Politica

- Publica aqui solo artefactos que otros plugins necesiten o que queramos distribuir como base Drake controlada.
- Evita POMs que dependan de parents locales del reactor.
- Prefiere versiones con sufijo Drake cuando el codigo fue modificado por la organizacion.
- No publiques secretos, configs de servidor ni archivos de runtime.

## Universal 26.x coordinates

Separate line from 1.21.11 (different versions, so `~/.m2` entries never overwrite each other):

| Artifact | Version | Source | Bytecode |
|---|---|---|---|
| `slimefun-core` | `11.0-Universal-26.x-SNAPSHOT` | `Slimefun6` branch `main` | Java 25 |
| `infinitylib-drake` | `1.3.11-UNIVERSAL-26x-SNAPSHOT` | `DrakeInfinityLib` branch `port-26x` | Java 25 |

The universal core exposes the upstream `io.github.thebusybiscuit.slimefun4.*` packages. 26.x addons must build against these coordinates, not `11.0-Drake-1.21.11-SNAPSHOT`. Publish both with a minimal POM (no reactor parent) and declare `slimefun-core` as `provided` in the consumer.
