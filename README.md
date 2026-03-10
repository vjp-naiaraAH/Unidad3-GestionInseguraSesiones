# Unidad 3-Explotación y Mitigación de Gestión Insegura de Sesiones

## ¿De qué va esta actividad?

Esta tarea consiste en explotar una vulnerabilidad real de **gestión insegura de sesiones** en una aplicación web PHP sencilla (session.php) y luego aplicar correcciones paso a paso para dejarla segura.

Lo que hacemos:
- Demostramos cómo robar una sesión copiando la cookie PHPSESSID (con DevTools, curl y Wireshark).
- Aplicamos mitigaciones progresivas: regenerar ID de sesión, validar IP/User-Agent, poner atributos seguros a la cookie (HttpOnly/Secure/SameSite), obligar HTTPS y añadir logout que funcione de verdad.
- Al final, la aplicación pasa de ser vulnerable en segundos a resistir esos ataques típicos.

Todo documentado con capturas para que se vea el antes y el después.