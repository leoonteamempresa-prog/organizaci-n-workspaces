# 🎯 Sistema de Productividad - LEOON & DEWIS

Sistema completo de gestión de tareas para balancear trabajo entre LEOON TEAM y DEWIS SOLUTIONS.

## ✨ Características

✅ **Almacenamiento Local** - Todos tus datos se guardan en tu navegador  
✅ **Botón "Nueva Semana"** - Crea automáticamente tareas para la próxima semana  
✅ **Balance Automático** - Calcula en tiempo real el balance LEOON vs DEWIS  
✅ **Tracker de Videos** - Visualiza progreso de videos por cliente  
✅ **Tareas Recurrentes** - Gym y revisiones se crean automáticamente cada semana  
✅ **Métricas en Tiempo Real** - Horas, progreso, gym, todo actualizado al instante  
✅ **Responsive** - Funciona perfecto en móvil y desktop  

## 🚀 Cómo Usar

### Opción 1: Abrir Directo en el Navegador

1. Descarga el archivo `index.html`
2. Haz doble clic para abrirlo en tu navegador
3. ¡Listo! Empieza a usarlo

### Opción 2: Subir a GitHub Pages (Gratis)

1. Crea un repositorio en GitHub
2. Sube el archivo `index.html`
3. Ve a Settings → Pages
4. Selecciona la rama `main` y carpeta `/ (root)`
5. Guarda y espera 1-2 minutos
6. Tu app estará en: `https://tu-usuario.github.io/nombre-repo`

### Opción 3: Usar Localmente con Server

```bash
# Si tienes Python instalado:
python -m http.server 8000

# Luego abre: http://localhost:8000
```

## 📖 Guía de Uso

### Lunes a Sábado:
1. Abre la app
2. Ve "📍 ¿Qué hago HOY?" - verás tus tareas del día
3. Marca checkboxes al completar
4. Cuando marques una tarea, te pedirá las horas reales trabajadas
5. TODO se actualiza automáticamente: balance, horas, progreso

### Domingo (Renovación Semanal):
1. Abre la app
2. Verás el botón **🚀 INICIAR NUEVA SEMANA** destacado
3. Presiónalo
4. El sistema automáticamente:
   - Mueve tareas pendientes a la nueva semana
   - Crea todas las tareas recurrentes (Gym, Revisión)
   - Te avisa cuántas tareas se crearon
5. Agrega tus tareas específicas de la semana con el botón "➕ Nueva"

### Agregar Nuevos Clientes:
1. Haz clic en "➕ Nueva Tarea"
2. Llena el formulario con el nuevo cliente
3. La app detecta automáticamente el nuevo cliente
4. Aparecerá en el tracker de videos o desarrollo

## 🎯 Estructura Semanal

- **Lunes:** 🎬 LEOON (4-5h edición)
- **Martes:** 💻 DEWIS (4-5h frontend) + 💪 GYM
- **Miércoles:** 🎬 LEOON (4-5h edición)
- **Jueves:** 💻 DEWIS (4-5h backend) + 💪 GYM
- **Viernes:** 🎬 LEOON (4-5h edición)
- **Sábado:** 💻 DEWIS (4-5h testing) + 💪 GYM
- **Domingo:** 📊 REVISIÓN (2h) + Nueva Semana

## 📊 Vistas Disponibles

1. **📍 Hoy** - Solo las tareas del día actual
2. **📅 Semana** - Todas las tareas organizadas por día
3. **🎬 Videos LEOON** - Progreso de videos por cliente
4. **💻 DEWIS** - Tareas de desarrollo por tipo (Frontend/Backend/Testing)

## 💾 Tus Datos

- **Se guardan automáticamente** en `localStorage` de tu navegador
- **Son privados** - solo tú los ves
- **Persisten** entre sesiones
- **No se suben a ningún servidor**

## 🔧 Características Técnicas

- **Sin instalación** - Solo un archivo HTML
- **Sin dependencias externas** (excepto React desde CDN)
- **Offline-ready** - Funciona sin internet una vez cargado
- **Ligero** - ~50KB total
- **Rápido** - Carga instantánea

## 🎨 Personalización

Puedes editar el archivo HTML para:
- Cambiar colores (busca los gradients en el `<style>`)
- Modificar estructura semanal (edita el objeto `mapa` en JavaScript)
- Agregar más tipos de tareas
- Cambiar horas objetivo

## ⚠️ Importante

- Los datos se guardan en tu navegador. Si borras el caché, se pierden.
- Para backup: exporta/importa desde localStorage (futuras mejoras)
- El botón "Nueva Semana" solo aparece los Domingos

## 🐛 Solución de Problemas

**No veo mis datos:**
- Asegúrate de usar el mismo navegador
- Revisa que no hayas borrado el caché

**El botón Nueva Semana no aparece:**
- Solo aparece los Domingos
- Verifica que el día detectado sea correcto

**Las métricas no se actualizan:**
- Refresca la página
- Verifica que hayas ingresado "Horas Reales" al completar tareas

## 📝 Datos Iniciales

El sistema viene pre-cargado con:
- 3 videos pendientes de Magia Tecno
- 2 tareas de Vitaléa
- 5 tareas de RemaSer (DEWIS)
- 3 sesiones de Gym recurrentes
- 2 tareas de revisión recurrentes

Puedes eliminar o modificar estas tareas iniciales.

## 🚀 Próximas Mejoras (Opcionales)

- [ ] Export/Import de datos (JSON)
- [ ] Gráficos de progreso histórico
- [ ] Notificaciones de tareas urgentes
- [ ] Temas de color (claro/oscuro)
- [ ] Sincronización con la nube

## 📄 Licencia

Libre para uso personal. Modifica como quieras.

---

**Creado para optimizar el balance entre LEOON TEAM y DEWIS SOLUTIONS** 🎯
