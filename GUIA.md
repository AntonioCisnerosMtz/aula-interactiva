# Publicar en Aula Interactiva

## Flujo habitual
1. Abre /docente.html y selecciona la materia.
2. Sube el HTML autocontenido (o la carpeta con sus dependencias), con nombre estable sin versiones ni espacios, y confirma Commit changes.
3. Tras un despliegue exitoso de Pages, el recurso se incorpora al catálogo. Copia su URL directa para Classroom.

La carpeta de la materia define el curso. Puedes usar subcarpetas por unidad, pero no es obligatorio. No muevas archivos ya compartidos sin dejar una redirección. Para actualizar, reemplaza el mismo nombre en la misma ubicación; Git conserva el historial. No subas datos personales ni evaluaciones confidenciales; todo el repositorio es público. No añadas front matter YAML a animaciones que deban abrirse localmente.

## Metadatos dentro de <head>
Usa una etiqueta meta por campo. Son compatibles con HTML abierto localmente. Ejemplo:

```html
<meta name="aula:unidad" content="limites">
<meta name="aula:orden" content="10">
<meta name="aula:tipo" content="clase">
<meta name="aula:titulo" content="Límites · El arte de acercarse">
<meta name="aula:descripcion" content="Explora el concepto de límite con ejemplos visuales.">
<meta name="aula:objetivo" content="Interpretar la aproximación de una función.">
<meta name="aula:previos" content="Funciones y gráficas.">
<meta name="aula:fecha" content="2026-12-07">
<meta name="aula:version" content="3">
```

Unidad: utiliza el identificador de _data/cursos.json. El orden dentro de cada unidad admite decimales y saltos (10, 20, 30...). Tipos: introduccion, clase, simulador, practica, repaso, reto, soluciones. Fecha: primera publicación, AAAA-MM-DD. Conserva la fecha en revisiones. El título HTML sirve como respaldo. Si la unidad o el orden no se reconocen, el recurso se muestra en pendientes de clasificación; nunca se oculta. La sección recientes usa fecha declarada, no el momento de subida; sin fecha se muestra al final. El curso se determina por carpeta, no por metadatos. Los HTML en raíz no asignados aparecen en el panel docente. Para insertar una nueva unidad edita _data/cursos.json (order, id y name), sin cambiar las URLs existentes.

## Arquitectura
GitHub Pages publica desde main / root con Jekyll. catalogo.json se genera a partir de site.static_files; el portal lee los metadatos del HTML por curso sin ejecutar su contenido. No hay API de GitHub en el navegador, credenciales, base de datos ni cuenta de estudiante. El progreso es un marcador local manual, no una evaluación ni una calificación. La sección docente es pública y enlaza a GitHub, que exige autorización para escribir. El curso no es un temario oficial completo y está en desarrollo. No hay licencia de reutilización explícita hasta que el autor la decida.
