# SistemaWebSAE
const express = require('express');
const mysql = require('mysql2');
const path = require('path');

const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static(__dirname));

const db = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: '',
    database: 'SistemaWebSAE'
});

db.connect((err) => {
    if (err) {
        console.error('❌ Error al conectar a MySQL:', err.message);
        return;
    }
    console.log('✅ Conexión exitosa a la base de datos MySQL (SistemaWebSAE)');
});

app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'index.html'));
});

app.get('/usuario', (req, res) => {
    res.sendFile(path.join(__dirname, 'usuario.html'));
});

app.get('/supervisor', (req, res) => {
    res.sendFile(path.join(__dirname, 'supervisor.html'));
});

app.get('/administrador', (req, res) => {
    res.sendFile(path.join(__dirname, 'admin.html'));
});

const PORT = 3000;
app.listen(PORT, () => {
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f4f6f9;
    color: #333333;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
}

.container {
    background-color: #ffffff;
    width: 100%;
    max-width: 500px;
    padding: 40px;
    border-radius: 12px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
    text-align: center;
}

h1 {
    font-size: 1.8rem;
    color: #1e293b;
    margin-bottom: 8px;
}

p.subtitle {
    font-size: 0.95rem;
    color: #64748b;
    margin-bottom: 24px;
}

hr {
    border: none;
    border-top: 1px solid #e2e8f0;
    margin: 20px 0;
}

.nav-menu {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.btn-link {
    display: block;
    width: 100%;
    padding: 12px 20px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    color: #ffffff;
    transition: opacity 0.2s;
}

.btn-link:hover {
    opacity: 0.9;
}

.btn-usuario { background-color: #2563eb; }
.btn-supervisor { background-color: #d97706; }
.btn-admin { background-color: #dc2626; }

.btn-back {
    display: inline-block;
    margin-top: 10px;
    color: #64748b;
    text-decoration: none;
    font-weight: 500;
}

.btn-back:hover {
    color: #0f172a;
}

.badge {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 700;
    margin-bottom: 16px;
    text-transform: uppercase;
}

.badge-user { background-color: #dbeafe; color: #1e40af; }
.badge-sup { background-color: #fef3c7; color: #92400e; }
.badge-admin { background-color: #fee2e2; color: #991b1b; }
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema Web SAE - Inicio</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Sistema Web SAE</h1>
        <p class="subtitle">Selecciona el módulo al que deseas acceder:</p>
        
        <nav class="nav-menu">
            <a href="/usuario" class="btn-link btn-usuario">Panel Usuario</a>
            <a href="/supervisor" class="btn-link btn-supervisor">Panel Supervisor</a>
            <a href="/administrador" class="btn-link btn-admin">Panel Administrador</a>
        </nav>
    </div>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel - Usuario</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <span class="badge badge-user">Rol: Usuario</span>
        <h1>Panel de Usuario</h1>
        <p class="subtitle">Módulo para la consulta de catálogo e información general.</p>
        <hr>
        <a href="/" class="btn-back">← Volver al Menú Principal</a>
    </div>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel - Supervisor</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <span class="badge badge-sup">Rol: Supervisor</span>
        <h1>Panel de Supervisor</h1>
        <p class="subtitle">Módulo para la gestión de ventas, pedidos e inventario.</p>
        <hr>
        <a href="/" class="btn-back">← Volver al Menú Principal</a>
    </div>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel - Administrador</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <span class="badge badge-admin">Rol: Administrador</span>
        <h1>Panel de Administrador</h1>
        <p class="subtitle">Control total del sistema: usuarios, roles y auditoría.</p>
        <hr>
        <a href="/" class="btn-back">← Volver al Menú Principal</a>
    </div>
</body>
</html>
    console.log(`🚀 Servidor ejecutándose en: http://localhost:${PORT}`);
});
