# Explotación y Mitigación de Gestión Insegura de Sesiones

Comienzo la actividad iniciando el entorno de pruebas multicontenedor creado en actividades anteriores con el comando 

'''bash
docker-compose up -d
'''
![levantar escenario](/imagenes/img1.png)

---

## Archivo auxiliar mostrar_sesion.php

Creo el archivo mostrar_sesion.php el cual tendrá el contenido 

'''php
<?php
session_start();

// Guardar la hora de inicio de la sesión si no está ya establecida
if (!isset($_SESSION['inicio'])) {
    $_SESSION['inicio'] = time();
}

$usuario = $_SESSION['user'] ?? "No autenticado";
$horaInicio = isset($_SESSION['inicio']) ? date("Y-m-d H:i:s", $_SESSION['inicio']) : "No iniciada";

echo "<h2> Informacion de la sesion</h2>";
echo "<ul>";
echo "<li><strong>Usuario:</strong> " . htmlspecialchars($usuario, ENT_QUOTES, 'UTF-8') . "</li>";
echo "<li><strong>Sesion activa:</strong> " . (session_status() === PHP_SESSION_ACTIVE ? "Si" : "No") . "</li>";
echo "<li><strong>Hora de inicio:</strong> " . $horaInicio . "</li>";
echo "<li><strong>Cookies:</strong><br><pre>" . print_r($_COOKIE, true) . "</pre></li>";
echo "</ul>";
// dependiendo  del archivo que estemos probando deberiamos cambiar abajo: sesion.php, sesion1.php, etc.
echo '<p><a href="session.php"> Volver a sesion.php</a></p>';
?>
'''

![mostrar_session.php](/imagenes/img2.png)

El cual me da ciertos permisos como por ejemplo 
+ Ver si la sesión está activa
+ Mostrar el nombre del usuario autenticado
+ Ver la hora exacra en que se inicio la sesión.
+ Listar el contenido con las cookies asociadas.
+ 
