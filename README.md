# PHP MVC Framework

Una plantilla minimalista y reutilizable de un framework MVC en PHP puro, sin dependencias externas. Ideal para aprender los conceptos fundamentales de arquitectura MVC.

## 🎯 Características

- ✅ **Router dinámico** - Sistema de rutas GET y POST
- ✅ **ORM ActiveRecord** - Abstracción de la base de datos
- ✅ **Sistema de alertas** - Validaciones integradas
- ✅ **Funciones helper** - Utilidades comunes
- ✅ **Arquitectura MVC** - Separación clara de responsabilidades
- ✅ **Seguridad** - Sanitización SQL y escapado de HTML

## 📋 Requisitos

- PHP 7.4 o superior
- MySQLi (extensión de MySQL)
- Composer (para autoload)

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/php-mvc-framework.git
cd php-mvc-framework

# Instalar dependencias de Composer
composer install

# Instalar dependencias de npm (opcional, para SASS/Gulp)
npm install

# Configurar la base de datos
# Editar: includes/database.php
```

### Configurar la Base de Datos

En `includes/database.php`:

```php
$db = mysqli_connect('localhost', 'usuario', 'password', 'nombre_bd');

if (!$db) {
    echo "Error de conexión";
    exit;
}
```

## 📁 Estructura del Proyecto

```
.
├── public/
│   └── index.php           # Punto de entrada de la aplicación
├── includes/
│   ├── app.php            # Configuración e inicialización
│   ├── database.php       # Conexión a la BD
│   └── funciones.php      # Funciones helper
├── models/
│   └── ActiveRecord.php   # ORM base
├── controllers/           # Controladores (tus clases)
├── views/
│   ├── layout.php         # Plantilla principal
│   └── [tus-vistas].php   # Vistas individuales
├── src/
│   ├── js/                # JavaScript
│   └── scss/              # Estilos SASS
├── Router.php             # Sistema de rutas
├── package.json           # Dependencias npm
└── composer.json          # Autoload PHP
```

## 🔧 Cómo Usar

### 1. Crear un Modelo

```php
<?php
namespace Model;

class Usuario extends ActiveRecord {
    protected static $tabla = 'usuarios';
    protected static $columnasDB = ['id', 'nombre', 'email', 'password'];
    
    public $id;
    public $nombre;
    public $email;
    public $password;
}
```

### 2. Crear un Controlador

```php
<?php
namespace Controller;

use MVC\Router;
use Model\Usuario;

class UsuarioController {
    public static function index(Router $router) {
        $usuarios = Usuario::all();
        $router->render('usuarios/index', [
            'usuarios' => $usuarios
        ]);
    }
}
```

### 3. Definir Rutas

En `public/index.php`:

```php
$router = new Router();

// Rutas GET
$router->get('/', [UsuarioController::class, 'index']);
$router->get('/usuarios', [UsuarioController::class, 'index']);

// Rutas POST
$router->post('/usuarios/crear', [UsuarioController::class, 'crear']);

$router->comprobarRutas();
```

### 4. Crear una Vista

En `views/usuarios/index.php`:

```php
<h1>Usuarios</h1>

<?php foreach($usuarios as $usuario): ?>
    <p><?php echo s($usuario->nombre); ?></p>
<?php endforeach; ?>
```

## 📚 API Reference

### Router

#### `get($url, $callback)`
Define una ruta GET

```php
$router->get('/login', function() {
    echo "Mostrar formulario";
});
```

#### `post($url, $callback)`
Define una ruta POST

```php
$router->post('/login', function() {
    echo "Procesar login";
});
```

#### `comprobarRutas()`
Valida y ejecuta la ruta solicitada

```php
$router->comprobarRutas();
```

#### `render($view, $datos)`
Renderiza una vista con datos

```php
$router->render('dashboard', [
    'titulo' => 'Mi Dashboard',
    'usuario' => $usuario
]);
```

---

### ActiveRecord (ORM)

#### Propiedades Estáticas

```php
protected static $tabla = 'usuarios';        // Nombre de la tabla
protected static $columnasDB = ['id', 'nombre']; // Columnas
protected static $alertas = [];              // Mensajes de validación
```

#### Métodos de Lectura

```php
// Obtener todos los registros
$usuarios = Usuario::all();

// Buscar por ID
$usuario = Usuario::find(1);

// Obtener los primeros N registros
$usuarios = Usuario::get(10);
```

#### Métodos de Escritura

```php
// Crear
$usuario = new Usuario();
$usuario->nombre = "Juan";
$usuario->email = "juan@mail.com";
$usuario->guardar();  // INSERT

// Actualizar
$usuario = Usuario::find(1);
$usuario->nombre = "Juan Actualizado";
$usuario->guardar();  // UPDATE

// Eliminar
$usuario = Usuario::find(1);
$usuario->eliminar();  // DELETE
```

#### Métodos de Utilidad

```php
// Sincronizar objeto con datos (ej: del formulario)
$usuario->sincronizar($_POST);

// Obtener atributos del objeto
$atributos = $usuario->atributos();

// Agregar alerta
Usuario::setAlerta('error', 'El email es requerido');

// Obtener alertas
$alertas = Usuario::getAlertas();
// Retorna: ['error' => ['El email es requerido']]
```

---

### Funciones Helper

```php
// Depuración
debuguear($variable);  // var_dump() visual

// Seguridad
s($html);  // Escapa caracteres HTML (previene XSS)
```

## 🔐 Seguridad

### SQL Injection
El framework sanitiza automáticamente los datos antes de insertarlos:

```php
$usuario->nombre = "Juan'; DROP TABLE usuarios; --";
$usuario->guardar();  // Seguro, escapa los caracteres peligrosos
```

### XSS
Usa la función `s()` para escapar HTML:

```php
<p><?php echo s($usuario->nombre); ?></p>
```

## 📖 Ejemplo Completo

### 1. Modelo (models/Usuario.php)

```php
<?php
namespace Model;

class Usuario extends ActiveRecord {
    protected static $tabla = 'usuarios';
    protected static $columnasDB = ['id', 'nombre', 'email', 'password'];
    
    public $id;
    public $nombre;
    public $email;
    public $password;
}
```

### 2. Controlador (controllers/UsuarioController.php)

```php
<?php
namespace Controller;

use MVC\Router;
use Model\Usuario;

class UsuarioController {
    public static function index(Router $router) {
        $usuarios = Usuario::all();
        $router->render('usuarios/index', [
            'usuarios' => $usuarios
        ]);
    }
    
    public static function crear(Router $router) {
        $usuario = new Usuario($_POST);
        $usuario->guardar();
        
        header('Location: /usuarios');
    }
}
```

### 3. Rutas (public/index.php)

```php
<?php
require_once __DIR__ . '/../includes/app.php';

use MVC\Router;
use Controller\UsuarioController;

$router = new Router();

$router->get('/', [UsuarioController::class, 'index']);
$router->post('/usuarios/crear', [UsuarioController::class, 'crear']);

$router->comprobarRutas();
```

### 4. Vista (views/usuarios/index.php)

```php
<h1>Listado de Usuarios</h1>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Nombre</th>
            <th>Email</th>
        </tr>
    </thead>
    <tbody>
        <?php foreach($usuarios as $usuario): ?>
            <tr>
                <td><?php echo $usuario->id; ?></td>
                <td><?php echo s($usuario->nombre); ?></td>
                <td><?php echo s($usuario->email); ?></td>
            </tr>
        <?php endforeach; ?>
    </tbody>
</table>
```

## 🧪 Conceptos Clave

### MVC Architecture
- **Model** - Lógica y datos (ActiveRecord)
- **View** - Presentación HTML
- **Controller** - Lógica de negocio

### Static vs self::
- `self::` - Accede a la clase donde está definido
- `static::` - Accede a la clase que fue llamada (herencia)

### ORM (Object-Relational Mapping)
Convierte registros de BD en objetos PHP, eliminando la necesidad de escribir SQL manualmente.

## 📝 Notas Importantes

- Las vistas tienen acceso automático a los datos pasados (variables dinámicas)
- Siempre sanitiza entrada del usuario con `s()`
- El framework automáticamente escapa SQL en operaciones CRUD
- Usa `validar()` y `setAlerta()` para manejo de errores

