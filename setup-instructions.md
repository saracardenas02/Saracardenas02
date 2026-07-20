# Instrucciones para publicar el Profile README en GitHub

Sigue estos pasos para que tu README aparezca en `github.com/Saracardenas02`.

---

## Paso 1: Crear el repositorio `.github` en GitHub Web

1. Ve a [https://github.com/new](https://github.com/new) e inicia sesión como `Saracardenas02`.
2. En el campo **Repository name**, escribe exactamente: `.github`
3. Selecciona **Public**.
4. Deja desmarcada la opción "Initialize this repository with a README".
5. Haz clic en **Create repository**.

---

## Paso 2: Inicializar el repositorio local y hacer push

Abre PowerShell y ejecuta los siguientes comandos uno por uno:

```powershell
# Ir a la carpeta del proyecto
cd C:\dev\github-profile

# Inicializar git
git init

# Agregar el archivo al staging
git add profile\README.md

# Hacer el commit con el mensaje requerido
git commit -m "docs: add professional profile README"

# Configurar la rama principal como 'main'
git branch -M main

# Conectar con tu repositorio remoto en GitHub
# (reemplaza Saracardenas02 con tu usuario si fuera diferente)
git remote add origin https://github.com/Saracardenas02/.github.git

# Subir los cambios
git push -u origin main
```

> **Nota:** Git te pedirá tu usuario y contraseña de GitHub. Si tienes autenticación de dos factores (2FA) activada, necesitas usar un **Personal Access Token** en lugar de tu contraseña.
> Puedes crear uno en: [https://github.com/settings/tokens](https://github.com/settings/tokens) → "Generate new token (classic)" → selecciona el scope `repo`.

---

## Paso 3: Verificar el resultado

1. Ve a [https://github.com/Saracardenas02](https://github.com/Saracardenas02) en tu navegador.
2. Deberías ver el README con tu presentación profesional en la página de perfil.

---

## Estructura de archivos

```
C:\dev\github-profile\
└── profile\
    └── README.md    ← Este es el archivo que se mostrará en tu perfil
```

---

## Solución de problemas comunes

- **"remote origin already exists"**: ejecuta `git remote remove origin` y vuelve a agregar el remote.
- **"failed to push"**: asegúrate de que el repo en GitHub esté completamente vacío (sin README inicial).
- **El README no aparece en el perfil**: verifica que el repo se llame exactamente `.github` (con el punto al inicio) y que el archivo esté en la carpeta `profile/`.
