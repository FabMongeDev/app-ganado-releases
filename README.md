# Control de Ganado: descargas

Registro de animales para la finca: catálogo con fotos, ficha de cada animal, crías, ventas e historial de cambios. Funciona sin internet.

## Descargar

Entra a **[Releases](../../releases/latest)** y descarga el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| Windows 10 u 11 | `Control-de-Ganado-x.y.z-win-x64.exe` |
| Mac con chip Apple (M1, M2, M3…) | `Control-de-Ganado-x.y.z-mac-arm64.dmg` |
| Mac con Intel | `Control-de-Ganado-x.y.z-mac-x64.dmg` |
| Linux | `Control-de-Ganado-x.y.z-linux-x86_64.AppImage` o `.deb` |

¿No sabes qué Mac tienes? Menú  → *Acerca de esta Mac*. Si dice «Chip Apple», usa `arm64`. Si dice «Procesador Intel», usa `x64`.

## Instalar

Por ahora los instaladores no están firmados, así que el sistema muestra un aviso la primera vez.

**Windows:** si aparece «Windows protegió su PC», toca *Más información* → *Ejecutar de todos modos*.

**Mac:** abre el `.dmg` y arrastra la app a *Aplicaciones*. La primera vez, haz clic derecho sobre la app → *Abrir* → *Abrir*.
Si dice que la app «está dañada», abre *Terminal* y escribe:

```
xattr -cr "/Applications/Control de Ganado.app"
```

**Linux:** al AppImage dale permiso de ejecución (`chmod +x`) y ábrelo. El `.deb` se instala con doble clic o con `sudo apt install ./archivo.deb`.

## Conectar el teléfono

1. Abre la app en la computadora y toca 📱 arriba a la derecha.
2. Con el teléfono en el mismo wifi, escanea el código QR con la cámara.
3. Si la computadora pregunta por el firewall, permite el acceso en **redes privadas**.

## Tus datos

Los datos se guardan solo en tu computadora:

- **Windows:** `%APPDATA%\Control de Ganado\datos`
- **Mac:** `~/Library/Application Support/Control de Ganado/datos`
- **Linux:** `~/.config/Control de Ganado/datos`

Haz copias de esa carpeta con frecuencia. El respaldo automático llega en una próxima versión.
