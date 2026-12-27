# gym nfc (Android)

App Dioxus para gestionar registros NDEF de pulseras/etiquetas NFC de gimnasio.

## Requisitos en tu máquina

1. **Rust** reciente (`rustup update`)
2. **Targets Android**:
   ```bash
   rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
   ```
3. **Android Studio** (SDK + NDK + platform-tools)
4. Variables de entorno (ajusta las rutas):
   ```bash
   export ANDROID_HOME=$HOME/Android/Sdk
   export NDK_HOME=$ANDROID_HOME/ndk/$(ls $ANDROID_HOME/ndk | tail -1)
   export JAVA_HOME=...   # JDK 17 o 21
   export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmdline-tools/latest/bin
   ```
5. **CLI de Dioxus**:
   ```bash
   cargo install dioxus-cli --locked
   # o: curl -sSL https://dioxus.dev/install.sh | sh
   ```

## Build release (APK)

Con dispositivo o emulador conectado (`adb devices`):

```bash
cd gym_nfc

# Desarrollo (hot-reload)
dx serve --platform android

# APK release
dx bundle --platform android --release
```

El APK queda en algo similar a:

```
dist/android/app-release.apk
# o
target/dx/.../app-release.apk
```

Instalar:

```bash
adb install -r dist/android/app-release.apk
```

## Logo

- Cabecera de la app con logo de pulsera (160×160, optimizado).
- Icono de la aplicación configurado en `Dioxus.toml` a partir de `assets/icon_256.png` y el logo.

## NFC

`src/nfc.rs` tiene la API lista (`read_ndef` / `write_ndef`).  
En el prototipo actual simula una lectura de socio.  
Para NFC **real** en Android hay que conectar el puente nativo (`NfcAdapter` + `Ndef`) en ese módulo.

Solo se contemplan registros NDEF legibles y autorizados. No se clonan UID ni tarjetas protegidas.

## Estructura

```
gym_nfc/
├── Cargo.toml          # feature mobile
├── Dioxus.toml         # platform android + icono + permisos NFC
├── assets/
│   ├── gym_nfc_wristband_logo.png
│   └── icon_*.png
└── src/
    ├── main.rs
    ├── nfc.rs
    └── storage.rs
```
