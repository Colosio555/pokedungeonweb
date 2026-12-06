# Pokédungeon Web

Cliente para navegador de Pokédungeon, exportado con Godot 4.7.2. Mantén juntos `index.html`, `index.js`, `index.wasm`, `index.pck`, los archivos de audio auxiliares y los íconos.

## Desplegar en Vercel

1. Importa este repositorio en Vercel y selecciona la rama `main`.
2. Usa la raíz del repositorio como **Root Directory** y **Other** como **Framework Preset**.
3. No hace falta compilar el juego en Vercel: `vercel.json` deja vacío **Build Command** y sirve la raíz como **Output Directory**.
4. Pulsa **Deploy**.

El juego se exportó sin hilos, por lo que no requiere encabezados de aislamiento para SharedArrayBuffer. Para probarlo localmente, sirve esta carpeta desde un servidor HTTP.

## Conexión al juego multijugador

Este repositorio aloja el cliente web. La API y los WebSockets del juego se ejecutan en los nodos Node del proyecto principal, conectados a PostgreSQL en Supabase.

Para jugar desde la página publicada:

- Los nodos deben ser accesibles desde Internet mediante **HTTPS** para la API y **WSS** para los sockets.
- Configura `WEB_ORIGINS` en los nodos con el origen exacto de la página de Vercel, por ejemplo `https://TU-PROYECTO.vercel.app`.
- Cada nodo debe anunciar su dirección WSS pública en `PUBLIC_WS_URL`.
- En la pantalla de acceso del juego introduce la URL HTTPS de la API. Las direcciones privadas de una LAN y `127.0.0.1` no conectan a tus servidores desde las computadoras de otros jugadores por Internet.

El cliente web carga automáticamente `client-config.json` desde este sitio. El APK actualizado consulta el mismo archivo en `https://pokedungeon-xi.vercel.app/client-config.json`. El archivo contiene únicamente la URL HTTPS de la API y las direcciones de descubrimiento; no lleva contraseñas ni tokens. Si cambia el servidor público, actualiza este JSON y `PUBLIC_WS_URL` en el nodo. La dirección también puede introducirse manualmente en la pantalla de acceso.

La conexión de demostración utiliza un Quick Tunnel de Cloudflare: su dirección puede cambiar al reiniciar el contenedor del túnel. Para un despliegue permanente se necesita un nombre de servidor estable.

La publicación del cliente no publica automáticamente los nodos. La contraseña de PostgreSQL y las demás credenciales del backend se configuran únicamente en esos nodos.

## Actualizar

Exporta de nuevo el perfil **Web** desde el proyecto Godot y reemplaza todos sus archivos generados en este repositorio antes de crear el siguiente commit. No mezcles archivos de exportaciones diferentes.
