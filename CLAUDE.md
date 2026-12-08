# DeliveryOS Rider (app Android del repartidor)

## Que es
Shell de Capacitor que carga el sitio en vivo: `server.url` = `https://deliveryosapp.com/rider/login` (`capacitor.config.json`; sin `?bypass` desde el 2026-11-24), `android.useLegacyBridge: true`. Paquete `com.deliveryosapp.rider`, repo `github.com/JhonToledo/deliveryos-rider`.
**Toda la UI y la logica viven en el backend** (repo `deliveryos`, `templates/rider/dashboard.html` y `app.py`). Cambios de HTML/CSS/JS/backend NO requieren recompilar; solo plugins, permisos, canales, iconos o `capacitor.config.json`. Lee primero el `CLAUDE.md` del repo `deliveryos` (reglas generales, dark mode, paleta, sin guion largo).

## Que aporta lo nativo (prioridad maxima de las 3 apps)
- **GPS en segundo plano**: `@capacitor-community/background-geolocation` + `@capacitor/geolocation`. **`useLegacyBridge: true` es obligatorio**: sin el, el GPS se corta a los 5 min (bug conocido del plugin). El dashboard usa `_CAP_NATIVE` (`Capacitor.isNativePlatform()`) para cambiar entre `navigator.geolocation` y el plugin, y reporta por socket + `POST /api/rider/position` como respaldo.
- **Push FCM** (`@capacitor/push-notifications`): oferta de pedido (`rider_offer`, 60 s para aceptar) y mensajes del chat con el cliente. Token via `POST /api/rider/fcm-token`.
- `@capacitor/haptics` y permiso `VIBRATE`.
- `MainActivity.java`: crea el canal **`ofertas_v2`** (sonido `res/raw/alerta_pedido.mp3`, vibracion ~3 s), borra `ofertas_v1`, y pide la exencion del ahorro de bateria (no insiste antes de 12 h).

## Reglas que no se pueden olvidar
- **Canales Android inmutables**: si cambia sonido o vibracion, id nuevo (`ofertas_v3`) en `MainActivity.java`, `PUSH_CHANNEL_RIDER` de `app.py` (repo deliveryos) y el borrado del canal viejo.
- `res/raw`: minusculas, sin guiones, sin empezar por digito (`alerta_pedido.mp3` = `static/3_firma_doble.mp3` del servidor).
- `appendUserAgent: DeliveryOSRider/<build>` (hoy 4) para que el dashboard distinga el APK; subirlo con `versionCode`/`versionName` (hoy 4 / 1.3, desde el 2026-12-07).
- El `server.url` **ya no lleva `?bypass=`** (quitado el 2026-11-24, paso M15: la tienda esta abierta). Si algun dia se vuelve a cerrar con `COMING_SOON=1`, el rider no llegaria al login. No volver a meter la clave en una app que va a las tiendas.
- `node_modules/` e `.idea/` no se versionan.

## Compilar (Windows, sin Android Studio)
```bash
export JAVA_HOME="$LOCALAPPDATA/Programs/jdk/jdk-21.0.12.1+1"
export ANDROID_HOME="$LOCALAPPDATA/Android/Sdk"
npx cap sync android
cd android && ./gradlew.bat assembleDebug --no-daemon     # APK en android/app/build/outputs/apk/debug/
```
En un equipo nuevo falta `android/local.properties`: `sdk.dir=C:/Users/<usuario>/AppData/Local/Android/Sdk`. Entorno completo en el CLAUDE.md de `deliveryos`, seccion "Compilacion de las apps". Copia el APK a `deliveryos/apk/` (ignorada por git) para instalarlo. Firebase: `android/app/google-services.json` (proyecto "deliveryosapp").

## Firma de lanzamiento para Google Play (paso M17, 2026-11-24)
- Play pide un `.aab` firmado; un APK de depuracion no sirve. Con Play App Signing la llave nuestra es la **llave de subida** (la definitiva la guarda Google).
- **Una sola llave para las tres apps**: `C:\Users\jairo\DeliveryOS-firma-android\deliveryos-subida.jks` (alias `upload`, RSA 4096, valida hasta 2054), FUERA de todo repositorio. La contraseña la eligio el dueño y no esta en ningun archivo: nunca pedirla en el chat ni pasarla escrita en un comando. Huella SHA-256 del certificado (publica): `4D:90:1C:FC:2F:58:7E:5D:E1:2E:7C:26:58:7D:4F:8A:CB:87:23:0C:14:A8:DE:36:B7:43:00:08:20:B0:B4:2C`.
- `build.gradle` no tiene `signingConfig` a proposito: se compila sin firmar y firma `C:\Users\jairo\DeliveryOS-firma-android\firmar.ps1`, que ejecuta **el dueño** (pide la contraseña en su terminal y la borra al terminar). Al lado hay un `LEEME.txt`.
- Version nueva: subir `versionCode` (Play no acepta dos veces el mismo) y `versionName` en `android/app/build.gradle` (y el numero de `appendUserAgent` si la app lo usa), `npx cap sync android`, `cd android && ./gradlew.bat clean bundleRelease --no-daemon`, y el dueño ejecuta `firmar.ps1`. El programa firma las TRES apps a la vez: las tres deben estar compiladas. Salen en `C:\Users\jairo\Documents\DeliveryOS-AAB\` junto con `verificacion-de-firma.txt`.
- `clean` borra `android/app/build`: antes, copiar cualquier APK que se quiera conservar.
- Primer paquete firmado (2026-11-24): `DeliveryOS-Repartidor-1.2-codigo3.aab`. Revisado por dentro: paquete, version, API 36, no es de depuracion, abre la direccion correcta sin `?bypass` y esta firmado con la llave nueva. **No probado en un telefono**. Subirlo a Play Console lo hace el dueño.
- Un telefono con el APK de depuracion instalado debe **desinstalarlo** antes de instalar la app desde Play (la firma es distinta).

## Página «Sin conexión» y navegación en iPhone (2026-12-07)
- `www/offline.html` (con `www/offline-logo.png`): copia de la página «Sin conexión» del sitio (`templates/offline.html` del repo deliveryos). Capacitor la abre con `server.errorPath` cuando la pantalla del sitio no puede cargar, por ejemplo la primera vez que se abre la app sin internet (después lo cubre el service worker del sitio). Comprueba la señal con `https://deliveryosapp.com/api/version` (modo `no-cors`: la respuesta no se lee) y al volver abre `server.url`; claro u oscuro según el teléfono; si la app vuelve aquí tres veces en 30 s deja de reintentar sola. En Android esa página no tiene los plugins de Capacitor (no los usa). Si cambia la página del sitio, copiar aquí el cambio (guion `preparar_apps.py` de la sesión, no versionado: la página es este archivo).
- `server.allowNavigation` lleva `deliveryosapp.com`: en iPhone Capacitor abre en Safari toda navegación de la ventana principal cuya dirección no empiece por `server.url` (por ejemplo del login al panel o a `/track/...`); con el dominio en la lista se queda en la app. En Android no cambia nada (ahí decide el dominio).
- Probado en Chromium (claro, oscuro, sin señal y vuelta con señal). **No probado en un teléfono.**

## Flujo de trabajo
Documenta aqui todo cambio nativo. Commits en espanol, primera linea maximo 72 caracteres.

## iOS (fase F7, 2026-11-24): proyecto creado en Windows, SIN compilar ni probar
**Estado**: la carpeta `ios/` existe (`npx cap add ios`: Capacitor 8 con Swift Package Manager, iOS 15 o superior) y está configurada, pero **nunca se ha abierto en Xcode ni compilado**: esta PC es Windows y no hay Mac. Bundle id `com.deliveryosapp.rider`, nombre en pantalla «DeliveryOS Rider», versión 1.0 (compilación 1). Nada de esto toca el APK de Android (excepto lo que se avisa abajo).
**Qué se configuró**:
- `ios/App/App/Info.plist`: permisos con texto en español (ubicación mientras se usa y siempre, cámara y fotos (el registro sube foto, cédula y licencia)), modos en segundo plano (`location` y `remote-notification`) y `ITSAppUsesNonExemptEncryption = false`.
- `ios/App/App/App.entitlements` (`aps-environment` y `com.apple.developer.usernotifications.time-sensitive`: las ofertas de pedido atraviesan No molestar), enlazado en `project.pbxproj` (Debug y Release). El `aps-environment` queda en `development`; Xcode lo pasa a `production` al firmar para la App Store.
- `ios/App/App/AppDelegate.swift`: entrega al plugin de push el token (y el error) de registro; usa Firebase solo si está enlazado (ver «Push» abajo).
- `capacitor.config.json`: bloque `ios` (`contentInset: never`, porque las zonas seguras las maneja el sitio con `viewport-fit=cover`, y `appendUserAgent: DeliveryOSRider/ios-1`).
- Icono (1024x1024 sin transparencia, como exige la App Store) y pantalla de carga con el logo sobre `#1A202C`, generados con `scripts/gen_ios_assets.py` (`python scripts/gen_ios_assets.py ios/App/App/Assets.xcassets`).
- `codemagic.yaml`: plantilla **sin probar** para compilar y subir a TestFlight desde la nube.
- Comprobado desde Windows (87 comprobaciones estáticas entre los 3 proyectos): llaves del `project.pbxproj` balanceadas, `Info.plist` y entitlements legibles, imágenes de las medidas correctas, `Package.swift` con Capacitor 8 y `codemagic.yaml` con sintaxis válida. **No se compiló nada.**
**Regla**: `ios/App/CapApp-SPM/Package.swift` lo regenera Capacitor en cada `npx cap sync` (no editarlo a mano) y apunta a los plugins dentro de `node_modules`: antes de compilar siempre `npm ci`. `ios/App/App/public` y `ios/App/App/capacitor.config.json` se generan con `npx cap sync ios` y no se versionan.

**Lo que falta (en este orden; nada de esto se puede hacer desde Windows)**:
1. **Cuenta de Apple Developer Program** (99 USD al año) y crear la app en App Store Connect con el bundle id `com.deliveryosapp.rider` (de ahí sale el «Apple ID» numérico que pide `codemagic.yaml`).
2. **Compilar sin Mac**: Codemagic. Crear la integración con App Store Connect (clave de API `.p8` con rol App Manager), ponerle el nombre `DeliveryOS_ASC` (o cambiarlo en `codemagic.yaml`), poner `APP_STORE_APPLE_ID` y lanzar el flujo `ios-testflight`. La plantilla no se ha corrido nunca: el primer intento puede pedir ajustes (versión de Xcode, número de compilación, firma).
3. **Push (FCM)**: en Firebase (proyecto `deliveryosapp`) agregar una app iOS con el bundle id `com.deliveryosapp.rider` y descargar `GoogleService-Info.plist`; subir la llave APNs (`.p8`) en Firebase > Configuración del proyecto > Cloud Messaging > Configuración de la app de Apple; y agregar al target `App` el paquete `https://github.com/firebase/firebase-ios-sdk` con el producto `FirebaseMessaging` y el plist como recurso (en Xcode: File > Add Package Dependencies; sin Mac se puede hacer editando `ios/App/App.xcodeproj/project.pbxproj`, trabajo que se hace desde Windows cuando se tenga el plist). **El `AppDelegate.swift` ya está listo**: usa Firebase solo si el paquete está enlazado y el plist existe (`#if canImport`). Sin esto la push entrega el token de APNs y el servidor lo rechaza con 400 `apns_token` (necesita el de FCM).
4. **Sonido de la alerta**: convertir `static/3_firma_doble.mp3` del repo `deliveryos` a `alerta_pedido.caf` (en una Mac `afconvert -f caff -d LEI16 3_firma_doble.mp3 alerta_pedido.caf`; con ffmpeg `-f caf`, máximo 30 s) y agregarlo al paquete de la app; sin él las ofertas y los pedidos nuevos suenan con el sonido normal de iOS (`send_push` arma el bloque APNs con `<sonido>.caf`).
5. **Probar** en el simulador y después en un iPhone real con TestFlight: isla y barra de inicio (el sitio usa `viewport-fit=cover` y `env(safe-area-inset-*)`; si se ve doble margen, revisar `contentInset`), teclado abierto (cómo reduce la pantalla), giro a horizontal, modo oscuro, notificación con la app cerrada y su sonido, **GPS con la pantalla bloqueada** (no es fiel en el simulador: solo se prueba en un iPhone real) y la subida de documentos.
6. **App Store**: textos de privacidad («Privacidad de la app»), capturas, cuenta de prueba para el revisor y las guías de abajo.

**Riesgos propios de esta app**:
- `@capacitor-community/background-geolocation` declara Capacitor 7 en su `package.json` (el `cap sync` avisa «built for Capacitor 7») pero su `Package.swift` pide `from: 8.0.0` y se registra con `CAPBridgedPlugin`: debería resolver y funcionar; hay que confirmarlo en un iPhone real. En iOS el plugin muestra la barra azul de ubicación en segundo plano.
- `useLegacyBridge` es solo de Android: en iOS no aplica.
- Guía 4.2 de la App Store (apps que solo envuelven un sitio): explicar en las notas de revisión que usa GPS en segundo plano y notificaciones nativas, y dar una cuenta de repartidor aprobada. Guía 5.1.1(v): hay que poder **eliminar la cuenta dentro de la app** si se puede crear una (el repartidor se registra en la app y hoy esa opción NO existe: falta de producto).
