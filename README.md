# Engine C++17 + OpenGL ES 3.0 (iOS / GitHub Actions)

Motor 3D nativo en **C++17 + OpenGL ES 3.0** preparado para compilarse automáticamente en **GitHub Actions** (`macos-latest`) y generar un archivo **`EngineCpp3DiOS.ipa`** instalable en iPhone mediante **Feather**, **ESign** o **SideInstaller**.

## Cómo generar el `.ipa` en GitHub
1. Sube todo el contenido de esta carpeta a un repositorio en GitHub.
2. Entra a la pestaña **Actions** de tu repositorio.
3. Selecciona **Compilar IPA iOS (C++17 + OpenGL ES 3.0)** y toca **Run workflow** (o se ejecutará solo al subir cambios a `main`).
4. Cuando termine (marca verde), baja hasta **Artifacts** y descarga **`EngineCpp3DiOS-IPA`**.
5. Descomprime el archivo descargado en la app **Archivos** de tu iPhone para obtener **`EngineCpp3DiOS.ipa`** e instálalo con Feather, ESign o SideInstaller.

## Cómo cargar tus modelos `.glb` (Meshy / Mixamo)
Tienes dos formas:
- **Sin recompilar (directo en el iPhone):** Abre la app **Archivos** > **En mi iPhone** > **Engine C++17 3D**, pega tus archivos `.glb` (`personaje.glb`, `Kagune.glb`, etc.) y dentro de la app toca **RECARGAR GLB**.
- **Dentro del proyecto:** Coloca tus `.glb` en la carpeta `EngineCpp3DiOS/Models/` antes de ejecutar el Action en GitHub.
