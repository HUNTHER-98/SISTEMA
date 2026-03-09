# GUÍA DE MEJORES PRÁCTICAS - Sistema de Ganado

## Tabla de Contenidos
1. Seguridad
2. Validaciones
3. Estructura de Código
4. Base de Datos
5. Frontend
6. Testing

---

## 1. SEGURIDAD

### 1.1 Escapar Output (Prevenir XSS)
```php
// ❌ NUNCA HAGAS ESTO
<?php echo $_GET['nombre']; ?>

// ✅ SIEMPRE HAZLO ASÍ
<?php echo htmlspecialchars($_GET['nombre'], ENT_QUOTES, 'UTF-8'); ?>

// ✅ Para URLs
<?php echo htmlspecialchars(urldecode($_GET['url']), ENT_QUOTES, 'UTF-8'); ?>
```

### 1.2 Protección CSRF
```php
// En formularios
<?php csrf_token(); ?>
<input type="hidden" name="csrf_token" value="<?php echo $_SESSION['csrf_token']; ?>">

// En validación
if (!validarCSRFToken($_POST['csrf_token'])) {
    die('Token CSRF inválido');
}
```

### 1.3 Validación de Input
```php
// ✅ CORRECTO - Validar antes de usar
$email = filter_var($_POST['email'], FILTER_SANITIZE_EMAIL);
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    return array('exito' => false, 'mensaje' => 'Email inválido');
}

// ✅ Para números
$edad = (int)$_POST['edad'];
if ($edad <= 0 || $edad > 150) {
    return array('exito' => false, 'mensaje' => 'Edad inválida');
}

// ✅ Para URLs
$url = filter_var($_POST['url'], FILTER_VALIDATE_URL);
if (!$url) {
    return array('exito' => false, 'mensaje' => 'URL inválida');
}
```

### 1.4 Prepared Statements (Prevenir SQL Injection)
```php
// ❌ VULNERABLE
$query = "SELECT * FROM usuarios WHERE email = '$email'";

// ✅ SEGURO - Prepared Statement
$query = "SELECT * FROM usuarios WHERE email = ?";
$stmt = $con->prepare($query);
$stmt->bind_param("s", $email);
$stmt->execute();
$result = $stmt->get_result();
```

### 1.5 Hash de Contraseñas
```php
// ✅ CORRECTO
$hashed = password_hash($password, PASSWORD_BCRYPT, ['cost' => 12]);

// Verificar
if (password_verify($input_password, $hashed)) {
    // Contraseña correcta
}
```

---

## 2. VALIDACIONES

### 2.1 En Presentación (Frontend)
```php
// Validación básica antes de enviar
- Campos requeridos no vacíos
- Formato de email válido
- Longitud de strings (min/max)
- Números dentro de rango
- Tipo de archivo válido (para uploads)
```

### 2.2 En Negocio (Backend - Servidor)
```php
// Validaciones de reglas de negocio
- ¿El usuario existe?
- ¿El usuario tiene permiso?
- ¿El animal está disponible?
- ¿El saldo es suficiente?
- ¿La fecha es válida?
- ¿Los datos son coherentes?
```

### 2.3 En Datos (Database)
```php
// Constraints en BD
- Primary Key unique
- Foreign Keys validas
- Check constraints
- Not null en campos requeridos
- Unique constraints
```

### Ejemplo completo:
```php
// 1. Presentación (contacto.php)
$nombre = trim($_POST['nombre'] ?? '');
if (empty($nombre) || strlen($nombre) > 100) {
    $error = 'Nombre inválido';
}

// 2. Negocio (nContacto.php)
public function registrarContacto($nombre, $email, $mensaje) {
    if (empty($nombre) || !filter_var($email, FILTER_VALIDATE_EMAIL)) {
        return array('exito' => false, 'mensaje' => 'Datos incompletos');
    }
    // Llamar a datos
}

// 3. Datos (dContacto.php)
// INSERT con constraints en BD
```

---

## 3. ESTRUCTURA DE CÓDIGO

### 3.1 Capas
```
presentacion/           (Interacción usuario)
  ├─ pLogin.php        (Vistas)
  ├─ pGanado.php
  └─ admin/
  
negocio/               (Lógica de negocio)
  ├─ nUsuario.php     (Clases de negocio)
  ├─ nGanado.php
  └─ nVenta.php
  
datos/                (Acceso a base de datos)
  ├─ dConexion.php    (Clases de datos)
  ├─ dUsuario.php
  └─ dGanado.php
  
config/               (Configuración)
  ├─ config.php
  ├─ seguridad.php
  └─ validacion.php
```

### 3.2 Naming Conventions
```php
// Archivos de presentación
presentacion/pNombre.php (p = presentación)

// Archivos de negocio
negocio/nNombre.php (n = negocio)

// Archivos de datos
datos/dNombre.php (d = datos)

// Clases
class Nombre { }
class nUsuario { }
class dGanado { }

// Métodos
public function registrarUsuario() { }
public function obtenerPorId($id) { }
public function actualizarEstado($id, $estado) { }

// Variables
$usuario_id, $ganado_nombre, $es_activo
```

### 3.3 Formato de Respuesta
```php
// Todas las funciones de negocio deben retornar:
return array(
    'exito' => true/false,
    'mensaje' => 'Descripción del resultado',
    'datos' => $data  // Opcional
);

// Ejemplo
return array(
    'exito' => true,
    'mensaje' => 'Usuario creado exitosamente',
    'datos' => array('usuario_id' => 123, 'email' => 'test@mail.com')
);
```

### 3.4 Manejo de Errores
```php
// ✅ CORRECTO
try {
    $resultado = $nUsuario->registrarUsuario(...);
    if ($resultado['exito']) {
        header('Location: exito.php');
    } else {
        $error = $resultado['mensaje'];
    }
} catch (Exception $e) {
    $error = 'Error del sistema: ' . $e->getMessage();
}

// ❌ INCORRECTO
die('Error'); // Nunca usar die() en producción
```

---

## 4. BASE DE DATOS

### 4.1 Queries Eficientes
```php
// ❌ N+1 Problem
foreach ($usuarios as $usuario) {
    $ganado = obtenerGanadoPorUsuario($usuario['id']);  // Query por cada usuario
}

// ✅ Solución
$ganado_por_usuario = obtenerGanadoConUsuario();  // Una sola query
```

### 4.2 Índices
```sql
-- Crear índices en campos que se buscan frecuentemente
CREATE INDEX idx_email ON usuarios(email);
CREATE INDEX idx_usuario_id ON ganado(usuario_id);
CREATE INDEX idx_estado ON ganado(estado);
```

### 4.3 Queries con JOIN
```php
// ✅ Obtener ganado CON información del usuario en una sola query
SELECT 
    g.*,
    u.nombre as usuario_nombre,
    u.email as usuario_email
FROM ganado g
JOIN usuarios u ON g.usuario_id = u.id
WHERE g.estado = 'disponible'
ORDER BY g.fecha_creacion DESC;
```

---

## 5. FRONTEND

### 5.1 Rutas Relativas (Correctas)
```php
// Desde presentacion/catalogo.php
<?php echo $rootPath; ?>css/styles.css      // ← ../css/styles.css

// Desde presentacion/admin/listar_usuario.php
<?php echo $rootPath; ?>css/styles.css      // ← ../../css/styles.css

// Definir rootPath al inicio de CADA archivo
$rootPath = '../';       // 1 nivel arriba
$rootPath = '../../';    // 2 niveles arriba
```

### 5.2 Imágenes
```php
// ✅ CORRECTO
<img src="../uploads/imagen.jpg" alt="Descripción">
<img src="<?php echo $rootPath; ?>uploads/imagen.jpg">

// ❌ INCORRECTO (backslashes)
<img src="..\uploads\imagen.jpg">
```

### 5.3 Lazy Loading
```html
<!-- Agregar para mejorar rendimiento en catálogo -->
<img src="..." loading="lazy" alt="...">
```

### 5.4 Validación de Formularios
```php
// ✅ Mantener valores en caso de error
<input type="text" 
       value="<?php echo htmlspecialchars($_POST['nombre'] ?? ''); ?>"
       required>

// ✅ Mostrar errores especificados
<?php if (isset($errores)): ?>
    <?php foreach ($errores as $error): ?>
        <div class="alert alert-danger"><?php echo htmlspecialchars($error); ?></div>
    <?php endforeach; ?>
<?php endif; ?>
```

---

## 6. TESTING

### 6.1 Casos de Prueba Esenciales

#### Seguridad
```
[] Test XSS: ?exito=<script>alert('xss')</script>
[] Test SQL Injection: ' OR '1'='1
[] Test CSRF: Cambiar token en formulario
[] Test autenticación: Acceder sin sesión
[] Test autorización: Usuario intenta acceder admin
```

#### Funcionalidad
```
[] Crear usuario nuevo
[] Login con email correcto
[] Login con contraseña incorrecta
[] Registrar ganado nuevo
[] Filtrar por raza
[] Comprar animal disponible
[] Error al comprar no disponible
```

#### Rendimiento
```
[] Cargar página con 1000 animales
[] Descargar reporte PDF
[] Buscar con múltiples filtros
```

---

## 7. CHECKLIST PARA CADA FEATURE

Antes de hacer commit:

- [ ] ¿Validé input en backend?
- [ ] ¿Escapé todo output con htmlspecialchars()?
- [ ] ¿Usé prepared statements?
- [ ] ¿Agregué token CSRF en formularios?
- [ ] ¿Probé con datos inválidos?
- [ ] ¿Probé con XSS payloads?
- [ ] ¿Las rutas relativas son correctas?
- [ ] ¿Hay código comentado? (ELIMINAR)
- [ ] ¿Hay variables sin usar? (ELIMINAR)
- [ ] ¿Está bien indentado?
- [ ] ¿Los nombres son descriptivos?
- [ ] ¿Hay duplicación de código? (REFACTORIZAR)
- [ ] ¿El mensaje de error es claro?
- [ ] ¿Funciona en móvil?

---

## 8. COMANDOS GIT

```bash
# Commit de una mejora
git add archivo.php
git commit -m "fix: Corregir XSS en mis_ventas.php"

# Tipos de commits
fix:       Corrección de bugs
feat:      Nueva funcionalidad
refactor:  Cambio de código sin cambiar funcionalidad
style:     Cambios de formato
docs:      Cambios de documentación
test:      Agregar tests
chore:     Cambios en build, dependencias, etc
```

---

## 9. ÚTILES

### Funciones de Seguridad Recomendadas
```php
// En config/seguridad.php
function escaparHTML($texto) {
    return htmlspecialchars($texto, ENT_QUOTES, 'UTF-8');
}

function validarEmail($email) {
    return filter_var($email, FILTER_VALIDATE_EMAIL);
}

function validarURL($url) {
    return filter_var($url, FILTER_VALIDATE_URL);
}

function sanitizarNumero($numero) {
    return (int)filter_var($numero, FILTER_SANITIZE_NUMBER_INT);
}
```

### Template para Archivo Nuevo
```php
<?php
// Descripción corta del archivo
require_once __DIR__ . '/../../config/config.php';
require_once __DIR__ . '/../../config/seguridad.php';

// Verificar autenticación
verificarAutenticacion();

// Variables
$titulo = 'Título de Página';
$error = '';
$mensaje = '';

// Lógica principal
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Procesar formulario
}

// Incluir template
include 'template/header.php';
?>

<!-- HTML -->

<?php include 'template/footer.php'; ?>
```

---

**Última actualización:** Diciembre 4, 2025
**Versión:** 2.1
