# Práctica 5 — Framework Spring Boot

Aplicación web desarrollada con **Spring Boot**, **Spring MVC**, **Thymeleaf** y **REST Controllers** para la asignatura de *Programación y Plataformas Web* (Universidad Politécnica Salesiana).

## Endpoints implementados

### Vistas MVC (`@Controller` + Thymeleaf)
- `/saludo` — Verifica que el servidor Spring Boot se encuentra activo (`SaludoController`).
- `/informacion` — Envía atributos del servidor desde el controlador hacia la vista mediante `Model` (`InformacionController`).
- `/gestionUsuarios` — Gestiona e inyecta una instancia del modelo `Usuario` en una vista con Bootstrap (`UsuarioController`).

### Servicios REST (`@RestController` + JSON)
- `/api/saludo` — Retorna un mensaje de estado en formato JSON (`SaludoRestController`).
- `/api/v1/usuarios` — Expone los atributos del objeto `Usuario` serializados como JSON (`UsuarioRestController`).

## Autor
**Dylan Aguilar** (`daguilarq@est.ups.edu.ec`)
