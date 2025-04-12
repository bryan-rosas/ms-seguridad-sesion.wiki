## **Introducción**
El **Servicio de Autenticación y Métricas** es un microservicio desarrollado con **Spring Boot** y diseñado para gestionar la autenticación de usuarios y registrar métricas sobre los inicios de sesión exitosos. Este servicio es ideal para proyectos que necesiten:
- Verificar credenciales de usuarios.
- Integrar métricas para la monitorización usando **Micrometer** (con soporte para Prometheus/Grafana).
- Escalar fácilmente mediante contenedores Docker.

## **Arquitectura del Proyecto**
Este proyecto sigue una arquitectura **limpia** basada en los principios de Spring:
```
src
├── main
│   ├── java
│   │   └── pe.bci.banco.ms.seguridad.sesion.auth
│   │       ├── application       # Lógica de negocio (Casos de uso)
│   │       ├── domain            # Entidades del dominio
│   │       ├── infrastructure    # Configuración e integración (seguridad, JWT, etc.)
│   │       └── ...
│   └── resources
│       ├── application.properties # Configuración de la aplicación
│       └── ...
├── test
│   └── java                      # Pruebas unitarias
```
### **Diagrama de Arquitectura**
![Captura de pantalla 2025-04-11 a la(s) 7 35 02 p  m](https://github.com/user-attachments/assets/9f8dbbb5-e7fa-4f2b-92a2-35d3cc9eb063)


### **Diagrama entidad relacion**
![Captura de pantalla 2025-04-11 a la(s) 7 29 44 p  m](https://github.com/user-attachments/assets/792e8a9c-7d80-4f10-bdad-d716f5a3c65f)

