# HABITA - Sistema de Gestión y Reservación de Habitaciones

## Evidencia GA7-220501096-AA5-EV03
**Aprendiz:** Juan David Muñoz López

## Descripción
HABITA es un sistema de gestión y reservación de habitaciones que permite administrar usuarios, habitaciones, reservas y pagos mediante servicios web REST.

## Tecnologías
- Java 21
- Jakarta Servlet 6
- Apache Tomcat 10.1
- Maven
- PostgreSQL
- Jackson
- BCrypt

## Servicios web REST

| Módulo | Método | Endpoint | Función |
|---|---|---|---|
| Autenticación | POST | /api/auth/registro | Registrar usuarios |
| Autenticación | POST | /api/auth/login | Iniciar sesión |
| Habitaciones | GET | /api/habitaciones | Consultar habitaciones |
| Habitaciones | POST | /api/habitaciones | Registrar habitaciones |
| Reservas | GET | /api/reservas | Consultar reservas |
| Reservas | POST | /api/reservas | Registrar reservas |
| Pagos | GET | /api/pagos | Consultar pagos |
| Pagos | POST | /api/pagos | Registrar pagos |

## Configuración local
1. Instalar Java 21, Maven, PostgreSQL y Apache Tomcat 10.1.
2. Crear la base de datos `habita_db`.
3. Configurar las credenciales de conexión en las variables de entorno utilizadas por `ConexionBD`.
4. Ejecutar `mvn clean package`.
5. Desplegar `target/HABITA.war` en Tomcat.

## Pruebas
Se verificaron las consultas GET de habitaciones, reservas y pagos mediante PowerShell, además de las pruebas de autenticación realizadas anteriormente.

## Documentación
Consultar el documento Word de la evidencia GA7-220501096-AA5-EV03.

## Repositorio
https://github.com/juan04davidmunoz-creator/HABTA/tree/ga7-220501096-aa5-ev03-servicios-web