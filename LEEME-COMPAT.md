# Stremio Native 1.0.6 — Windows UTF-8 compatibility build

Este paquete contiene el parche de código y un workflow de GitHub Actions. **No contiene un ejecutable compilado ni verificado.**

## Problema

En Windows, libtorrent puede enviar diagnósticos y metadatos que no son UTF-8. El constructor estricto de `rust::String` en CXX lanza una excepción ante bytes inválidos. Al atravesar una frontera FFI que no devuelve `Result`, la excepción puede terminar el proceso (`0xC0000409`, `ucrtbase.dll`). Véase el análisis público en https://github.com/stremio-native/stremio-native/issues/61#issuecomment-7231339621.

## Contenido

- `patches/libtorrent-utf8.patch`: reemplaza las conversiones estrictas de texto externo de libtorrent por `rust::String::lossy`. Conserva UTF-8 válido y sustituye secuencias inválidas; no altera la lógica de descarga o reproducción. En cadenas inválidas, algunos caracteres pueden quedar representados por U+FFFD.
- `.github/workflows/windows-compat.yml`: compila Stremio Native 1.0.6 para Windows x64 en un runner estándar `windows-2025`. Verifica y aplica el parche al checkout exacto del stream-server, compila el programa, crea el instalador y genera un SHA-256.

## Compilar desde un fork

1. Crear un fork de https://github.com/stremio-native/stremio-native con la rama `main`.
2. Incorporar los dos archivos anteriores en sus rutas exactas, conservando el resto de la fuente y sus submódulos.
3. Si GitHub deshabilitó Actions por tratarse de un fork, habilitarlo manualmente en la pestaña Actions. Ejecutar `Windows compatibility build` desde `main`.
4. Al terminar el job, descargar el artefacto `Stremio-Native-v1.0.6-UTF8-Compat-Windows-x64`. Contiene `StremioSetup-v1.0.6-utf8-compat-x64.exe` y `SHA256SUMS.txt`.
5. Verificar el SHA-256, instalar y probar con contenido autorizado. Si persiste el cierre, recopilar el nuevo `crash.log`: este cambio se basa en una causa documentada del mismo código de excepción, no en un minidump confirmado del equipo de destino.

La fuente original de Stremio Native está bajo GPL-3.0-only; el wrapper de libtorrent-sys declara MIT. Se preserva la atribución y la licencia del proyecto original. Este trabajo no es una publicación oficial de sus mantenedores.
