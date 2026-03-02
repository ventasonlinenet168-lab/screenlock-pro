# Instrucciones para Compilar ScreenLock Pro APK

## Opción 1: Usar la Versión Web (PWA) - Más Rápido

La carpeta `screenlock-pro/dist/` contiene la versión web lista para usar:

1. Copia la carpeta `dist` a tu teléfono o servidor web
2. Abre `index.html` en un navegador Chrome/Edge/Safari
3. Agrega a la pantalla de inicio cuando el navegador lo sugiera
4. ¡Listo! Funciona como una app nativa

## Opción 2: Compilar APK de Android

### Paso 1: Instalar Requisitos

1. **Node.js** (desde https://nodejs.org/)
2. **Android Studio** (desde https://developer.android.com/studio)
3. **Java JDK 17** (Android Studio lo instala automáticamente)

### Paso 2: Preparar el Proyecto

```bash
# Navegar a la carpeta del proyecto
cd screenlock-pro

# Instalar dependencias
npm install

# Construir la aplicación web
npm run build

# Sincronizar con Android
npx cap sync
```

### Paso 3: Compilar APK

#### Opción A: Desde Android Studio (Recomendado)

1. Abrir proyecto en Android Studio:
```bash
npx cap open android
```

2. En Android Studio:
   - Esperar que termine la sincronización de Gradle
   - Ir al menú: `Build` > `Build Bundle(s) / APK(s)` > `Build APK(s)`
   - Esperar la compilación

3. El APK se guardará en:
   `android/app/build/outputs/apk/debug/app-debug.apk`

#### Opción B: Desde Línea de Comandos

```bash
cd android

# En Windows
gradlew.bat assembleDebug

# En Mac/Linux
./gradlew assembleDebug
```

### Paso 4: Instalar en el Teléfono

1. Conectar el teléfono por USB (activar modo desarrollador)
2. O transferir el archivo APK al teléfono
3. Instalar el APK

## Compilar APK Firmado (Para Producción)

### Crear Keystore (una sola vez)

```bash
keytool -genkey -v \
  -keystore screenlock.keystore \
  -alias screenlock \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

### Configurar Firma

Editar `android/app/build.gradle`:

```gradle
android {
    signingConfigs {
        release {
            storeFile file("../../screenlock.keystore")
            storePassword "TU_PASSWORD"
            keyAlias "screenlock"
            keyPassword "TU_PASSWORD"
        }
    }
    
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### Compilar Release

```bash
cd android
./gradlew assembleRelease
```

El APK firmado estará en:
`android/app/build/outputs/apk/release/app-release.apk`

## Solución de Problemas

### Error: Gradle no descarga

Si Gradle no se descarga automáticamente:
1. Descargar manualmente desde: https://gradle.org/releases/
2. Extraer en `C:\Gradle` (Windows) o `/opt/gradle` (Linux/Mac)
3. Agregar al PATH del sistema

### Error: JAVA_HOME no configurado

Windows:
```cmd
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
```

Mac/Linux:
```bash
export JAVA_HOME=/Applications/Android\ Studio.app/Contents/jbr/Contents/Home
```

### Error: Permisos de instalación

En el teléfono Android:
1. Ir a `Configuración` > `Seguridad`
2. Activar `Orígenes desconocidos` o `Instalar apps desconocidas`
3. Permitir instalación desde el navegador o gestor de archivos

## Credenciales de Prueba

### Administrador
- Email: `tv@tv.com`
- Contraseña: `Leomas4409405`

### Llave Maestra (Offline)
- Email: `llave@llave.com`
- Contraseña: `Leomas4409405`

## Estructura de Archivos Importantes

```
screenlock-pro/
├── src/
│   ├── pages/          # Pantallas principales
│   ├── components/     # Componentes UI
│   ├── hooks/          # Lógica de autenticación
│   └── types/          # Tipos TypeScript
├── dist/               # Versión web lista
├── android/            # Proyecto Android (generado)
└── README.md           # Documentación
```

## Soporte

Para más información, consultar:
- Documentación de Capacitor: https://capacitorjs.com/docs
- Documentación de Android: https://developer.android.com/docs
