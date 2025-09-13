Architecturally Significant Requirements


1. **ASR1 – Escalabilidad extrema**  
   > El sistema debe soportar 10,000 usuarios simultáneos durante picos.  
   → *Impacto*: Requiere arquitectura distribuida (microservicios), balanceadores de carga (Nginx), cache (Redis), y escalado automático (Kubernetes).

2. **ASR2 – Seguridad de datos sensibles**  
   > Cumplimiento legal de la Ley 1581 de 2012.  
   → *Impacto*: Requiere autenticación OAuth2, cifrado de extremo a extremo, auditoría de accesos y almacenamiento en entornos seguros (AWS/GCP con política de privacidad).

3. **ASR3 – Integración futura con identidad nacional**  
   > Debe conectar con sistemas como “Cuenta Única Ciudadana”.  
   → *Impacto*: Requiere API REST documentadas (OpenAPI/Swagger), soporte para OpenID Connect, y desacoplamiento total de lógica de autenticación.

4. **ASR4 – Usabilidad para ciudadanos no técnicos**  
   > Interface debe ser intuitiva para personas mayores o con baja competencia digital.  
   → *Impacto*: Requiere diseño centrado en usuario (UX/UI), pruebas con usuarios reales, contraste de colores, texto legible, y asistencia contextual.

5. **ASR5 – Extensibilidad sin reestructuración**  
   > Futuros módulos (pagos en línea, citas, etc.) deben añadirse sin modificar la arquitectura base.  
   → *Impacto*: Requiere arquitectura modular, microservicios independientes, y contrato de API estable.