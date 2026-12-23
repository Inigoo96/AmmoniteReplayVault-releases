**🇪🇸 Español** | [🇬🇧 English](README.en.md)

# Ammonite Replay Vault

**Guarda automáticamente tus grabaciones F2 de The Isle: Evrima antes de que el juego las borre o las sobrescriba.** Funciona en segundo plano, en tu propio equipo, sin cuenta ni conexión obligatoria. Después te ayuda a organizarlas, protegerlas y recuperarlas.

> ⚠️ Herramienta **no oficial**. Sin afiliación con The Isle, Afterthought LLC, Steam/Valve ni ningún servidor.

---

## Descargar

Ve a la pestaña **[Releases](../../releases)** y descarga el instalador más reciente (`AmmoniteReplayVault-Setup-x.y.z.exe`).

- Para **Windows 11 de 64 bits**.
- **No** necesita permisos de administrador (se instala solo para tu usuario).
- ⚠️ **Descárgala solo desde aquí**, desde esta página de GitHub. No te fíes de copias de otros sitios.

### El aviso de Windows (SmartScreen)

Al abrir el instalador, Windows mostrará una pantalla azul del tipo *"Windows protegió tu PC"*. **Es normal**: aparece en casi todas las apps pequeñas que todavía no están firmadas con un certificado de pago. No significa que haya nada malo.

👉 Pulsa **"Más información"** y luego **"Ejecutar de todas formas"**.

Si quieres asegurarte de que el archivo no se ha manipulado, puedes comprobar su huella SHA-256 (el `.sha256` está junto al instalador en cada release). En PowerShell:

```powershell
Get-FileHash .\AmmoniteReplayVault-Setup-0.1.0.exe -Algorithm SHA256
```

Debe coincidir con la huella publicada en el release.

También puedes consultar el análisis del instalador en **[VirusTotal](https://www.virustotal.com/gui/file/48f7ff6068192970f6b66b053cd6a62e8f607bfcf2160fa3ddd380db443ab6a3)**. Al no estar firmada con un certificado de pago, algún motor heurístico de IA puede dar un falso positivo aislado; los antivirus principales (Microsoft Defender, Kaspersky, BitDefender, ESET…) la dan limpia.

---

## Actualizaciones

La app comprueba sola si hay una versión nueva y te avisa dentro de ella: **actualizas con un clic, sin reinstalar nada a mano**. Puedes desactivar esa comprobación en la primera configuración o en Ajustes.

---

## ¿Un fallo o una idea?

Cuéntanoslo en la pestaña **[Issues](../../issues/new/choose)**. Cuanto más detalle (tu versión de Windows, qué hacías, qué esperabas), más fácil es arreglarlo. Puedes adjuntar el diagnóstico que la propia app sabe exportar desde Ajustes (no incluye el contenido de tus grabaciones).

---

## Privacidad

Tus grabaciones y tus datos **se quedan en tu equipo**. La app no sube tus replays a ningún sitio ni te pide una cuenta. Las grabaciones contienen datos de otros jugadores (nombres, SteamID), así que trátalas con cuidado al compartirlas.

## Licencia

Software **gratuito de código cerrado**. Se puede usar y compartir gratis; no se puede vender, modificar, redistribuir cambiado ni descompilar. Sin garantía. El texto completo (`LICENSE.txt`) se muestra durante la instalación.
