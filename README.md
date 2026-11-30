# FireStickRaul

Launcher personal para Fire TV en Kotlin + Compose for TV.

## Requisitos

- Mac/PC con Android SDK (`adb`) y JDK 17+.
- Fire TV y ordenador en la misma red Wi-Fi.
- API key de TMDB (gratuita en https://www.themoviedb.org/settings/api).

## Configuración

Crea `local.properties` en la raíz (no se sube al repo):

```
sdk.dir=/ruta/a/Android/sdk
TMDB_API_KEY=tu_key
```

Región de TMDB en `data/tmdb/TmdbConfig.kt` (`ES` por defecto).

## Instalar en la TV

### 1. Preparar el Fire TV

1. **Ajustes → Mi Fire TV → Acerca de** → pulsa 7 veces sobre el nombre del dispositivo para activar las **Opciones para desarrolladores**.
2. **Ajustes → Mi Fire TV → Opciones para desarrolladores** → activa **Depuración ADB** y **Apps de origen desconocido**.
3. **Ajustes → Mi Fire TV → Acerca de → Red** → apunta la **IP** del Fire TV.

### 2. Conectar e instalar

```
adb connect IP_DEL_FIRE:5555   # acepta el aviso de depuración en la TV
./gradlew installRelease
```

La app aparece como **Mi Launcher** en *Tus apps y canales*.

### 3. Abrir el launcher al pulsar Home (opcional)

Fire OS no permite cambiar el launcher por defecto, así que se usa un servicio de accesibilidad que captura el botón Home:

```
adb shell settings put secure enabled_accessibility_services com.raularribas.firelauncher/com.raularribas.firelauncher.service.HomeRedirectService
adb shell settings put secure accessibility_enabled 1
```

Para desactivarlo:

```
adb shell settings delete secure enabled_accessibility_services
```

### Actualizar

Repite `./gradlew installRelease` con el Fire TV conectado por `adb`.

### Desinstalar

```
adb uninstall com.raularribas.firelauncher
```
