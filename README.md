# Informe de Auditoría Forense de Docker

## Datos del Estudiante
- **Nombre:** Elvis Ronald Leyva Sardon  
- **Curso:** Auditoría de Sistemas  
- **Institución:** Universidad Privada de Tacna  

---

## 1. Introducción
El presente informe documenta la ejecución de una auditoría forense sobre un entorno Docker utilizando el script automatizado `DockerAuditor.ps1`. El objetivo es analizar el estado del sistema, identificar posibles riesgos de seguridad y evaluar el uso del entorno de contenedores.

---

## 2. Descripción del Proceso
Se ejecutó un script en PowerShell que recopila información relevante del entorno Docker, incluyendo:

- Información general del sistema
- Uso de recursos
- Contenedores
- Imágenes
- Redes
- Volúmenes
- Plugins
- Análisis de seguridad con Checkov

Los resultados fueron almacenados en archivos `.txt` y `.csv` para su posterior análisis.

---

## 3. Interpretación del Archivo docker_audit.txt

El archivo generado representa la auditoría forense del entorno Docker. A partir de los resultados, se evidencia que Docker se encuentra correctamente instalado y actualizado, operando sobre un entorno virtualizado Linux dentro de Windows. Además, el modo debug está desactivado, lo cual reduce la exposición de información sensible.

En cuanto a la configuración, se observa la presencia de múltiples plugins oficiales de Docker, lo que indica que el entorno está preparado para soportar procesos avanzados de desarrollo y despliegue.

Sin embargo, las secciones relacionadas con contenedores, imágenes, redes y volúmenes no presentan registros. Esto sugiere que el entorno no está siendo utilizado activamente o se encuentra en una fase inicial sin aplicaciones desplegadas.

Respecto al análisis de seguridad, no se pudo ejecutar Checkov debido a la ausencia de archivos `Dockerfile` o `docker-compose.yml`, lo que limita la evaluación de vulnerabilidades en infraestructura como código.

En conjunto, el sistema se encuentra correctamente configurado pero sin actividad operativa, lo que impide un análisis completo de riesgos.

---

## 4. Interpretación del Archivo docker_audit_summary.csv

El archivo CSV actúa como un resumen cuantitativo de la auditoría. Los resultados muestran valores en cero para contenedores, imágenes, redes, volúmenes y plugins.

Esto indica que el entorno Docker no contiene activos desplegados, lo cual representa un estado de "higiene total". No existen procesos en ejecución ni datos persistentes, eliminando riesgos asociados a configuraciones previas o software obsoleto.

Asimismo, la ausencia de actividad implica que no se están consumiendo recursos del sistema, pero también limita la capacidad de evaluar riesgos reales en un entorno productivo.

---

## 5. Conclusiones

- La automatización mediante el script DockerAuditor.ps1 permite obtener información estructurada del entorno, reduciendo errores humanos y mejorando la trazabilidad de la auditoría.

- El motor Docker se encuentra correctamente instalado y configurado, destacando el estado del Debug Mode en false como una buena práctica de seguridad.

- La ausencia de contenedores, imágenes y otros recursos evidencia un entorno sin uso operativo, lo que garantiza un estado limpio pero limita el análisis de riesgos.

- La falta de archivos Dockerfile o docker-compose impide la ejecución de análisis de seguridad con Checkov, evidenciando la ausencia de infraestructura como código.

- Se recomienda implementar contenedores y configuraciones reales para realizar auditorías más completas y establecer un monitoreo continuo de seguridad.

---

## 6. Recomendaciones

- Crear y desplegar contenedores de prueba
- Implementar archivos Dockerfile y docker-compose
- Ejecutar nuevamente la auditoría
- Integrar herramientas de análisis de seguridad como Checkov
- Mantener monitoreo continuo del entorno Docker

---

## 7. Conclusión General

El entorno Docker analizado se encuentra correctamente configurado pero sin actividad operativa. Esto representa un estado inicial adecuado desde el punto de vista de seguridad, aunque limitado para una evaluación completa de riesgos. La implementación futura de servicios permitirá realizar auditorías más profundas y efectivas.

