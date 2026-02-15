# Mi Salterio

Aplicación web para llevar el seguimiento de planes de lectura de los Salmos de la Biblia. Disponible en español, permite seguir dos planes de lectura de forma simultánea, marcar sesiones como completadas y leer el texto bíblico directamente en la app.

## Planes de lectura incluidos

### Los Salmos en un Mes
Basado en el **Libro de Oración Común**. Divide los 150 Salmos en 30 días con dos sesiones diarias (mañana y tarde), para un total de 60 sesiones.

### Los Salmos en una Semana
Basado en el **Salterio Ortodoxo Oriental**. Recorre los 150 Salmos en 7 días (Domingo a Sábado) con sesiones de mañana y tarde, para un total de 13 sesiones.

## Cómo usar

1. **Abrir** el archivo `index.html` en cualquier navegador web (Chrome, Firefox, Safari, Edge, etc.).
2. En el **Dashboard**, elegir la traducción bíblica preferida (Reina-Valera 1960 o Nueva Versión Internacional).
3. Presionar **"Comenzar"** en el plan que se desee seguir.
4. **Leer** los Salmos de la sesión y presionar **"Marcar como leído"** al terminar.
5. Regresar al plan y continuar con la siguiente sesión, o navegar libremente entre sesiones.

Se pueden seguir ambos planes de forma simultánea; cada uno tiene su progreso independiente.

## Características

- **Dos traducciones**: Reina-Valera 1960 (RV1960) y Nueva Versión Internacional (NVI)
- **Progreso persistente**: El avance se guarda automáticamente en el navegador (localStorage)
- **Caché offline**: Los textos cargados se guardan localmente para poder leerlos sin conexión
- **Indicador de siguiente sesión**: La próxima sesión pendiente se resalta visualmente en la lista del plan
- **Felicitación al completar**: Al terminar un plan aparece un mensaje de celebración
- **Diseño responsivo**: Optimizado para uso en escritorio y dispositivos móviles
- **Accesible por teclado**: Las sesiones se pueden navegar con Tab y activar con Enter o Espacio
- **Reinicio de progreso**: Opción para reiniciar el progreso de cada plan, con confirmación
- **Sin instalación**: Funciona como un archivo HTML único, sin necesidad de servidor

## Requisitos

- Un navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexión a internet para cargar el texto bíblico por primera vez (después funciona offline con el caché)

## Estructura del proyecto

```
AplicacionLecturaSalmos/
├── index.html                  # Aplicación web completa (HTML + CSS + JS)
├── CLAUDE.md                   # Instrucciones de desarrollo para Claude Code
├── README.md                   # Este archivo
└── Daily-Psalm-Readings.pdf    # Documento fuente con los planes de lectura
```

La aplicación está contenida en un solo archivo `index.html` que incluye todo el HTML, CSS y JavaScript necesario. No hay dependencias externas ni proceso de build.

## Cómo está elaborada

### Arquitectura

La app es un **Single Page Application (SPA)** implementada en un único archivo HTML. Utiliza tres vistas que se muestran/ocultan dinámicamente:

1. **Dashboard**: Muestra las tarjetas de ambos planes con barras de progreso
2. **Vista de Plan**: Lista las sesiones de un plan con indicadores de completado
3. **Vista de Lectura**: Muestra el texto bíblico de una sesión

### Tecnologías

| Componente | Tecnología |
|---|---|
| Estructura | HTML5 semántico |
| Estilos | CSS3 (variables CSS, flexbox, animaciones, media queries) |
| Lógica | JavaScript vanilla (ES6+, async/await, Fetch API) |
| Persistencia | localStorage del navegador |
| Texto bíblico | API gratuita [bolls.life](https://bolls.life) |

### Almacenamiento en localStorage

| Clave | Contenido |
|---|---|
| `salterio_mes` | Progreso del plan mensual (objeto JSON con sesiones completadas) |
| `salterio_semana` | Progreso del plan semanal |
| `salterio_traduccion` | Traducción seleccionada (`RV1960` o `NVI`) |
| `salterio_cache_{trad}_{cap}` | Caché offline del texto de cada capítulo |

### Diseño visual

La interfaz usa una paleta sobria y cálida inspirada en tonos tierra y dorados, con tipografía serif (Georgia) para evocar una estética espiritual y clásica. Los iconos de sol y luna distinguen las sesiones de mañana y tarde.
