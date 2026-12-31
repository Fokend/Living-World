[Русский](../README.md) | [English](README.en.md) | [Қазақша](README.kk.md) | **Español**

# Living World

![Paper 1.21.11](https://img.shields.io/badge/Paper-1.21.11-blue)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red)

Sistema persistente de simulación del mundo para **Svekla SMP**: ecología regional, crecimiento y abandono de asentamientos, simulación abstracta de fauna, influencia de grupos y crónica histórica del mundo.

- **Plataforma:** Paper `1.21.11` (`api-version: 1.21`), Java 21
- **Compilación:** Gradle wrapper (`./gradlew build`)
- **Almacenamiento:** SQLite (modo WAL); el controlador JDBC lo descarga Paper mediante `libraries` en `plugin.yml`
- **Versión compilada:** [GitHub Releases](https://github.com/Fokend/Living-World/releases/latest)

---

## Instalación

1. Coloca `LivingWorld-1.0.0.jar` en la carpeta `plugins/` de un servidor Paper 1.21.11.
2. Inicia el servidor. Paper descargará `sqlite-jdbc` automáticamente (en servidores sin internet, copia `sqlite-jdbc-3.46.1.3.jar` en `libraries/org/xerial/sqlite-jdbc/3.46.1.3/`).
3. Ajusta `plugins/LivingWorld/config.yml` (mundos, tamaño de región) y opcionalmente `messages.yml`.
4. Aplica los cambios con `/lwadmin reload`.

> El tamaño de región (`general.region-size-chunks`) queda fijado en la base de datos al primer inicio. Cambiarlo requiere eliminar `living-world.db`.

---

## Cómo funciona

El mundo se divide en regiones (256×256 bloques por defecto) que registran la huella de los jugadores:

| Acción del jugador | Consecuencia regional |
|---|---|
| Talar árboles naturales | Baja la cobertura forestal, sube la explotación y cae la estabilidad |
| Plantar y hacer crecer árboles | El bosque se recupera; el jugador suma mérito de «guardián natural» |
| Cazar animales **salvajes** | Baja la población del grupo; si se agota, se reducen los spawns naturales |
| Construir, criar animales, permanecer en la zona | Aumenta el desarrollo: Asentamiento → Asentamiento Activo |
| Comerciar con aldeanos | El asentamiento puede convertirse en Centro Comercial |
| Abandonar un asentamiento | Tras 14 días de tiempo activo del servidor pasa a Abandonado y la naturaleza lo reclama |
| Dejar la naturaleza en paz | Bosque, fauna y estabilidad se regeneran progresivamente |

**No penaliza:** granjas (animales criados, invocados o nombrados no cuentan como salvajes), desmontar troncos colocados por jugadores ni minería habitual. El plugin **nunca modifica bloques ni destruye construcciones**.

### Estados de región

`Naturaleza Virgen → Asentamiento Emergente → Asentamiento Activo → Centro Comercial`, además de `Asentamiento Abandonado` y `Región Agotada`. Las transiciones usan histéresis y 30 minutos de confirmación para evitar parpadeos de estado.

---

## Comandos y permisos

Alias: `/lw`, `/livingworld`, `/mir`.  
Permisos: `livingworld.use` y `livingworld.name` (todos), `livingworld.admin` (OP).

| Comando | Descripción |
|---|---|
| `/world` | Estado global del mundo, estabilidad media y eventos recientes |
| `/world region` | Detalles de la región actual: nombre, estado, desarrollo, influencia y guardianes |
| `/world ecology` | Bosque, estabilidad, explotación, recuperación y tendencias de fauna |
| `/world history [all] [página]` | Crónica regional o mundial |
| `/world top [developed\|stable\|damaged\|trade\|green]` | Clasificación de regiones |
| `/world name <nombre>` | Nombrar un asentamiento (grupo con mayor influencia) |
| `/world hud`, `/world notify` | Activar/desactivar BossBar y ActionBar (guardado en PDC) |
| `/lwadmin reload\|save\|stats\|inspect\|set\|simulate\|reset\|purge-history` | Administración y diagnóstico |

---

## Arquitectura y rendimiento

- **Acumuladores O(1):** los eventos incrementan contadores ligeros que se consolidan cada minuto sin escanear chunks ni entidades.
- **Fórmulas analíticas (`dt`):** las regiones descargadas no ocupan memoria y se actualizan exactamente al volver a cargarse.
- **Sin carga forzada de chunks** y persistencia segura con **SQLite WAL** en un hilo dedicado de almacenamiento con cola acotada.
- **API pública:** `LivingWorldApi` vía Bukkit `ServicesManager` (`registerInfluenceResolver`, `recordTrade`, `regionAt`) más los eventos `RegionStateChangeEvent` y `WorldHistoryEvent`.

---

## Compilación y pruebas

```bash
./gradlew build
```

Cuenta con **46 pruebas unitarias** (`./gradlew test`) y validación en servidor real Paper 1.21.11.

---

## Licencia y autor

© 2026 **Fokend**. [Todos los derechos reservados](../LICENSE).  
El uso, la copia, la modificación y la distribución requieren permiso escrito del autor. La distribución con otro nombre dará lugar a acciones legales.  
Autor: **Fokend**.
