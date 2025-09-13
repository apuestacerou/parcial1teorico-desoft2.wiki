

## Requisitos Funcionales (RF)

| ID | Descripción |
|----|-------------|
| RF1 | El sistema debe permitir a los ciudadanos registrarse con su documento de identidad y correo electrónico. |
| RF2 | El sistema debe permitir cargar documentos escaneados en formatos PDF, JPG o PNG. |
| RF3 | El sistema debe permitir radicar solicitudes seleccionando una categoría predefinida (impuestos, licencias, certificados, etc.). |
| RF4 | El sistema debe mostrar el estado actual de cada solicitud (pendiente, en revisión, aprobada, rechazada) con fecha y observaciones. |
| RF5 | El sistema debe enviar notificaciones por correo electrónico y/o SMS cuando haya cambios en el estado de una solicitud. |

## Requisitos No Funcionales (RNF)

| ID | Descripción |
|----|-------------|
| RNF1 | El sistema debe soportar hasta 10,000 usuarios simultáneos durante picos de demanda (ej: primeros días de pago de impuestos). |
| RNF2 | La respuesta promedio a todas las operaciones principales debe ser menor a 2 segundos. |
| RNF3 | Todos los datos personales y documentos deben estar cifrados en tránsito (TLS 1.3) y en reposo (AES-256), cumpliendo con la Ley 1581 de 2012 (Colombia). |
| RNF4 | La interfaz debe tener una usabilidad mínima de 4.0/5 en pruebas con ciudadanos reales (pruebas de accesibilidad y experiencia de usuario). |
| RNF5 | El sistema debe estar diseñado para integrarse fácilmente con futuros sistemas de identificación digital nacional mediante APIs REST/JSON estandarizadas. |