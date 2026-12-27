# Prometeo — Documentación completa (Getting Started → Problemas y soluciones)

> Manual técnico de autoservicio para ejecutar **Prometeo** en local, desplegarlo en Vercel, mantener las líneas de ayuda por país y resolver fallos comunes sin soporte externo.

- **Sitio web:** <https://prometeo-aid.vercel.app/>
- **Líneas de ayuda (emergencia / salud mental):** <https://prometeo-aid.vercel.app/ayuda> *(NO confundir con soporte técnico)*
- **Ayuda técnica y solución de problemas:** <https://prometeo-aid.vercel.app/soporte>
- **Repositorio:** <https://github.com/Lott-Campuzano/prometeo>
- **Licencia:** CC0 1.0 Universal

> **Importante:** Prometeo escucha, pero **no es terapia ni sustituye atención profesional**. En caso de emergencia inmediata, llama al número de emergencias de tu país (911 / 112) o visita `/ayuda`.

---

## 1. Descripción y arquitectura

**Prometeo** es un espacio anónimo, efímero y sin cuentas construido con **Astro** y desplegado en **Vercel**. No guarda historial en servidor ni bases de datos: la conversación vive únicamente en memoria/sesión de la pestaña y se borra automáticamente por inactividad (20 minutos) o al cerrar.

```text
prometeo/
├── src/
│   ├── config.js                   # Constantes compartidas (SITE, CHAT, SUGGESTIONS)
│   ├── layouts/BaseLayout.astro    # Layout global, fuentes locales Poppins, tema claro/oscuro
│   ├── components/
│   │   ├── Header.astro            # Barra superior con acceso directo a /ayuda (líneas de crisis)
│   │   ├── Footer.astro            # Pie con enlaces a /ayuda y /soporte
│   │   └── CrisisList.astro        # Directorio accesible de líneas por región
│   ├── data/crisis-lines.json      # Datos verificados de líneas de ayuda
│   ├── lib/crisis.js               # Agrupación y formato del directorio
│   └── pages/
│       ├── index.astro             # Conversación, check-in y pausa de respiración 4-4-6
│       ├── ayuda.astro             # Líneas de emergencia y crisis (¡mantener dedicado!)
│       └── soporte.astro           # Ayuda técnica, Getting Started y contacto oficial
├── public/
│   ├── fonts/                      # Poppins autoalojada
│   └── help-filter.js              # Filtro progresivo de /soporte
└── docs/
    └── DOCUMENTACION.md            # Este manual completo
```

---

## 2. Getting Started (Inicio rápido)

### Requisitos

- **Node.js 20+** y `npm`.
- Navegador moderno con JavaScript habilitado (las líneas de `/ayuda` funcionan incluso sin JS).

### Instalación y arranque local

```bash
# 1. Clonar el repositorio
git clone https://github.com/Lott-Campuzano/prometeo.git
cd prometeo

# 2. Instalar dependencias
npm install

# 3. Configurar tus variables locales (nunca subas .env al repo)
# Consulta la sección "Variables de entorno" en el README principal.

# 4. Arrancar servidor de desarrollo
npm run dev

# 5. Compilar build de producción
npm run build
```

---

## 3. Configuración y despliegue en Vercel

- Prometeo **debe desplegarse en Vercel** (no en GitHub Pages) si utiliza endpoints serverless de IA.
- **Nunca** incluyas claves de API en el frontend ni las subas a GitHub. Configúralas únicamente en **Vercel → Project Settings → Environment Variables**.
- Si solo revisas la interfaz o `/ayuda` y `/soporte`, Astro funciona y renderiza sin necesidad de clave activa.

---

## 4. Problemas comunes y soluciones (sin necesidad de soporte)

### 1. ¿Dónde están las líneas de ayuda emocional vs. la ayuda técnica?
- **Líneas de emergencia y apoyo psicológico:** `/ayuda`.
- **Ayuda técnica, instalación y reporte de bugs:** `/soporte`.

### 2. La conversación se borró sola después de un tiempo
- **Causa:** Comportamiento intencional de privacidad (`CHAT.inactivityMs = 20 * 60 * 1000` en `src/config.js`).
- **Solución:** No es un fallo; Prometeo borra la sesión tras 20 minutos de inactividad para no dejar rastro en el dispositivo.

### 3. La respuesta de IA falla en local o en producción
- **Causa:** Falta la variable de entorno de tu proveedor en `.env` local o en Vercel, o superaste la cuota del proveedor.
- **Solución:**
  1. Confirma el nombre exacto de las variables en el `README.md`.
  2. Revisa que no existan espacios extra ni comillas erróneas en Vercel Environment Variables.
  3. Realiza un **Redeploy** en Vercel tras editar variables.

### 4. El cambio de tema claro / oscuro no persiste
- **Causa:** Ventana privada o `localStorage` bloqueado.
- **Solución:** Permite almacenamiento local o cambia el tema manualmente desde el icono en la cabecera.

### 5. Un número de emergencia en `/ayuda` cambió
- **Causa:** Actualización telefónica en algún país.
- **Solución:** Verifica la fuente oficial, actualiza `src/data/crisis-lines.json` (y su fecha de revisión) o abre un Issue indicando país, fuente oficial y nuevo número.

### 6. `npm run build` falla en Vercel
- **Causa:** Versión de Node incompatible en el proyecto o error en un archivo `.astro` / `.json`.
- **Solución:**
  1. Revisa los logs del build en Vercel.
  2. Valida `src/data/crisis-lines.json` con `node -e "JSON.parse(require('fs').readFileSync('src/data/crisis-lines.json','utf8'))"`.
  3. Ejecuta `npm run build` localmente antes de hacer push.

### Checklist de autodiagnóstico (5 pasos)
1. ¿Verificaste que Node sea 20+?
2. ¿Confirmaste que `src/data/crisis-lines.json` es JSON válido?
3. ¿Comprobaste tus variables de entorno (sin exponer secretos) en local/Vercel?
4. ¿Probaste `npm run dev` / `npm run build` y revisaste la consola del navegador?
5. ¿Mantuviste `/ayuda` exclusivamente para líneas de emergencia y `/soporte` para soporte técnico?

---

## 5. Contacto técnico oficial (únicos medios)

> **Recordatorio:** Estos canales son **únicamente para soporte técnico del software**, no para emergencias ni crisis emocionales (para eso usa `/ayuda` o llama a emergencias de tu país).

| Canal | Enlace / Dirección | Qué incluir |
| --- | --- | --- |
| **GitHub Issue** | <https://github.com/Lott-Campuzano/prometeo/issues/new> | Pasos para reproducir, navegador/SO, error de consola o actualización de línea de ayuda con fuente oficial |
| **Correo electrónico** | [lott-campuzano@proton.me](mailto:lott-campuzano@proton.me) | Asunto `[prometeo] ...` (nunca envíes claves API ni datos personales sensibles) |

---

Hecho con <3 por [Lott Campuzano](https://lott-campuzano.vercel.app/)
