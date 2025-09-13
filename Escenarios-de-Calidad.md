##  Escenario 1: Disponibilidad en Pico de Carga

- **Fuente**: Ciudadano promedio (7:00 a.m., día 5 del mes)  
- **Estímulo**: Accede al sistema para pagar impuestos  
- **Artefacto**: Plataforma de trámites  
- **Ambiente**: 8,500 usuarios concurrentes, red móvil 4G  
- **Respuesta esperada**: Sistema responde en <2 segundos, permite completar el trámite sin errores  
- **Medida**: 99.9% de éxito en transacciones; downtime ≤ 5 min/mes  

> ✅ Validación: Pruebas de carga con JMeter o k6

---

##  Escenario 2: Seguridad contra Acceso No Autorizado

- **Fuente**: Administrador de seguridad de la alcaldía  
- **Estímulo**: Intento de acceso a datos de otro ciudadano usando credenciales robadas  
- **Artefacto**: Base de datos de usuarios y documentos  
- **Ambiente**: Ataque de fuerza bruta desde IP externa  
- **Respuesta esperada**: Bloqueo tras 3 intentos, alerta automática al equipo de seguridad, registro en log auditivo  
- **Medida**: Cero accesos no autorizados en 6 meses de operación  

>  Validación: Pruebas de penetración y monitoreo de logs

---

## Escenario 3: Interoperabilidad con Identidad Nacional

- **Fuente**: Sistema Nacional de Identificación Digital (futuro)  
- **Estímulo**: Solicitud de validación de identidad del ciudadano  
- **Artefacto**: API de autenticación de la plataforma  
- **Ambiente**: Conexión mediante OAuth2 y OpenID Connect  
- **Respuesta esperada**: Respuesta JSON estandarizada con datos verificados (nombre, documento, estado civil)  
- **Medida**: Integración completa en ≤ 3 semanas de desarrollo  

> ✅ Validación: Uso de OpenAPI 3.0 + Postman Collection compartida