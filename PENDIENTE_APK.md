# ⚠️ PENDIENTE: publicar el APK de AutoFrenos Oriente v29

**Esto se hace en la PC que tiene la llave original de firma de Android.**
La PC desde donde se publicó Windows/web (19/12/2026) tiene otra llave: un APK
compilado allá NO se instala encima del que ya tienen los celulares, por eso
no se publicó. Nadie debe desinstalar ni instalar nada en los celulares.

## Estado
- El código de v29 ya está en GitHub (rama principal). Incluye el arreglo de
  pestañas: al cerrar una con la X ya no se borra el contenido de las demás.
- El release **v29** ya existe en GitHub con el instalador de Windows.
  **Le falta el APK.** Mientras no lo tenga, los celulares siguen en v28
  sin aviso de actualización (no da errores).

## Pasos (en la PC con la llave original)
1. `git pull`
2. Verificar que la llave de esta PC es la correcta. La huella SHA-256 del
   certificado de todos los APK publicados hasta ahora es:
   `6feaf066f8ac90b745f381e2050f5c7cf8ba43de1ec4eab4e609c754897c002b`
   ```
   keytool -list -v -keystore %USERPROFILE%\.android\debug.keystore -storepass android
   ```
   La línea `SHA256:` debe coincidir (aparece con dos puntos: 6F:EA:F0:66:...).
   **Si no coincide, NO publicar.**
3. `flutter build apk --release`
4. Confirmar la firma del APK generado (debe dar la misma huella del paso 2):
   ```
   apksigner verify --print-certs build\app\outputs\flutter-apk\app-release.apk
   ```
5. Subirlo al release que ya existe:
   ```
   copy build\app\outputs\flutter-apk\app-release.apk AutoFrenosOriente29.apk
   gh release upload v29 AutoFrenosOriente29.apk -R hviera01/AutoFrenosOriente
   ```
6. Borrar este archivo (y la nota en CLAUDE.md), commit y push.
