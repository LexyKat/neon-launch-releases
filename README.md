# Neon Launch — Releases y Catálogo Remoto

Repositorio oficial de distribución, auto-actualizaciones y configuración en vivo de **Neon Launch**.

## Descarga directa

- **Instalador Windows (v2.0.0):** [NeonLaunch_2.0.0_x64-setup.exe](https://github.com/LexyKat/neon-launch-releases/releases/latest/download/NeonLaunch_2.0.0_x64-setup.exe)
- **Endpoint de auto-actualización (Tauri v2):** `https://github.com/LexyKat/neon-launch-releases/releases/latest/download/latest.json`
- **Catálogo en vivo de instancias y anuncios:** `https://raw.githubusercontent.com/LexyKat/neon-launch-releases/main/catalog.json`

> Las actualizaciones del propio launcher y de los anuncios/instancias se reciben automáticamente sin que los jugadores tengan que reinstalar nada.

---

## Cómo editar anuncios, IPs o loader en 3 pasos (sin recompilar el launcher)

1. Abre [`catalog.json`](./catalog.json) en este repositorio y pulsa el icono de **lápiz (Edit this file)**.
2. Edita la sección deseada:
   - **Anuncios:** modifica `defaultAnnouncements` dentro de cada instancia (`tag`, `title`, `summary`, `imageUrl`, `accent`, `featured`).
   - **IP del servidor:** cambia `"serverAddress"` (por ejemplo, `"fragmentado.datho.st"` o `""` si aún no tiene IP).
   - **URL de mods (`manifestUrl`):** apunta al `manifest.json` de cualquier release tag de `LexyKat/mi-mc-modpack`.
3. Pulsa **Commit changes** en la rama `main`. La próxima vez que los jugadores abran Neon Launch (o pulsen el botón de actualizar), verán los cambios al instante.

### Alternar `servidor-principal` entre Forge 1.20.1 y Fabric 26.3

Por defecto, `servidor-principal` apunta al pack de **Forge 1.20.1 (`47.4.28`)** en el tag `pack-servidor-principal`. Si deseas conectarte al servidor actual en **Fabric 26.3**, reemplaza su bloque `loader`, `javaVersion` y `manifestUrl` en `catalog.json` por:

```json
"loader": {
  "type": "fabric",
  "mcVersion": "26.3"
},
"javaVersion": 25,
"manifestUrl": "",
```

Cuando quieras volver a **Forge 1.20.1** con el modpack empaquetado, restaura:

```json
"loader": {
  "type": "forge",
  "mcVersion": "1.20.1",
  "loaderVersion": "47.4.28"
},
"javaVersion": 17,
"manifestUrl": "https://github.com/LexyKat/mi-mc-modpack/releases/download/pack-servidor-principal/manifest.json",
```

---

## Publicar nuevas versiones desde `D:\Launcher`

- **Publicar un modpack en `LexyKat/mi-mc-modpack` (por tag, sin pisar `Latest`):**
  ```powershell
  npm.cmd run publish:pack -- --source "<ruta-instancia>" --tag "pack-servidor-principal" --version "1.0.1" --minecraft "1.20.1" --loader "forge" --loader-version "47.4.28" --server "fragmentado.datho.st" --no-servers-dat
  ```
- **Compilar, firmar y publicar una nueva versión del launcher:**
  1. Sube `"version"` en `D:\Launcher\src-tauri\tauri.conf.json` (y `Cargo.toml` / `package.json`).
  2. Ejecuta:
     ```powershell
     npm.cmd run publish:launcher -- --notes "Descripción breve de cambios"
     ```
