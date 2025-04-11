## **Introducción**
El **Servicio de Autenticación y Métricas** es un microservicio desarrollado con **Spring Boot** y diseñado para gestionar la autenticación de usuarios y registrar métricas sobre los inicios de sesión exitosos. Este servicio es ideal para proyectos que necesiten:
- Verificar credenciales de usuarios.
- Integrar métricas para la monitorización usando **Micrometer** (con soporte para Prometheus/Grafana).
- Escalar fácilmente mediante contenedores Docker.

## **Arquitectura del Proyecto**
Este proyecto sigue una arquitectura **multicapa** basada en los principios de Spring:
- **Controller**: Gestiona las solicitudes HTTP y expone los endpoints.
- **Service**: Contiene la lógica de negocio.
- **Repository**: Interactúa con la base de datos.
- **Métricas**: Utiliza **Micrometer** para registrar datos relacionados con la lógica de la aplicación.

### **Diagrama de Arquitectura**
``` plaintext
    [Usuario] ---> [Controller] ---> [Service] ---> [Repository] ---> [Base de Datos]
                         |
                         v
               [Métricas Registradas]
```
