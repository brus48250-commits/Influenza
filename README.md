# Respira Saludable 3.2 — prototipo académico

Plataforma demostrativa para educación, prevención y vigilancia comunitaria de influenza y otros cuadros respiratorios.

## Ejecutar
1. Descomprime el ZIP.
2. Abre la carpeta `respira-saludable` en Visual Studio Code.
3. Ejecuta `index.html` con Live Server (o abre el archivo directamente en el navegador).

## Módulos
- Inicio, cuenta/perfil y panel personal.
- Registro de síntomas con comparación orientativa de patrones respiratorios y explicación de coincidencias.
- Vacunación: registro de vacuna, fecha, establecimiento y fecha personal de recordatorio.
- Centro educativo con información sobre influenza, prevención, vacunación, transmisión, grupos de riesgo, signos de alarma y diferencias con otros cuadros.
- Alertas con avisos demostrativos y enlaces a fuentes oficiales.
- Reportes personales descargables y ficha epidemiológica simulada para CDC Perú.
- Centros de salud, campañas, comunidad, encuestas y panel administrativo demostrativo.
- Privacidad y borrado de datos locales.

## Alcance y límites
Esta es una aplicación frontend. Guarda datos en `localStorage` del navegador; no tiene servidor, base de datos compartida, autenticación segura, notificaciones push, geolocalización ni conexión con MINSA, CDC Perú o GERESA. Las campañas y alertas creadas dentro de la demo son locales y no representan comunicados oficiales.

El módulo de síntomas ordena **patrones compatibles** entre las opciones educativas incluidas y explica qué datos coinciden. No calcula probabilidades clínicas ni confirma diagnósticos. Influenza, COVID-19, resfriado y otras condiciones pueden compartir síntomas; la confirmación puede requerir evaluación profesional y pruebas. Los signos de alarma se priorizan sobre cualquier resultado orientativo.

Utiliza exclusivamente datos ficticios durante la demostración. No introduzcas información personal o clínica real.


### Corrección de consistencia del formulario de síntomas
La versión actual mantiene las casillas seleccionadas después de guardar el registro para que el formulario coincida visualmente con el resultado mostrado. Los signos de alarma se leen desde los controles del formulario enviado y solo se activan si la casilla correspondiente está marcada.


## Mejora integral de contenidos
Se añadieron guías prácticas desplegables en todas las secciones: inicio, panel personal, síntomas, vacunación, educación, alertas, reportes, centros, campañas, comunidad, encuestas, administración, nosotros, privacidad y perfil. Estas guías amplían la explicación de cada función sin eliminar ni sustituir los módulos existentes.
