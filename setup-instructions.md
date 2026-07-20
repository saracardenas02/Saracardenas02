# Instrucciones para publicar tu perfil de GitHub

## ¿Por qué funciona así?

GitHub muestra automáticamente un README especial en tu perfil público cuando:
1. Existe un repositorio con tu username exacto: `Saracardenas02`
2. Ese repositorio es público
3. Tiene un `README.md` en la raíz (no en subcarpetas)

## Pasos

### Paso 1: Crear el repositorio en GitHub

1. Ve a https://github.com/new
2. En "Repository name" escribe exactamente: `Saracardenas02`
3. Selecciona **Public**
4. NO inicialices con README (dejar vacío)
5. Clic en **Create repository**

### Paso 2: Subir el README desde tu PC

Abre PowerShell en `C:\dev\github-profile` y ejecuta:

```powershell
git remote add origin https://github.com/Saracardenas02/Saracardenas02.git
git push -u origin main
```

Si te pide credenciales:
- Usuario: `Saracardenas02`
- Contraseña: usa un **Personal Access Token** (no tu contraseña de GitHub)
  - Créalo en: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token
  - Permisos necesarios: `repo`

### Paso 3: Verificar

Ve a https://github.com/Saracardenas02 — deberías ver el README en tu perfil.

## Estructura de archivos en este repo

```
C:\dev\github-profile\
├── README.md                ← Este va a la raíz del repo Saracardenas02
└── setup-instructions.md   ← Este archivo (solo para referencia local)
```

## Troubleshooting

**Error: "remote origin already exists"**
```powershell
git remote set-url origin https://github.com/Saracardenas02/Saracardenas02.git
git push -u origin main
```

**Error: "Authentication failed"**
→ Usa un Personal Access Token como contraseña (ver Paso 2)

**El README no aparece en el perfil**
→ Verifica que el repo se llama exactamente `Saracardenas02` (igual a tu username)
→ Verifica que el `README.md` está en la raíz del repo (no en subcarpetas)
