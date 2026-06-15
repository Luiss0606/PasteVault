<div align="center">

<img src="src-tauri/icons/icon.png" alt="PasteVault" width="120" />

# PasteVault

**Historial de portapapeles nativo para macOS, escrito en Rust.**

Vive en la *menu bar* y guarda tus últimos **40** elementos copiados —texto e
imágenes— para que nada se pierda al copiar encima. Como el portapapeles de
Windows (Win+V), pero nativo de Mac.

```sh
curl -fsSL https://raw.githubusercontent.com/Luiss0606/PasteVault/main/scripts/install.sh | bash
```

</div>

---

## Características

- **Panel flotante estilo Win+V** — se abre desde el ícono de la menu bar o con
  **⌘⇧V** desde cualquier app. UI nativa-like con *vibrancy* de macOS.
- **Búsqueda instantánea** + filtro por tipo (texto / imagen), previews de
  texto, thumbnails de imágenes, timestamps relativos y atajos **⌘1–⌘9**.
- **Pegar con un click** — click o Enter en un ítem lo devuelve al portapapeles
  (listo para ⌘V) y el panel se oculta solo.
- **Selección múltiple** — marca varios ítems y cópialos juntos, o arrástralos
  (*drag-out*) directo a Finder, Notas o cualquier editor.
- **Deduplicación** — copiar algo que ya está en el historial lo sube al tope
  en vez de duplicarlo.
- **Persistencia** — el historial sobrevive reinicios (índice JSON + PNGs).
- **Inicio automático** — toggle que instala un LaunchAgent para arrancar al
  encender la Mac. Sin ícono en el Dock (app tipo agente, solo menu bar).
- **Auto-actualización** — revisa GitHub Releases cada 6h; un click descarga,
  reemplaza la app y la relanza.

## Instalación

```sh
curl -fsSL https://raw.githubusercontent.com/Luiss0606/PasteVault/main/scripts/install.sh | bash
```

El script descarga el último release, instala **PasteVault.app** en
`/Applications` y la abre. Después: despliega el menú de la barra y activa
**Iniciar con el sistema**. A partir de ahí la app se actualiza sola con cada
release.

> [!NOTE]
> Descargar con `curl` evita el atributo de *quarantine*, así que Gatekeeper no
> muestra ningún aviso pese a la firma ad-hoc (sin cuenta de Apple Developer).

### Modo desarrollo

Requiere `cargo install tauri-cli`.

```sh
cargo tauri dev    # corre la app en local (updater desactivado)
cargo test         # unit tests de historial, storage y panel
```

## Uso

| Acción | Cómo |
| --- | --- |
| Abrir el panel | Click en el ícono de la menu bar, o **⌘⇧V** |
| Pegar un ítem | Click / Enter sobre él, luego **⌘V** en tu app |
| Acceso rápido | **⌘1**–**⌘9** sobre los primeros 9 ítems |
| Buscar / filtrar | Escribe en la barra; alterna texto / imagen |
| Selección múltiple | Marca varios y **Copiar**, o arrastra fuera (Finder, Notas…) |
| Limpiar historial | Botón **Limpiar** en el panel |

## Arquitectura

Backend 100% Rust (Tauri 2) + panel en HTML/CSS/JS *vanilla* (`ui/`, sin Node
ni bundler).

| Módulo (`src-tauri/src/`) | Responsabilidad |
| --- | --- |
| `watcher.rs` | Detecta cambios vía `NSPasteboard.changeCount` (polling 400ms) y lee texto/imagen con `arboard`; hilo dedicado (NSPasteboard no es `Send`) |
| `history.rs` | Cola de 40 ítems, dedupe por contenido, promoción al tope |
| `item.rs` | Modelo de ítem (texto / imagen) y hash de contenido (FNV-1a) |
| `storage.rs` | Persistencia: `history.json` + imágenes PNG, y migración del dir legacy |
| `panel.rs` | DTOs y helpers (previews, URLs, timestamps) para la UI |
| `autostart.rs` | LaunchAgent para inicio automático |
| `updater.rs` | Auto-update desde GitHub Releases (check 6h, swap de .app, relaunch) |
| `main.rs` | Tauri: tray, ventana con vibrancy, comandos, hotkey global, hilos |

Los datos viven en `~/Library/Application Support/PasteVault/`.

> [!TIP]
> ¿Vienes de una versión previa (`clipboard_saver`)? PasteVault migra tu
> historial automáticamente en el primer arranque copiando el directorio de
> datos antiguo. El directorio legacy queda intacto.

## Notas de macOS

> [!IMPORTANT]
> En macOS 15.4+ el sistema puede mostrar un aviso de privacidad la primera vez
> que la app lee el portapapeles. Es esperado: leer el portapapeles es
> exactamente lo que hace esta app.

> [!WARNING]
> El historial se guarda en disco **sin cifrar**. Si copias una contraseña,
> quedará en `~/Library/Application Support/PasteVault/` hasta que salga del
> historial o uses **Limpiar historial**.

Si alguna vez aparece el aviso "Apple could not verify…", límpialo con:

```sh
xattr -dr com.apple.quarantine "/Applications/PasteVault.app"
```

## Flujo de desarrollo y despliegue

```
develop ──► trabajo diario; CI corre fmt + clippy + tests (ci.yml)
   │
   └─ PR develop → main
main    ──► release.yml: tests → bundle .app → release v0.3.N (PasteVault.app.zip)
                  │
                  └─► la app instalada detecta el release y se auto-actualiza
```

- Commits convencionales (`feat:`, `fix:`, `ci:`, `docs:`…).
- Versionado automático: `v0.3.N` con N = número de run de Actions.
- Convención completa en [.claude/skills/release-flow/SKILL.md](.claude/skills/release-flow/SKILL.md).
