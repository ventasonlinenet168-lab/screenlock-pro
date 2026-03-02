# 🚀 GitHub Actions - Obtener tu APK automáticamente

## ✅ Lo que estás recibiendo

El archivo `ScreenLock-Pro-GitHub-Actions.tar.gz` contiene todo configurado para compilar tu APK automáticamente en GitHub.

---

## 📋 PASOS PARA OBTENER TU APK

### PASO 1: Crear cuenta en GitHub (2 minutos)

1. Ve a https://github.com/
2. Haz clic en **"Sign up"**
3. Ingresa tu email, crea contraseña, elige nombre de usuario
4. Verifica tu email
5. ✅ Listo

---

### PASO 2: Crear repositorio (1 minuto)

1. Inicia sesión en GitHub
2. Haz clic en el botón **"+"** (arriba a la derecha)
3. Selecciona **"New repository"**
4. **Repository name**: `screenlock-pro`
5. Selecciona **"Public"**
6. NO marques ninguna casilla
7. Haz clic en **"Create repository"**
8. ✅ Listo

---

### PASO 3: Subir el código (3 minutos)

#### Opción A: Con el script automático (Recomendado)

1. Extrae el archivo `ScreenLock-Pro-GitHub-Actions.tar.gz`
2. Abre una terminal en la carpeta `screenlock-pro`
3. Ejecuta:
   ```bash
   ./SUBIR-A-GITHUB.sh TU_USUARIO_DE_GITHUB
   ```
   (Reemplaza `TU_USUARIO_DE_GITHUB` con tu nombre de usuario)

#### Opción B: Manualmente

```bash
cd screenlock-pro
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/screenlock-pro.git
git push -u origin main
```

---

### PASO 4: Esperar compilación (5-10 minutos)

1. Ve a tu repositorio en GitHub
2. Haz clic en la pestaña **"Actions"**
3. Verás un workflow llamado **"Build APK"** ejecutándose (punto amarillo)
4. Espera a que termine (punto verde ✅)

---

### PASO 5: Descargar tu APK (1 minuto)

#### Método 1: Artifacts (Más rápido)
1. En el workflow terminado, desplázate hacia abajo
2. Busca la sección **"Artifacts"**
3. Haz clic en **"ScreenLock-Pro-APK"** para descargar
4. Extrae el ZIP y tendrás tu `app-debug.apk`

#### Método 2: Releases
1. Ve a la pestaña **"Releases"** (lado derecho del repositorio)
2. Descarga el APK desde la última versión

---

### PASO 6: Instalar en tu Android (2 minutos)

1. Transfiere el APK a tu teléfono (USB, email, WhatsApp, etc.)
2. En tu Android, ve a:
   - **Configuración > Seguridad > Orígenes desconocidos**
   - Activa "Permitir instalación de apps desconocidas"
3. Abre el archivo APK
4. Toca **"Instalar"**
5. ✅ ¡Listo!

---

## 🔄 Cómo obtener nuevas versiones

Cada vez que quieras un nuevo APK:

1. Ve a tu repositorio en GitHub
2. Ve a **Actions**
3. Haz clic en **"Build APK"**
4. Haz clic en el botón **"Run workflow"** (azul)
5. Espera 5-10 minutos
6. Descarga el nuevo APK

---

## 🔑 Credenciales de prueba

| Rol | Email | Contraseña |
|-----|-------|------------|
| **Administrador** | `tv@tv.com` | `Leomas4409405` |
| **Llave Maestra** | `llave@llave.com` | `Leomas4409405` |

---

## ❓ Solución de problemas

### "No tengo Git instalado"
- **Windows**: Descarga de https://git-scm.com/download/win
- **Mac**: `brew install git`
- **Linux**: `sudo apt install git`

### "El script dice que no estoy en la carpeta correcta"
Asegúrate de ejecutar el script desde dentro de la carpeta `screenlock-pro`

### "Error al hacer push"
Verifica que:
1. Creaste el repositorio en GitHub
2. El nombre del repositorio es exactamente `screenlock-pro`
3. Tu nombre de usuario es correcto

### "El workflow falló"
Ve a Actions > Build APK > y revisa los logs de error (haz clic en el paso que falló)

### "No aparece la pestaña Actions"
Espera 1-2 minutos después de subir el código. A veces tarda en aparecer.

---

## 📁 Archivos incluidos

```
screenlock-pro/
├── .github/
│   └── workflows/
│       └── build-apk.yml      ← Configuración de GitHub Actions
├── .gitignore                  ← Archivos ignorados por Git
├── SUBIR-A-GITHUB.sh           ← Script para subir automáticamente
├── GITHUB-ACTIONS-README.md    ← Documentación detallada
├── README-GITHUB.md            ← README para el repositorio
├── src/                        ← Código fuente
├── android/                    ← Proyecto Android
└── ...
```

---

## 🎥 Video de referencia

Si prefieres ver un video tutorial, busca en YouTube:
- "GitHub Actions Android APK"
- "How to build Android APK with GitHub Actions"

---

**¡Tu APK se compilará automáticamente cada vez que lo necesites! 🚀**

Tiempo total estimado: **15-20 minutos** (primera vez)
Tiempo para nuevas versiones: **5-10 minutos**
