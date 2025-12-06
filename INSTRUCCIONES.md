# Instrucciones para publicar en GitHub Pages

## Pasos para subir el proyecto

### 1. Crear un repositorio en GitHub

1. Ve a [github.com](https://github.com) e inicia sesión
2. Haz clic en el botón "+" en la esquina superior derecha y selecciona "New repository"
3. Nombra el repositorio: `nombreusuario.github.io` (reemplaza "nombreusuario" con tu usuario de GitHub)
4. Elige la opción "Public"
5. Haz clic en "Create repository"

### 2. Inicializar Git localmente

```bash
cd "c:\Users\josaf\OneDrive\Escritorio\Proyecto"
git init
git add .
git commit -m "Primer commit: Reporte de Arquitectura de Computadoras"
```

### 3. Conectar con GitHub

Copia y ejecuta los comandos que GitHub te proporciona (parecerán algo como esto):

```bash
git branch -M main
git remote add origin https://github.com/nombreusuario/nombreusuario.github.io.git
git push -u origin main
```

### 4. Habilitar GitHub Pages

1. En tu repositorio en GitHub, ve a "Settings"
2. En el panel izquierdo, busca "Pages"
3. En "Source", selecciona "Deploy from a branch"
4. Elige "main" y "/root"
5. Haz clic en "Save"

### 5. Acceder a tu sitio

Tu proyecto estará disponible en: `https://nombreusuario.github.io/`

## Actualizar cambios después

Cada vez que hagas cambios locales:

```bash
git add .
git commit -m "Descripción del cambio"
git push
```

## Notas importantes

- El archivo debe llamarse `index.html` ✅ (ya está configurado)
- Las imágenes deben estar en la misma carpeta ✅
- El repositorio debe ser público para que GitHub Pages funcione
- Los cambios pueden tardar 1-2 minutos en reflejarse en el sitio

¡Tu proyecto está listo para publicarse! 🚀
