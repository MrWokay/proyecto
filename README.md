<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>InventarioPro - UML Jinotega</title>
    <script>
        tailwind = {
            darkMode: 'class'
        }
    </script>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-800 dark:bg-slate-900 dark:text-gray-100 font-sans p-4 md:p-8 transition-colors duration-200">

    <div id="modal-perfil-usuario" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-white dark:bg-slate-800 w-full max-w-md rounded-2xl p-6 shadow-xl border dark:border-slate-700 space-y-4">
            <div class="flex justify-between items-center border-b dark:border-slate-700 pb-3">
                <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2">👤 Gestionar Mi Perfil</h3>
                <button onclick="cerrarModalPerfil()" class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-xl font-bold p-1">&times;</button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Nombre Completo</label>
                    <input id="mp-input-nombre" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                </div>
                <div class="grid grid-cols-3 gap-3">
                    <div class="col-span-1">
                        <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Edad</label>
                        <input id="mp-input-edad" type="number" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                    </div>
                    <div class="col-span-2">
                        <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Teléfono</label>
                        <input id="mp-input-telefono" type="tel" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                    </div>
                </div>
                <div>
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Correo Electrónico</label>
                    <input id="mp-input-correo" type="email" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                </div>
                <div>
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Contraseña de Seguridad</label>
                    <input id="mp-input-pass" type="password" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                </div>
            </div>

            <div class="pt-3 flex justify-end gap-2 border-t dark:border-slate-700">
                <button onclick="cerrarModalPerfil()" type="button" class="bg-gray-200 dark:bg-slate-700 text-gray-700 dark:text-gray-200 font-bold text-xs px-4 py-2.5 rounded-xl transition">Cancelar</button>
                <button onclick="guardarCambiosPerfil()" type="button" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition shadow-sm">Guardar Cambios</button>
            </div>
        </div>
    </div>

    <div id="modal-medidas" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-white dark:bg-slate-800 w-full max-w-lg rounded-2xl p-6 shadow-xl border dark:border-slate-700 space-y-4 max-h-[90vh] overflow-y-auto">
            <div class="flex justify-between items-start">
                <div>
                    <span id="modal-tag-tipo" class="text-[10px] font-bold px-2 py-0.5 rounded-full uppercase bg-slate-100 dark:bg-slate-900 text-gray-500">Categoría</span>
                    <h3 class="text-lg font-bold text-slate-900 dark:text-white mt-1">Detalles del Artículo</h3>
                </div>
                <button onclick="cerrarModalMedidas()" class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-200 text-xl font-bold p-1">&times;</button>
            </div>
            
            <input type="hidden" id="modal-item-id">
            <input type="hidden" id="modal-origen-datos">

            <div class="space-y-3">
                <div>
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Nombre del Producto</label>
                    <input id="modal-input-nombre" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white disabled:opacity-70 focus:outline-none focus:ring-2 focus:ring-blue-400">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Cantidad / Magnitud</label>
                        <input id="modal-input-cantidad" type="number" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white disabled:opacity-70 focus:outline-none focus:ring-2 focus:ring-blue-400">
                    </div>
                    <div>
                        <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Tipo de Medida</label>
                        <select id="modal-input-medida" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white disabled:opacity-70 focus:outline-none focus:ring-2 focus:ring-blue-400">
                            <option value="Unidades">Unidades (uds)</option>
                            <option value="Yardas">Yardas (yd)</option>
                            <option value="Metros">Metros (m)</option>
                            <option value="Litros">Litros (L)</option>
                            <option value="Kilogramos">Kilogramos (kg)</option>
                        </select>
                    </div>
                </div>
                <div>
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block mb-1">Precio / Costo</label>
                    <input id="modal-input-precio" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white disabled:opacity-70 focus:outline-none focus:ring-2 focus:ring-blue-400">
                </div>
                
                <div id="modal-seccion-foto" class="space-y-2 pt-1">
                    <label class="text-xs font-bold text-gray-500 dark:text-gray-400 block">Actualizar Imagen del Artículo</label>
                    <input id="modal-input-img-url" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-400">
                    <input id="modal-input-img-file" type="file" accept="image/*" class="block w-full text-xs text-gray-500 file:mr-3 file:py-1.5 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-blue-50 dark:file:bg-slate-700 file:text-blue-600 dark:file:text-blue-400 hover:file:bg-blue-100 cursor-pointer">
                </div>
            </div>

            <div class="pt-2 flex justify-end gap-2">
                <button onclick="cerrarModalMedidas()" type="button" class="bg-gray-200 dark:bg-slate-700 text-gray-700 dark:text-gray-200 font-bold text-xs px-4 py-2.5 rounded-xl transition">Cerrar</button>
                <button id="modal-btn-guardar" onclick="guardarMedidasModal()" type="button" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-4 py-2.5 rounded-xl transition shadow-sm hidden">Guardar Cambios</button>
            </div>
        </div>
    </div>

    <div id="pantalla-auth" class="relative max-w-md mx-auto bg-white dark:bg-slate-800 p-6 md:p-8 rounded-2xl shadow-md border dark:border-slate-700 mt-16 space-y-6">
        <div class="absolute top-4 right-4 z-10">
            <button onclick="conmutarModoOscuro()" type="button" class="cursor-pointer p-2.5 bg-white dark:bg-slate-800 border dark:border-slate-700 rounded-xl shadow-sm text-gray-600 dark:text-gray-300 font-bold text-xs flex items-center space-x-2 transition-all">
                <span class="dark:hidden">🌙 Modo Oscuro</span>
                <span class="hidden dark:block">☀️ Modo Claro</span>
            </button>
        </div>

        <div class="text-center">
            <h2 class="text-2xl font-bold text-slate-900 dark:text-white">📊 InventarioPro</h2>
            <p id="auth-subtitulo" class="text-gray-500 dark:text-gray-400 text-sm mt-1">Sistema Integrado de Control Universitario</p>
        </div>

        <div id="form-login" class="space-y-4">
            <div>
                <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Usuario</label>
                <input id="login-user" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-slate-900 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
            </div>
            <div>
                <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Contraseña</label>
                <input id="login-pass" type="password" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-slate-900 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
            </div>
            <button onclick="procesarLogin()" type="button" class="w-full bg-slate-900 hover:bg-slate-800 dark:bg-blue-600 dark:hover:bg-blue-700 text-white font-bold p-3 rounded-xl transition text-sm shadow-sm">Ingresar al Sistema</button>
            
            <div class="text-center pt-2 border-t dark:border-slate-700 text-xs text-gray-500 dark:text-gray-400">
                ¿No tienes cuenta? <button onclick="conmutarAuth(true)" type="button" class="text-blue-600 dark:text-blue-400 hover:underline font-bold">Crear Perfil</button>
            </div>
        </div>

        <div id="form-registro" class="space-y-4 hidden">
            <div>
                <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Nombre Completo</label>
                <input id="reg-nombre" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
            </div>
            <div class="grid grid-cols-3 gap-3">
                <div class="col-span-1">
                    <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Edad</label>
                    <input id="reg-edad" type="number" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
                </div>
                <div class="col-span-2">
                    <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Nombre de Usuario (Login)</label>
                    <input id="reg-user" type="text" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
                </div>
            </div>
            <div class="grid grid-cols-1 gap-3">
                <div>
                    <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Número de Teléfono</label>
                    <input id="reg-telefono" type="tel" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
                </div>
            </div>
            <div>
                <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Correo Electrónico</label>
                <input id="reg-correo" type="email" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
            </div>
            <div>
                <label class="text-xs font-bold text-gray-600 dark:text-gray-400 block mb-1">Contraseña de Acceso</label>
                <input id="reg-pass" type="password" class="w-full border dark:border-slate-700 p-2.5 rounded-xl text-sm focus:ring-2 focus:ring-blue-500 focus:outline-none bg-gray-50 dark:bg-slate-900 dark:text-white">
            </div>
            <button onclick="procesarRegistro()" type="button" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold p-3 rounded-xl transition text-sm shadow-sm">Registrar Perfil</button>
            
            <div class="text-center pt-2 border-t dark:border-slate-700 text-xs text-gray-500 dark:text-gray-400">
                ¿Ya tienes perfil? <button onclick="conmutarAuth(false)" type="button" class="text-slate-900 dark:text-white hover:underline font-bold">Iniciar Sesión</button>
            </div>
        </div>
    </div>

    <div id="panel-sistema" class="max-w-6xl mx-auto space-y-6 md:space-y-10 hidden">
        
        <header class="bg-slate-900 dark:bg-slate-950 text-white p-4 rounded-2xl shadow-md flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center space-x-3 w-full sm:w-auto justify-center sm:justify-start">
                <span class="w-3 h-3 bg-emerald-400 rounded-full animate-pulse"></span>
                <p class="text-xs tracking-wider text-slate-400 font-bold uppercase">InventarioPro v2.7</p>
            </div>
            
            <div class="flex flex-wrap items-center justify-center sm:justify-end gap-2 md:gap-4 w-full sm:w-auto">
                <button onclick="conmutarModoOscuro()" type="button" class="cursor-pointer p-2 bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-xl text-xs font-bold transition">
                    <span class="dark:hidden">🌙</span>
                    <span class="hidden dark:block">☀️</span>
                </button>

                <div onclick="abrirModalPerfil()" id="chip-mi-perfil" class="bg-slate-800 hover:bg-slate-700 cursor-pointer border border-slate-700 px-3 py-1.5 rounded-xl flex items-center space-x-2 md:space-x-3 text-left max-w-full sm:max-w-none transition-all">
                    <div id="mi-avatar" class="w-8 h-8 bg-emerald-400 text-slate-950 font-black rounded-lg flex items-center justify-center text-xs uppercase shrink-0">
                        --
                    </div>
                    <div class="truncate">
                        <p id="mi-nombre" class="text-xs font-bold text-white truncate max-w-[120px] md:max-w-[150px]">Cargando...</p>
                        <p id="mi-detalles" class="text-[10px] text-gray-400 font-medium"></p>
                    </div>
                </div>
                <button onclick="cerrarSesion()" type="button" class="bg-red-500/20 hover:bg-red-500 text-red-400 hover:text-white text-xs px-3 py-2 rounded-xl font-bold transition border border-red-500/30 whitespace-nowrap">Salir</button>
            </div>
        </header>

        <section id="presentacion" class="space-y-6">
            <div class="bg-gradient-to-r from-slate-800 to-slate-950 text-white p-6 md:p-8 rounded-2xl shadow-sm">
                <h1 class="text-2xl md:text-3xl font-bold tracking-wide">Panel de Control General</h1>
                <p class="text-slate-400 text-sm mt-2 max-w-2xl">Plataforma universitaria para la administración de catálogos locales y jerarquías dinámicas de acceso.</p>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
                <div class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border border-gray-100 dark:border-slate-700">
                    <p class="text-gray-400 dark:text-gray-400 text-xs font-bold tracking-wider">PRODUCTOS EN CATÁLOGO</p>
                    <p id="meta-totales" class="text-3xl font-bold text-slate-900 dark:text-white mt-1">0</p>
                </div>
                <div class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border border-gray-100 dark:border-slate-700">
                    <p class="text-gray-400 dark:text-gray-400 text-xs font-bold tracking-wider">CUENTAS TOTALES</p>
                    <p id="meta-equipo" class="text-3xl font-bold text-blue-600 dark:text-blue-400 mt-1">0</p>
                </div>
                <div class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border border-gray-100 dark:border-slate-700 col-span-1 sm:col-span-2 md:col-span-1">
                    <p class="text-gray-400 dark:text-gray-400 text-xs font-bold tracking-wider">SISTEMA CORE</p>
                    <p class="text-sm font-bold text-emerald-600 dark:text-emerald-400 mt-3 bg-emerald-50 dark:bg-emerald-950/30 inline-block px-2.5 py-0.5 rounded">UML Jinotega - 2026</p>
                </div>
            </div>
        </section>

        <section id="panel-admin-usuarios" class="space-y-4 hidden">
            <div class="border-b dark:border-slate-700 pb-2">
                <h2 class="text-xl font-bold text-amber-600 dark:text-amber-500 flex items-center gap-2">🛡️ Panel del Admin: Logins y Permisos de Usuarios</h2>
                <p class="text-xs text-gray-400 dark:text-gray-400 mt-0.5">Control y vista detallada de credenciales. Los admins principales pueden modificar permisos directamente.</p>
            </div>
            <div class="bg-white dark:bg-slate-800 rounded-2xl shadow-sm border dark:border-slate-700 overflow-hidden">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-sm min-w-[800px]">
                        <thead class="bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-gray-300 font-bold text-xs uppercase tracking-wider">
                            <tr>
                                <th class="p-4">Nombre</th>
                                <th class="p-4">Usuario (Login)</th>
                                <th class="p-4">Teléfono</th>
                                <th class="p-4">Edad</th>
                                <th class="p-4">Correo Electrónico</th>
                                <th class="p-4">Rol Asignado</th>
                                <th class="p-4 text-center">Acciones</th>
                            </tr>
                        </thead>
                        <tbody id="tabla-usuarios-registrados" class="divide-y dark:divide-slate-700 text-gray-600 dark:text-gray-300"></tbody>
                    </table>
                </div>
            </div>
        </section>

        <section id="modulo-productos" class="space-y-6">
            <div class="border-b dark:border-slate-700 pb-2">
                <h2 class="text-xl font-bold text-slate-800 dark:text-white">📦 Gestión de Inventario (Existencias)</h2>
            </div>

            <div id="zona-formulario-producto" class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border dark:border-slate-700 space-y-4 hidden">
                <h3 id="titulo-form-producto" class="text-sm font-bold text-slate-700 dark:text-gray-300">Registrar un nuevo artículo</h3>
                <input type="hidden" id="prod-id-edicion" value="">
                
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4">
                    <input id="prod-nombre" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-emerald-400">
                    <input id="prod-stock" type="number" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-emerald-400">
                    <input id="prod-precio" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-emerald-400">
                    <select id="prod-medida" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-emerald-400">
                        <option value="Unidades">Unidades</option>
                        <option value="Yardas">Yardas</option>
                        <option value="Metros">Metros</option>
                        <option value="Litros">Litros</option>
                        <option value="Kilogramos">Kilogramos</option>
                    </select>
                </div>
                <div class="grid grid-cols-1 gap-4">
                    <input id="prod-imagen" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-emerald-400">
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-600 dark:text-gray-400 mb-1">Subir imagen desde tu dispositivo:</label>
                    <input id="prod-imagen-file" type="file" accept="image/*" class="block w-full text-sm text-gray-500 dark:text-gray-300 file:mr-4 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-sm file:font-bold file:bg-emerald-50 dark:file:bg-emerald-900 file:text-emerald-600 dark:file:text-emerald-300 hover:file:bg-emerald-100 dark:hover:file:bg-emerald-800 cursor-pointer transition">
                </div>
                <div class="flex gap-2">
                    <button onclick="guardarProducto()" type="button" class="bg-emerald-500 hover:bg-emerald-600 text-white font-bold text-xs px-5 py-2.5 rounded-xl transition shadow-sm w-full sm:w-auto">Guardar en Catálogo</button>
                    <button id="btn-cancelar-edicion" onclick="limpiarFormularioProducto()" type="button" class="bg-gray-300 dark:bg-slate-700 text-gray-700 dark:text-gray-200 font-bold text-xs px-5 py-2.5 rounded-xl transition shadow-sm hidden">Cancelar</button>
                </div>
            </div>

            <div id="contenedor-productos" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6"></div>
        </section>

        <section id="modulo-productos-comprados" class="space-y-6">
            <div class="border-b dark:border-slate-700 pb-2">
                <h2 class="text-xl font-bold text-blue-600 dark:text-blue-400">🛒 Historial de Productos Comprados</h2>
                <p class="text-xs text-gray-400 dark:text-gray-400 mt-0.5">Registro de adquisiciones y pedidos con gestión multimedia integrada.</p>
            </div>

            <div id="zona-formulario-compra" class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border dark:border-slate-700 space-y-4 hidden">
                <h3 class="text-sm font-bold text-slate-700 dark:text-gray-300">Registrar Nueva Compra / Entrada</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-5 gap-4">
                    <input id="compra-nombre" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500 col-span-1 md:col-span-2">
                    <input id="compra-cantidad" type="number" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <select id="compra-medida" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                        <option value="Unidades">Unidades</option>
                        <option value="Yardas">Yardas</option>
                        <option value="Metros">Metros</option>
                        <option value="Litros">Litros</option>
                        <option value="Kilogramos">Kilogramos</option>
                    </select>
                    <input id="compra-costo" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                </div>
                <div class="grid grid-cols-1 gap-2">
                    <input id="compra-imagen" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <div>
                        <label class="block text-xs font-bold text-gray-500 dark:text-gray-400 mb-1">Subir Foto de la Galería/Dispositivo:</label>
                        <input id="compra-imagen-file" type="file" accept="image/*" class="block w-full text-xs text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-blue-50 dark:file:bg-slate-700 file:text-blue-600 hover:file:bg-blue-100 cursor-pointer">
                    </div>
                </div>
                <button onclick="guardarCompra()" type="button" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-5 py-2.5 rounded-xl transition shadow-sm w-full sm:w-auto">Añadir Registro de Compra</button>
            </div>

            <div id="contenedor-productos-comprados" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6"></div>
        </section>

        <section id="modulo-usuarios" class="space-y-6">
            <div class="border-b dark:border-slate-700 pb-2">
                <h2 class="text-xl font-bold text-slate-800 dark:text-white">👥 Administradores de la Plataforma</h2>
                <p class="text-xs text-gray-400 dark:text-gray-400 mt-0.5">Directorio público con las identidades de los administradores encargados del soporte técnico.</p>
            </div>

            <div id="zona-formulario-usuario" class="bg-white dark:bg-slate-800 p-6 rounded-2xl shadow-sm border dark:border-slate-700 space-y-4 hidden">
                <h3 class="text-sm font-bold text-slate-700 dark:text-gray-300">Asignar y forzar alta de desarrolladores</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4">
                    <input id="dev-nombre" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <input id="dev-user" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <input id="dev-pass" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <select id="dev-rol" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                        <option value="admin">Administrador (Gestión)</option>
                        <option value="colaborador">Colaborador (Normal)</option>
                    </select>
                    <input id="dev-git" type="text" class="border dark:border-slate-700 p-2.5 rounded-xl text-sm bg-gray-50 dark:bg-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500 md:col-span-4">
                </div>
                <button onclick="registrarMiembroEquipo()" type="button" class="bg-blue-600 hover:bg-blue-700 text-white font-bold text-xs px-5 py-2.5 rounded-xl transition shadow-sm w-full sm:w-auto">Inscribir Directivo</button>
            </div>

            <div id="contenedor-equipo" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6"></div>
        </section>
    </div>

    <footer class="text-gray-400 dark:text-gray-500 text-center py-8 text-xs mt-12 border-t dark:border-slate-700 max-w-6xl mx-auto">
        © 2026 Proyectos de Ingeniería en Sistemas - UML Jinotega. Todos los derechos reservados.
    </footer>

    <script>
        function inicializarModoOscuro() {
            const temaGuardado = localStorage.getItem('uni_tema_modo');
            if (temaGuardado === 'dark' || (!temaGuardado && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        }

        function conmutarModoOscuro() {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                localStorage.setItem('uni_tema_modo', 'light');
            } else {
                document.documentElement.classList.add('dark');
                localStorage.setItem('uni_tema_modo', 'dark');
            }
        }

        function obtenerUsuarios() {
            const db = localStorage.getItem('uni_usuarios');
            if (!db) {
                const cuentasDemo = [
                    { usuario: "rene", clave: "admin123", nombre: "René Tórrez", rol: "principal", github: "https://github.com", edad: 21, correo: "rene@uml.edu.ni", telefono: "+505 8888-8888" },
                    { usuario: "maria_admin", clave: "maria123", nombre: "Dra. María Gutiérrez", rol: "admin", github: "https://github.com", edad: 34, correo: "maria.admin@uml.edu.ni", telefono: "+505 7777-7777" },
                    { usuario: "juan_colab", clave: "juan123", nombre: "Juan López", rol: "colaborador", github: "https://github.com", edad: 19, correo: "juan.lopez@gmail.com", telefono: "+505 5555-5555" }
                ];
                localStorage.setItem('uni_usuarios', JSON.stringify(cuentasDemo));
                return cuentasDemo;
            }
            return JSON.parse(db);
        }

        function obtenerProductos() {
            const db = localStorage.getItem('uni_inventario');
            if (!db) {
                const productosBase = [
                    { id: 1, nombre: "Módulos de Conectividad", stock: 35, medida: "Unidades", precio: "C$ 420.00", imagen: "" },
                    { id: 2, nombre: "Cable de Red de Cobre", stock: 120, medida: "Yardas", precio: "C$ 45.00", imagen: "" }
                ];
                localStorage.setItem('uni_inventario', JSON.stringify(productosBase));
                return productosBase;
            }
            return JSON.parse(db);
        }

        function obtenerCompras() {
            const db = localStorage.getItem('uni_compras');
            if (!db) {
                const comprasBase = [
                    { id: 101, nombre: "Lote de Canaletas PVC", stock: 80, medida: "Metros", precio: "C$ 2,400.00", imagen: "" },
                    { id: 102, nombre: "Pintura aislante térmica", stock: 10, medida: "Litros", precio: "C$ 5,800.00", imagen: "" }
                ];
                localStorage.setItem('uni_compras', JSON.stringify(comprasBase));
                return comprasBase;
            }
            return JSON.parse(db);
        }

        function conmutarAuth(mostrarRegistro) {
            const fLogin = document.getElementById('form-login');
            const fRegistro = document.getElementById('form-registro');
            const subtitulo = document.getElementById('auth-subtitulo');

            if (mostrarRegistro) {
                fLogin.classList.add('hidden');
                fRegistro.classList.remove('hidden');
                subtitulo.innerText = "Crea un nuevo perfil de acceso";
            } else {
                fLogin.classList.remove('hidden');
                fRegistro.classList.add('hidden');
                subtitulo.innerText = "Sistema Integrado de Control Universitario";
            }
        }

        function procesarRegistro() {
            const nombre = document.getElementById('reg-nombre').value.trim();
            const edad = document.getElementById('reg-edad').value;
            const telefono = document.getElementById('reg-telefono').value.trim();
            let usuario = document.getElementById('reg-user').value.trim().toLowerCase();
            const correo = document.getElementById('reg-correo').value.trim();
            const clave = document.getElementById('reg-pass').value.trim();

            if (!nombre || !edad || !usuario || !clave || !correo || !telefono) {
                return alert("❌ Por favor completa todos los campos.");
            }

            const usuarios = obtenerUsuarios();
            if (usuarios.some(u => u.usuario === usuario)) {
                const sufijoSg = Math.floor(10 + Math.random() * 90);
                usuario = `${usuario}${sufijoSg}`;
                alert(`⚠️ El nombre de usuario ya estaba en uso. Se te asignó automáticamente: "${usuario}"`);
            }

            usuarios.push({ usuario, clave, nombre, rol: "colaborador", github: "https://github.com", edad: parseInt(edad), correo, telefono });
            localStorage.setItem('uni_usuarios', JSON.stringify(usuarios));
            alert(`✅ ¡Perfil creado con éxito!\nInicia sesión con tu usuario: "${usuario}"`);
            
            document.getElementById('reg-nombre').value = '';
            document.getElementById('reg-edad').value = '';
            document.getElementById('reg-telefono').value = '';
            document.getElementById('reg-user').value = '';
            document.getElementById('reg-correo').value = '';
            document.getElementById('reg-pass').value = '';
            conmutarAuth(false);
        }

        function procesarLogin() {
            const userIn = document.getElementById('login-user').value.trim().toLowerCase();
            const passIn = document.getElementById('login-pass').value;
            const usuarios = obtenerUsuarios();
            const cuenta = usuarios.find(u => u.usuario === userIn && u.clave === passIn);

            if (cuenta) {
                localStorage.setItem('uni_sesion_activa', JSON.stringify(cuenta));
                document.getElementById('login-user').value = '';
                document.getElementById('login-pass').value = '';
                verificarEstado();
            } else {
                alert("❌ Credenciales incorrectas.");
            }
        }

        function cerrarSesion() {
            localStorage.removeItem('uni_sesion_activa');
            verificarEstado();
        }

        /* --- VENTANA MODAL: EDITAR PERFIL PROPIO --- */
        function abrirModalPerfil() {
            const sesion = JSON.parse(localStorage.getItem('uni_sesion_activa'));
            if (!sesion) return;

            document.getElementById('mp-input-nombre').value = sesion.nombre;
            document.getElementById('mp-input-edad').value = sesion.edad || '';
            document.getElementById('mp-input-telefono').value = sesion.telefono || '';
            document.getElementById('mp-input-correo').value = sesion.correo || '';
            document.getElementById('mp-input-pass').value = sesion.clave;

            document.getElementById('modal-perfil-usuario').classList.remove('hidden');
        }

        function cerrarModalPerfil() {
            document.getElementById('modal-perfil-usuario').classList.add('hidden');
        }

        function guardarCambiosPerfil() {
            const sesion = JSON.parse(localStorage.getItem('uni_sesion_activa'));
            if (!sesion) return;

            const nuevoNombre = document.getElementById('mp-input-nombre').value.trim();
            const nuevaEdad = document.getElementById('mp-input-edad').value;
            const nuevoTelefono = document.getElementById('mp-input-telefono').value.trim();
            const nuevoCorreo = document.getElementById('mp-input-correo').value.trim();
            const nuevaClave = document.getElementById('mp-input-pass').value.trim();

            if (!nuevoNombre || !nuevaEdad || !nuevoTelefono || !nuevoCorreo || !nuevaClave) {
                return alert("❌ No puedes dejar campos vacíos en tu perfil.");
            }

            let usuarios = obtenerUsuarios();
            usuarios = usuarios.map(u => {
                if (u.usuario === sesion.usuario) {
                    const usuarioActualizado = { 
                        ...u, 
                        nombre: nuevoNombre, 
                        edad: parseInt(nuevaEdad), 
                        telefono: nuevoTelefono, 
                        correo: nuevoCorreo, 
                        clave: nuevaClave 
                    };
                    // Actualizar sesión activa local
                    localStorage.setItem('uni_sesion_activa', JSON.stringify(usuarioActualizado));
                    return usuarioActualizado;
                }
                return u;
            });

            localStorage.setItem('uni_usuarios', JSON.stringify(usuarios));
            cerrarModalPerfil();
            renderizarTodo();
            alert("✅ Perfil modificado de manera exitosa.");
        }

        function guardarProducto() {
            const idEdicion = document.getElementById('prod-id-edicion').value;
            const nombre = document.getElementById('prod-nombre').value.trim();
            const stock = document.getElementById('prod-stock').value;
            const precioRaw = document.getElementById('prod-precio').value.trim();
            const medida = document.getElementById('prod-medida').value;
            const urlImagen = document.getElementById('prod-imagen').value.trim();
            const inputFile = document.getElementById('prod-imagen-file');

            if (!nombre || !stock || !precioRaw) return alert("Completa los datos esenciales del artículo.");
            const precio = precioRaw.startsWith("C$") ? precioRaw : `C$ ${precioRaw}`;

            const finalizarGuardado = (imagenFinal) => {
                let productos = obtenerProductos();

                if (idEdicion) {
                    productos = productos.map(p => {
                        if (p.id == idEdicion) {
                            return { ...p, nombre, stock: parseInt(stock), precio, medida, imagen: imagenFinal };
                        }
                        return p;
                    });
                    alert("✅ Producto modificado exitosamente.");
                } else {
                    productos.push({ id: Date.now(), nombre, stock: parseInt(stock), precio, medida, imagen: imagenFinal });
                    alert("✅ Producto añadido al catálogo.");
                }

                localStorage.setItem('uni_inventario', JSON.stringify(productos));
                limpiarFormularioProducto();
                renderizarTodo();
            };

            if (inputFile.files && inputFile.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    finalizarGuardado(e.target.result);
                };
                reader.readAsDataURL(inputFile.files[0]);
            } else {
                finalizarGuardado(urlImagen);
            }
        }

        function guardarCompra() {
            const nombre = document.getElementById('compra-nombre').value.trim();
            const cantidad = document.getElementById('compra-cantidad').value;
            const medida = document.getElementById('compra-medida').value;
            const costo = document.getElementById('compra-costo').value.trim();
            const urlImg = document.getElementById('compra-imagen').value.trim();
            const inputFile = document.getElementById('compra-imagen-file');

            if(!nombre || !cantidad || !costo) return alert("Llene los datos mínimos del registro de compra.");

            const finalizarCompra = (imagenFinal) => {
                const compras = obtenerCompras();
                compras.push({
                    id: Date.now(),
                    nombre,
                    stock: parseInt(cantidad),
                    medida,
                    precio: costo.startsWith("C$") ? costo : `C$ ${costo}`,
                    imagen: imagenFinal
                });

                localStorage.setItem('uni_compras', JSON.stringify(compras));
                document.getElementById('compra-nombre').value = '';
                document.getElementById('compra-cantidad').value = '';
                document.getElementById('compra-costo').value = '';
                document.getElementById('compra-imagen').value = '';
                document.getElementById('compra-imagen-file').value = '';
                renderizarTodo();
                alert("🛒 Entrada de compra registrada multimedia.");
            };

            if(inputFile.files && inputFile.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    finalizarCompra(e.target.result);
                };
                reader.readAsDataURL(inputFile.files[0]);
            } else {
                finalizarCompra(urlImg);
            }
        }

        function abrirModalMedidas(id, origen) {
            const sesion = JSON.parse(localStorage.getItem('uni_sesion_activa'));
            const esAdmin = (sesion && (sesion.rol === 'admin' || sesion.rol === 'principal'));
            
            let lista = origen === 'inventario' ? obtenerProductos() : obtenerCompras();
            let item = lista.find(p => p.id == id);
            if(!item) return;

            document.getElementById('modal-item-id').value = item.id;
            document.getElementById('modal-origen-datos').value = origen;
            document.getElementById('modal-tag-tipo').innerText = origen === 'inventario' ? "Existencia General" : "Historial de Compra";
            
            document.getElementById('modal-input-nombre').value = item.nombre;
            document.getElementById('modal-input-cantidad').value = item.stock;
            document.getElementById('modal-input-medida').value = item.medida || "Unidades";
            document.getElementById('modal-input-precio').value = item.precio;
            document.getElementById('modal-input-img-url').value = (item.imagen && !item.imagen.startsWith('data:')) ? item.imagen : '';
            document.getElementById('modal-input-img-file').value = '';

            const inputs = ['modal-input-nombre', 'modal-input-cantidad', 'modal-input-medida', 'modal-input-precio'];
            if(esAdmin) {
                inputs.forEach(idInput => document.getElementById(idInput).removeAttribute('disabled'));
                document.getElementById('modal-seccion-foto').classList.remove('hidden');
                document.getElementById('modal-btn-guardar').classList.remove('hidden');
            } else {
                inputs.forEach(idInput => document.getElementById(idInput).setAttribute('disabled', 'true'));
                document.getElementById('modal-seccion-foto').classList.add('hidden');
                document.getElementById('modal-btn-guardar').classList.add('hidden');
            }

            document.getElementById('modal-medidas').classList.remove('hidden');
        }

        function cerrarModalMedidas() {
            document.getElementById('modal-medidas').classList.add('hidden');
        }

        function guardarMedidasModal() {
            const id = document.getElementById('modal-item-id').value;
            const origen = document.getElementById('modal-origen-datos').value;
            
            const nuevoNombre = document.getElementById('modal-input-nombre').value.trim();
            const nuevaCantidad = document.getElementById('modal-input-cantidad').value;
            const nuevaMedida = document.getElementById('modal-input-medida').value;
            const nuevoPrecioRaw = document.getElementById('modal-input-precio').value.trim();
            const nuevaUrlImg = document.getElementById('modal-input-img-url').value.trim();
            const inputFile = document.getElementById('modal-input-img-file');

            if(!nuevoNombre || !nuevaCantidad || !nuevoPrecioRaw) return alert("Por favor, rellene todos los campos.");
            const nuevoPrecio = nuevoPrecioRaw.startsWith("C$") ? nuevoPrecioRaw : `C$ ${nuevoPrecioRaw}`;

            const procesarGuardadoFinal = (imagenAInsertar) => {
                if(origen === 'inventario') {
                    let productos = obtenerProductos();
                    productos = productos.map(p => {
                        if(p.id == id) {
                            return { ...p, nombre: nuevoNombre, stock: parseInt(nuevaCantidad), medida: nuevaMedida, precio: nuevoPrecio, imagen: imagenAInsertar || p.imagen };
                        }
                        return p;
                    });
                    localStorage.setItem('uni_inventario', JSON.stringify(productos));
                } else {
                    let compras = obtenerCompras();
                    compras = compras.map(c => {
                        if(c.id == id) {
                            return { ...c, nombre: nuevoNombre, stock: parseInt(nuevaCantidad), medida: nuevaMedida, precio: nuevoPrecio, imagen: imagenAInsertar || c.imagen };
                        }
                        return c;
                    });
                    localStorage.setItem('uni_compras', JSON.stringify(compras));
                }

                cerrarModalMedidas();
                renderizarTodo();
                alert("💾 Cambios aplicados con éxito.");
            };

            if(inputFile.files && inputFile.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) { procesarGuardadoFinal(e.target.result); };
                reader.readAsDataURL(inputFile.files[0]);
            } else if(nuevaUrlImg) {
                procesarGuardadoFinal(nuevaUrlImg);
            } else {
                procesarGuardadoFinal(null);
            }
        }

        function prepararEdicion(id) {
            const productos = obtenerProductos();
            const prod = productos.find(p => p.id == id);
            if (!prod) return;

            document.getElementById('prod-id-edicion').value = prod.id;
            document.getElementById('prod-nombre').value = prod.nombre;
            document.getElementById('prod-stock').value = prod.stock;
            document.getElementById('prod-precio').value = prod.precio;
            document.getElementById('prod-medida').value = prod.medida || "Unidades";
            document.getElementById('prod-imagen').value = prod.imagen || '';
            document.getElementById('prod-imagen-file').value = '';

            document.getElementById('titulo-form-producto').innerText = "✏️ Editando Artículo Seleccionado";
            document.getElementById('btn-cancelar-edicion').classList.remove('hidden');
            document.getElementById('zona-formulario-producto').scrollIntoView({ behavior: 'smooth' });
        }

        function limpiarFormularioProducto() {
            document.getElementById('prod-id-edicion').value = '';
            document.getElementById('prod-nombre').value = '';
            document.getElementById('prod-stock').value = '';
            document.getElementById('prod-precio').value = '';
            document.getElementById('prod-imagen').value = '';
            document.getElementById('prod-imagen-file').value = '';
            document.getElementById('titulo-form-producto').innerText = "Registrar un nuevo artículo";
            document.getElementById('btn-cancelar-edicion').classList.add('hidden');
        }

        function eliminarProducto(id) {
            if(!confirm("¿Estás seguro de eliminar este producto?")) return;
            let productos = obtenerProductos();
            productos = productos.filter(p => p.id !== id);
            localStorage.setItem('uni_inventario', JSON.stringify(productos));
            renderizarTodo();
        }

        function eliminarCompra(id) {
            if(!confirm("¿Eliminar este registro de compra permanente?")) return;
            let compras = obtenerCompras();
            compras = compras.filter(c => c.id !== id);
            localStorage.setItem('uni_compras', JSON.stringify(compras));
            renderizarTodo();
        }

        function cambiarRolUsuario(usuarioId) {
            let usuarios = obtenerUsuarios();
            const sesionActiva = JSON.parse(localStorage.getItem('uni_sesion_activa'));

            if (usuarioId === 'rene') return alert("❌ El rol de la cuenta raíz es inmutable.");

            usuarios = usuarios.map(u => {
                if (u.usuario === usuarioId) {
                    const nuevoRol = u.rol === 'admin' ? 'colaborador' : 'admin';
                    alert(`💼 Permisos actualizados para "${u.nombre}". Rol: ${nuevoRol.toUpperCase()}`);
                    if(sesionActiva && sesionActiva.usuario === u.usuario){
                        localStorage.setItem('uni_sesion_activa', JSON.stringify({ ...u, rol: nuevoRol }));
                    }
                    return { ...u, rol: nuevoRol };
                }
                return u;
            });

            localStorage.setItem('uni_usuarios', JSON.stringify(usuarios));
            renderizarTodo();
            if (sesionActiva && sesionActiva.usuario === usuarioId) verificarEstado();
        }

        function registrarMiembroEquipo() {
            const nombre = document.getElementById('dev-nombre').value.trim();
            const usuario = document.getElementById('dev-user').value.trim().toLowerCase();
            const clave = document.getElementById('dev-pass').value.trim();
            const github = document.getElementById('dev-git').value.trim() || "https://github.com";
            const rol = document.getElementById('dev-rol').value;

            if (!nombre || !usuario || !clave) return alert("Rellena los campos mínimos.");

            const usuarios = obtenerUsuarios();
            if (usuarios.some(u => u.usuario === usuario)) return alert("El usuario ya existe.");

            usuarios.push({ usuario, clave, nombre, rol, github, edad: 20, correo: "soporte@uml.edu.ni", telefono: "+505 0000-0000" });
            localStorage.setItem('uni_usuarios', JSON.stringify(usuarios));

            document.getElementById('dev-nombre').value = '';
            document.getElementById('dev-user').value = '';
            document.getElementById('dev-pass').value = '';
            document.getElementById('dev-git').value = '';
            renderizarTodo();
        }

        function renderizarTodo() {
            const sesion = JSON.parse(localStorage.getItem('uni_sesion_activa'));
            if (!sesion) return;

            const usuarios = obtenerUsuarios();
            const esAdminOPorEncima = (sesion.rol === 'principal' || sesion.rol === 'admin');

            document.getElementById('mi-avatar').innerText = sesion.nombre.charAt(0).toUpperCase();
            document.getElementById('mi-nombre').innerText = sesion.nombre;
            
            let textoRol = "Colaborador";
            if(sesion.rol === 'principal') textoRol = "Líder Técnico";
            if(sesion.rol === 'admin') textoRol = "Admin";
            document.getElementById('mi-detalles').innerText = `${sesion.edad || '20'} años | ${textoRol}`;

            const imgDefecto = 'https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?w=500&auto=format&fit=crop&q=60';

            // EXISTENCIAS
            const productos = obtenerProductos();
            document.getElementById('meta-totales').innerText = productos.length;
            const containerProd = document.getElementById('contenedor-productos');
            containerProd.innerHTML = '';

            productos.forEach(p => {
                const urlImagen = p.imagen ? p.imagen : imgDefecto;
                const controlBotonAdmin = esAdminOPorEncima 
                    ? `<div class="grid grid-cols-2 gap-2 mt-3">
                        <button onclick="prepararEdicion(${p.id})" type="button" class="bg-blue-50 hover:bg-blue-100 text-blue-600 dark:bg-blue-950/30 dark:text-blue-400 text-xs font-bold py-2 rounded-xl transition border dark:border-blue-900/50">Rápido</button>
                        <button onclick="eliminarProducto(${p.id})" type="button" class="bg-red-50 hover:bg-red-100 text-red-600 dark:bg-red-950/20 dark:text-red-400 text-xs font-bold py-2 rounded-xl transition border dark:border-red-900/50">Eliminar</button>
                       </div>` : '';
                
                containerProd.innerHTML += `
                    <div class="bg-white dark:bg-slate-800 rounded-2xl shadow-sm border dark:border-slate-700 overflow-hidden flex flex-col justify-between transition-all hover:shadow-md">
                        <div onclick="abrirModalMedidas(${p.id}, 'inventario')" class="w-full h-40 bg-gray-100 dark:bg-slate-900 overflow-hidden cursor-pointer group relative">
                            <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 flex items-center justify-center text-white font-bold text-xs transition-opacity">👁️ Ajustar Propiedades</div>
                            <img src="${urlImagen}" alt="${p.nombre}" class="w-full h-full object-cover">
                        </div>
                        <div class="p-5 flex-1 flex flex-col justify-between space-y-4">
                            <div onclick="abrirModalMedidas(${p.id}, 'inventario')" class="space-y-1 cursor-pointer">
                                <h3 class="font-bold text-slate-900 dark:text-white text-base leading-snug hover:text-emerald-500">${p.nombre}</h3>
                                <p class="text-gray-400 text-xs font-semibold">Existencias: <span class="text-emerald-500 font-bold">${p.stock} ${p.medida || 'Unidades'}</span></p>
                            </div>
                            <div>
                                <p class="text-emerald-600 dark:text-emerald-400 font-extrabold text-lg">${p.precio}</p>
                                ${controlBotonAdmin}
                            </div>
                        </div>
                    </div>`;
            });

            // COMPRAS
            const compras = obtenerCompras();
            const containerCompras = document.getElementById('contenedor-productos-comprados');
            containerCompras.innerHTML = '';

            compras.forEach(c => {
                const urlImagenCompra = c.imagen ? c.imagen : imgDefecto;
                const btnEliminarC = esAdminOPorEncima ? `<button onclick="eliminarCompra(${c.id})" type="button" class="mt-3 w-full bg-red-50/50 dark:bg-red-950/20 text-red-500 font-bold text-xs py-2 rounded-xl border border-red-200 dark:border-red-900/50">Eliminar Factura</button>` : '';

                containerCompras.innerHTML += `
                    <div class="bg-white dark:bg-slate-800 rounded-2xl border dark:border-slate-700 shadow-sm overflow-hidden flex flex-col justify-between hover:shadow-md transition-all">
                        <div onclick="abrirModalMedidas(${c.id}, 'compras')" class="w-full h-36 bg-gray-100 dark:bg-slate-900 overflow-hidden cursor-pointer group relative">
                            <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 flex items-center justify-center text-white font-bold text-xs transition-opacity">👁️ Ajustar Compra</div>
                            <img src="${urlImagenCompra}" alt="${c.nombre}" class="w-full h-full object-cover">
                        </div>
                        <div class="p-5 flex-1 flex flex-col justify-between">
                            <div onclick="abrirModalMedidas(${c.id}, 'compras')" class="space-y-3 cursor-pointer">
                                <div class="flex justify-between items-start">
                                    <span class="bg-blue-50 dark:bg-blue-950/50 text-blue-600 dark:text-blue-400 text-[10px] uppercase font-bold px-2 py-0.5 rounded-lg">Entrada Facturada</span>
                                    <span class="text-gray-400 text-[11px]">Ref #${String(c.id).slice(-4)}</span>
                                </div>
                                <div>
                                    <h4 class="font-bold text-slate-900 dark:text-white hover:text-blue-500 text-base leading-snug">${c.nombre}</h4>
                                    <p class="text-xs text-gray-400 mt-1">Volumen: <span class="text-blue-500 font-bold">${c.stock} ${c.medida || 'Unidades'}</span></p>
                                </div>
                            </div>
                            <div>
                                <p class="text-blue-600 dark:text-blue-400 font-black text-lg mt-3">${c.precio}</p>
                                ${btnEliminarC}
                            </div>
                        </div>
                    </div>`;
            });

            // DIRECTIVOS / EQUIPO
            document.getElementById('meta-equipo').innerText = usuarios.length;
            const containerEquipo = document.getElementById('contenedor-equipo');
            containerEquipo.innerHTML = '';

            usuarios.filter(u => u.rol === 'principal' || u.rol === 'admin').forEach(u => {
                const esLider = u.usuario === 'rene' || u.rol === 'principal';
                containerEquipo.innerHTML += `
                    <div class="bg-white dark:bg-slate-800 p-5 rounded-2xl text-center space-y-4 flex flex-col justify-between border-2 ${esLider ? 'border-emerald-400' : 'border-blue-400 dark:border-blue-500'}">
                        <div class="space-y-3">
                            <div class="w-12 h-12 bg-slate-900 dark:bg-slate-950 text-white rounded-full mx-auto flex items-center justify-center font-bold text-sm shadow-inner">${u.nombre.charAt(0).toUpperCase()}</div>
                            <div>
                                <h3 class="font-bold text-slate-900 dark:text-white text-base leading-tight">${u.nombre}</h3>
                                <p class="text-slate-400 text-[11px] mt-0.5">Tel: ${u.telefono || 'No registrado'}</p>
                                <p class="text-gray-400 text-[11px] truncate">${u.correo}</p>
                            </div>
                        </div>
                        <a href="${u.github}" target="_blank" class="block w-full bg-slate-100 dark:bg-slate-900 text-slate-800 dark:text-gray-200 font-bold text-xs py-2 rounded-xl text-center">🔗 Enlace GitHub</a>
                    </div>`;
            });

            // LOGINS AUDITORÍA
            if (esAdminOPorEncima) {
                const cuerpoTabla = document.getElementById('tabla-usuarios-registrados');
                cuerpoTabla.innerHTML = '';
                usuarios.forEach(u => {
                    const celdaAcciones = (sesion.rol === 'principal' && u.usuario !== 'rene')
                        ? `<td class="p-4 text-center"><button onclick="cambiarRolUsuario('${u.usuario}')" class="bg-amber-50 dark:bg-amber-950/40 border border-amber-300 dark:border-amber-800 text-amber-700 dark:text-amber-400 font-bold text-[11px] px-3 py-1 rounded-xl hover:bg-amber-500 hover:text-white transition">🔄 Modificar Rol</button></td>`
                        : `<td class="p-4 text-center text-xs text-gray-400 italic">Inmutable</td>`;

                    cuerpoTabla.innerHTML += `
                        <tr class="hover:bg-slate-50 dark:hover:bg-slate-900/40 transition">
                            <td class="p-4 font-bold text-slate-900 dark:text-white">${u.nombre}</td>
                            <td class="p-4"><span class="bg-gray-100 dark:bg-slate-900 px-2 py-0.5 rounded font-mono text-xs">${u.usuario}</span></td>
                            <td class="p-4 text-slate-600 dark:text-slate-400 font-medium">${u.telefono || 'N/A'}</td>
                            <td class="p-4">${u.edad || 'N/A'} años</td>
                            <td class="p-4 text-slate-500">${u.correo}</td>
                            <td class="p-4"><span class="text-xs px-2 py-1 rounded font-bold ${u.rol === 'principal' ? 'bg-emerald-100 text-emerald-800 dark:bg-emerald-950 dark:text-emerald-300' : 'bg-blue-100 text-blue-800' || 'bg-gray-100'}">${u.rol.toUpperCase()}</span></td>
                            ${celdaAcciones}
                        </tr>`;
                });
            }
        }

        function verificarEstado() {
            const sesion = JSON.parse(localStorage.getItem('uni_sesion_activa'));
            const divAuth = document.getElementById('pantalla-auth');
            const divSistema = document.getElementById('panel-sistema');
            const boxFormProd = document.getElementById('zona-formulario-producto');
            const boxFormCompra = document.getElementById('zona-formulario-compra');
            const boxFormUser = document.getElementById('zona-formulario-usuario');
            const panelAdminUsuarios = document.getElementById('panel-admin-usuarios');

            if (sesion) {
                divAuth.classList.add('hidden');
                divSistema.classList.remove('hidden');
                
                if (sesion.rol === 'principal' || sesion.rol === 'admin') {
                    boxFormProd.classList.remove('hidden');
                    boxFormCompra.classList.remove('hidden');
                    panelAdminUsuarios.classList.remove('hidden'); 
                } else {
                    boxFormProd.classList.add('hidden');
                    boxFormCompra.classList.add('hidden');
                    panelAdminUsuarios.classList.add('hidden'); 
                }

                if (sesion.rol === 'principal') boxFormUser.classList.remove('hidden');
                else boxFormUser.classList.add('hidden');

                renderizarTodo();
            } else {
                divAuth.classList.remove('hidden');
                divSistema.classList.add('hidden');
                conmutarAuth(false);
            }
        }

        window.onload = function() {
            inicializarModoOscuro();
            obtenerUsuarios();
            obtenerProductos();
            obtenerCompras();
            verificarEstado();
        };
    </script>
</body>
</html>
