# Explotación y Mitigación de Gestión Insegura de Sesiones

Comienzo la actividad iniciando el entorno de pruebas multicontenedor creado en actividades anteriores con el comando 

```bash
docker-compose up -d
```

![levantar escenario](/imagenes/img1.png)

---

## Archivo auxiliar mostrar_sesion.php

Creo el archivo mostrar_sesion.php el cual tendrá el contenido 

```php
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
```

![mostrar_session.php](/imagenes/img2.png)

El cual me da ciertos permisos como por ejemplo 
+ Ver si la sesión está activa
+ Mostrar el nombre del usuario autenticado
+ Ver la hora exacra en que se inicio la sesión.
+ Listar el contenido con las cookies asociadas.

---

## Código vulnerable

A continuación creo otro archivo vulnerable que voy a llamar session.php y va a tener el siguiente contenido:

```php
<?php
session_start();

if (isset($_GET['user'])) {
    $_SESSION['user'] = $_GET['user'];
    echo "Sesión iniciada como: " . htmlspecialchars($_SESSION['user']);
    // Enlace al visor de sesi  n
    echo '<br><a href="mostrar_sesion.php"> Ver detalles de la sesion</a>';
}
?>

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Inicio de Sesión Inseguro</title>
</head>
<body>
    <h2>Iniciar sesión</h2>
    <form method="GET">
        <label for="user">Usuario:</label>
        <input type="text" id="user" name="user" required>
        <button type="submit">Iniciar sesión</button>
    </form>
</body>
</html>
```

![contenido session.php](/imagenes/img3.png)

Ahora navego encualquier navegador, yo en mi caso desde firefox que es el que tengo instalado en mi máquina virtual a la ruta http://localhost/session.php y saldrá un formulario como de inicio de sesión en el que únicamente basta para autenticarse el nombre del usuarios, en mi caso pondré ***admin***.

![web session.php](/imagenes/img4.png)

El forulario como se ve en la URL de la próxima captura se encía como **http://localhost/sesion.php?user=admin** y con método GET. Además la propia web me informa de que he iniciado sesión como el usuario ***admin*** que es el introducido anteriormente.

![web session.php login](/imagenes/img5.png)

Lo que nos da en conclusión esta web es que es vulnerable. Pero... ¿por qué?
1. Ni se valida ni se sanea el parámetro user, lo que permite que hay inyecciones.
2. No se regenera el identificador de sesión al iniciar la misma, lo que permite la reutilización.
3. No hay restricciones de seguridad en la cookie de sesión, lo que facilita ataques como Session Hijacking.
4. La sesión puede ser manipulada fácilmente modificando la URL (por ejemplo añadiendo: ?user=SuperAdmin) para acceder con cualquier usuario, incluso con usuarios privilegiados. (Sobretodo en este caso en concreto puesto que no tenemos usuario-contraseña, sino que solo accedemos con el usuario).

---

## Explotación de Session Hijacking

Voy a comenzar viendo el encabezado ***Set-Cookie*** para acceder a los datos de sesión.
1. Abrir la página en donde se ejecuta el código PHP.
2. Clic derecho e Inspeccionar para abrir las herramientas de desarrollador.
3. Clic sobre network
4. Clic en All 

![Set-Cookie](/imagenes/img6.png)

5. Recargo la página con la tecla <F5> y apareceran cosillas. En este caso me interesa buscar la petición en la que ponga index.php o login.php

![F5 con cosas](/imagenes/img7.png)

6. Selecciono el paquete 200 que es tipo **GET** y me voy al apartado de <Request Headers> y ahí está mi cookie

![La cookie legal](/imagenes/img8.png)

---

### Ataque detallado: Session Hijacking

En este apartado se va a detallar como un ataque puede explotar este código vulnerable para secuestrar la sesión de un usuario.

+ El usuario legítimo inicia sesion en la web.

   1. El usuario accede a la página y pasa su nombre de usuario en la URL:
    ```
    http://localhost/session.php?user=admin
    ```
   2. EL sevidor crea una sesión que almacenará en una variable.
   3. El navegador almacena la cookie de session: <Cookie: PHPSESSID=laqueseaporquenotengocopiadalamia; path=/;>
   4. Ahora cada vez que el usuario haga una solicitud, el navegador enviará la cookie: Cookie: <PHPSESSID=laqueseaporquenotengocopiadalamia> 
![ctr+c ctr+v](/imagenes/img9.png)

+ Robo la cookie de sesión
    1. Para ello necesito tener la Session ID (PHPSESSID) de la víctima o usuario legítimo. Para ello voy a usar la Forma 1 de la actividad.
    **FORMA 1: ROBAR LA COOKIE MEDIANTE CAPTURA DE TRÁFICO (MITM)**
    Como esta web no usa HTTPS puedo capturar paquetes de red con herramientas como wireshark. Para ejecutar esta poderosa herramienta voy a invocarla poniendo en el cmd
    ``` bash
    sudo wireshark
    ```
    i. Y a continuaación me pide elegir una interfaz puesto que hay varias de los diferentes contenedores que tenemos abiertos de docker. Para saber cual debo usar voy a generar tráfico recargando con <F5> la página del formulario, y saldrá que hay tráfico en algunas de las interfaces. 
    ![trafico interfaz](/imagenes/img10.png)
    ii. La rez en la que se produce la activdad es la que empieza por br... y es la que selecciono en este caso. Vuelvo a generar tráfico y lo capturo, como filtro en wireshark pondré http.cookie y me llegará varios paquetes de este tipo, el que me interesa es el de protocolo GET
     ![wireshark get](/imagenes/img11.png)
    iii. Hago docle clic sobre ese paquete y se habre una ventana con todos los datos, pero lo que interesa es el apartado <Hypertext Transfer Protocol> allí veo la información de las variables
     ![de nuevo la cookie](/imagenes/img12.png)

---

**¿CÓMO SE USA LA COOKIE ROBADA?**

Una vez que yo (el atacante) tendo la cookie de sesión la puedo usar para suplantar a la víctima (también yo).
1. Editar las cookies en el navegador
2. Ir a Application > Storage > Cookies
3. Seleccionar https://localhost
4. Modificar PHPSESSID y reemplazarlo por el valor robado
5. Enviar el Session ID a la solicitud
6. Añadiendo manualmente la cookie desde el terminal con curl:
```bash
curl -b "PHPSESSID=laqueseaporquenotengocopiadalamia" https://localhost/sesion.php
```
![curl](/imagenes/img13.png)
7. Acceso a la cuenta de la víctima. AHora ya tendríamos control total sobre el usuario de la víctima.

--- 

## Mitigación de problemas

Para evitar por ejemplo este ataque se podría hacer implementando siferentes medidas.

### Validar la IP y User-Agent del usuario

Creo el archivo session1.php con
```bash
nano ./www/session1.php
```

Que contendrá el siguiente código
```php
<?php

// Bloquear acceso desde hosts no permitidos
$hosts_permitidos = ['localhost', 'pps.edu', 'www.pps.edu'];
// Comprobar si el host actual está en la lista
if (!in_array($_SERVER['HTTP_HOST'], $hosts_permitidos, true)) {
    die("Acceso no autorizado: este script solo puede ejecutarse en " . implode(', ', $hosts_permit>
}


// Mostrar errores durante pruebas
ini_set('display_errors', 1);
error_reporting(E_ALL);

// Configuración segura de la cookie de sesión
session_set_cookie_params([
    'lifetime' => 1800,
    'path' => '/',
    'domain' => 'pps.edu', //   IMPORTANTE! Esto solo funcionará en pps.edu, no en localhost
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax'
]);

session_start();
session_regenerate_id(true); // Prevención de session fixation

$sesion_valida = true;

// Validación de IP para evitar Session Hijacking
if (!isset($_SESSION['ip'])) {
    $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
} elseif ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR']) {
    session_unset();
    session_destroy();
    $sesion_valida = false;
}

// Verificar tiempo de inactividad (30 minutos)
if ($sesion_valida) {
    if (!isset($_SESSION['last_activity'])) {
        $_SESSION['last_activity'] = time();
    } elseif (time() - $_SESSION['last_activity'] > 1800) {
        session_unset();
        session_destroy();
        $sesion_valida = false;
    } else {
        $_SESSION['last_activity'] = time();
    }
}

// Procesar usuario si la sesión es válida
if ($sesion_valida) {
    if (!isset($_SESSION['user'])) {
        if (isset($_GET['user'])) {
            $_SESSION['user'] = htmlspecialchars($_GET['user'], ENT_QUOTES, 'UTF-8');
        } else {
            $_SESSION['user'] = "Desconocido";
        }
    }
    $mensaje = "Sesión iniciada como: " . $_SESSION['user'];
 // Enlace al visor de sesión
    echo '<br><a href="mostrar_sesion.php">Ver detalles de la sesión</a>';

} else {
    $mensaje = "Error: sesión inválida por IP no coincidente o inactividad. Vuelve a iniciar sesión.";
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Inicio de Sesion Seguro</title>
</head>
<body>
    <h2>Iniciar sesi  n</h2>
    <p><?= $mensaje ?></p>
    <form method="GET">
        <label for="user">Usuario:</label>
        <input type="text" id="user" name="user" required>
        <button type="submit">Iniciar sesion</button>
    </form>
</body>
</html>
```

![session1php](/imagenes/img14.png)

En este fichero hay que cambiar en la línea que pone echo el archivo de <mostrar_sesion.php> a <session1.php>

![cambiosfichero](/imagenes/img15.png)

Algunas de las medidas de seguridad implementadas en el fichero session1.php son:
+ Seguridad en sesiones
  + Regeneración de sesión
  + Validación de IP
  + Expiración por inactividad
+ Protección contra ataques:
  + Prevención de XSS con htmlspecialchars()
  + Protección contra secuestro de sesión (Sesion Hijacking)
![cambia cookie](/imagenes/img17.png)
Este código refuerza la seguridad de sesiones en PHP y es una buena práctica para aplicaciones web que manejen autenticación de usuarios.

![web con el session1.php](/imagenes/img16.png)

---

## Mejoras de seguridad adicionales

### Habilitar HTTPS con SSL/TLS 
Otra de las cosas que nos ayudan a mejorar la seguridad es habilitando el protocolo SSL. PAra ello hay que configurar el servidcio **Apache** para que pueda usar ***SSL***.
Comienzo creando los certificados. para ello tengo que ejecutar el contenedor Docker.
Y dentro del contenedor php:
```bash
mkdir -p /etc/apache2/ssl
cd /etc/apache2/ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.crt
exit
``` 
![ejecutar docker](/imagenes/img19.png)

Ahora cambio al directorio correspondiente con el comando 

```pbash
cd docker-compose-lamp/./config/vhosts/
```

Dentro creo el fichero <default-ssl.conf>
que contendrá lo siguiente:

```php
<VirtualHost *:80>

    ServerName www.pps.edu

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>

<VirtualHost *:443>
    ServerName www.pps.edu

    DocumentRoot /var/www/html

    #activar uso del motor de protocolo SSL
    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl/localhost.crt
    SSLCertificateKeyFile /etc/apache2/ssl/localhost.key
    <Directory /var/www/html>
	AllowOverride All
	Require all granted
    </Directory>
</VirtualHost>
```

![fichero ssl](/imagenes/img20.png)

---

Habilito el módulo SSL y deshabilito el que tenía hasta ahora que era el default
![docker exec](/imagenes/img21.png)

---

En el fichero /etc/hosts tengo que poner al lado de 127.0.0.1 en vez de clocalhost 
´´´bash
pps.edu www.pps.edu
´´´
![fichero /etc/hosts](/imagenes/img22.png)

---

A continuación creo el fichero session2.php el cual contendrá el siguiente ocntenido:
```php
<?php
// Redirigir HTTP a HTTPS
if (!isset($_SERVER['HTTPS']) || $_SERVER['HTTPS'] !== 'on') {
    header("Location: https://" . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
    exit();
}

// Configuración segura de cookies
session_set_cookie_params([
    'lifetime' => 1800,
    'path' => '/',
    'domain' => 'pps.edu',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
]);

session_start();

// Simulación de ataque por fijación de sesión
if (isset($_GET['fix_session_id'])) {
    session_id($_GET['fix_session_id']); // Sólo demostración
}

session_regenerate_id(true);

// Validación IP + User-Agent
if (!isset($_SESSION['ip']) || !isset($_SESSION['user_agent'])) {
    $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
    $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
} elseif ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR'] || $_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
    session_destroy();
    die("Posible secuestro de sesión detectado.");
}

// Expiración por inactividad
if (!isset($_SESSION['last_activity'])) {
    $_SESSION['last_activity'] = time();
} elseif (time() - $_SESSION['last_activity'] > 1800) {
    session_unset();
    session_destroy();
    header("Location: session2.php?timeout=1");
    exit();
} else {
    $_SESSION['last_activity'] = time();
}

// Control de intentos (simulado)
if (!isset($_SESSION['intentos'])) {
    $_SESSION['intentos'] = 0;
}
if ($_SESSION['intentos'] >= 5) {
    die("Demasiados intentos. Inténtalo más tarde.");
}

// Logout
if (isset($_GET['logout'])) {
    session_unset();
    session_destroy();
    header("Location: session2.php?loggedout=1");
    exit();
}

// Captura de usuario
if (isset($_GET['user'])) {
    $_SESSION['user'] = htmlspecialchars($_GET['user'], ENT_QUOTES, 'UTF-8');
}

$usuario = $_SESSION['user'] ?? null;
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Inicio de Sesión Seguro</title>
</head>
<body>
    <h2>Iniciar sesión</h2>
    <?php if (isset($_GET['timeout'])): ?>
        <p style="color:red;">La sesión ha expirado por inactividad.</p>
    <?php elseif (isset($_GET['loggedout'])): ?>
        <p style="color:green;">Sesión cerrada correctamente.</p>
    <?php endif; ?>

    <?php if ($usuario): ?>
        <p>Sesión iniciada como: <strong><?= $usuario ?></strong></p>
    	<p><br><a href="mostrar_sesion.php"> Ver detalles de la sesión</a></br></p>
        <p><a href="?logout=1">Cerrar sesión</a></p>
    	// Enlace al visor de sesión
    <?php else: ?>
        <form method="GET">
            <label for="user">Usuario:</label>
            <input type="text" id="user" name="user" required>
            <button type="submit">Iniciar sesión</button>
        </form>
    <?php endif; ?>
</body>
</html>
```
![fichero session2.php](/imagenes/img23.png)

---

Ahora al buscar el formulario tengo que poner <http://pps.edu/session2.php>

![formulario con busqueda pps.edu](/imagenes/img24.png)


Ahora al acceder al formulario y logearnos con el usuario saldrá un nuevo botón llamado <Cerrar sesión> el cual servirá para como bien indica el nombre cerrar la sesión del usuario y mandarnos de nuevo al formulario 

![formulario con boton](/imagenes/img25.png)

Y ahora cuando use ese botón nos llevará a la página para loggearnos con otro usuario pero pondrá que hemos cerrado la sesión del usuario anterior correctamente.

![sesion cerrada](/imagenes/img26.png)


---

## Conclusión

Partimos de una sesión que se robaba copiando la cookie y terminamos con HTTPS obligatorio, regeneración de ID, validación IP/User-Agent, SameSite=Strict y logout seguro.  

De expuesta total a protegida contra los ataques principales de gestión de sesiones.

Buen ejercicio para entender por qué nunca hay que dejar las sesiones "tal cual vienen".

