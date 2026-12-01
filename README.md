# Sistema de Parqueo — IE-0117

Proyecto final del curso **IE-0117 Programación Bajo Plataformas Abiertas**, Escuela de Ingeniería Eléctrica, Universidad de Costa Rica (I-2026).

## 1. Descripción del proyecto

Este proyecto es un **sistema de gestión de parqueo** escrito en C, con interfaz gráfica de escritorio. Permite:

- Registrar la entrada de un vehículo (dueño, carro, placa y espacio asignado).
- Ver en tiempo real la lista de vehículos activos, con el tiempo transcurrido y el monto estimado que llevan acumulado.
- Registrar la salida de un vehículo, calculando automáticamente el cobro según el tiempo que estuvo parqueado.
- Consultar un historial de los vehículos que ya salieron.
- Eliminar/cancelar registros.

El proyecto está dividido en dos capas independientes:

- **Capa de persistencia** (`db.c` / `db.h`): maneja toda la comunicación con la base de datos SQLite. No sabe nada de la interfaz gráfica.
- **Interfaz gráfica** (`main.c`): construida con Raylib, en un ciclo de renderizado inmediato (no hay callbacks ni widgets nativos de texto — todo el manejo de botones, formularios e inputs de teclado está programado a mano).

### Bibliotecas open source utilizadas

| Biblioteca | Uso en el proyecto |
|---|---|
| [SQLite3](https://www.sqlite.org/) | Persistencia de los datos del parqueo (vehículos activos e historial) en un archivo `.db` |
| [Raylib](https://www.raylib.com/) | Interfaz gráfica de escritorio (ventana, dibujo de formularios, botones, manejo de mouse/teclado) |

## 2. Estructura del proyecto

```
Proyecto/
├── include/
│   ├── db.h           # Struct Registro, prototipos de las funciones de persistencia
│   └── sqlite3.h       # Header de SQLite (amalgamation, incluido en el repo)
├── src/
│   ├── db.c            # Implementación de la capa de persistencia
│   ├── main.c           # Interfaz gráfica (Raylib) y ciclo principal del programa
│   └── sqlite3.c        # Código fuente de SQLite (amalgamation, incluido en el repo)
├── Makefile
├── .gitignore
└── README.md
```

> **Nota:** `sqlite3.h`/`sqlite3.c` se incluyen directo en el repositorio (en vez de depender de una instalación de SQLite en el sistema) para que el proyecto compile igual en Windows, Linux o Mac sin que cada persona tenga que instalar SQLite por separado.

## 3. Dependencias e instalación

El proyecto necesita **Raylib** instalado en el sistema. SQLite **no** requiere instalación aparte — su código fuente ya viene incluido en el repositorio (`include/sqlite3.h`, `src/sqlite3.c`).

Elegí la sección según tu sistema operativo.

### 3.1 Linux / WSL2 (Ubuntu)

**Paso 1 — Dependencias del sistema y herramientas de compilación:**

```bash
sudo apt update
sudo apt install build-essential git cmake libasound2-dev libx11-dev \
    libxrandr-dev libxi-dev libxinerama-dev libxcursor-dev libwayland-dev \
    libxkbcommon-dev libgl1-mesa-dev -y
```

**Paso 2 — Instalar Raylib desde el código fuente:**

```bash
git clone https://github.com/raysan5/raylib.git
cd raylib/src
make PLATFORM=PLATFORM_DESKTOP
sudo make install
cd ~   # volver a donde tengas clonado este repositorio
```

**Paso 3 — Confirmar que quedó instalado:**

```bash
find / -name "raylib.h" 2>/dev/null
```

Esto debería devolver una ruta como `/usr/local/include/raylib.h`. Si no aparece nada, repetí el paso 2 sin interrumpirlo (`make` puede tardar 1-2 minutos).

**Si estás en WSL2 y la ventana del programa no llega a abrir:** verificá que tenés soporte gráfico (WSLg, incluido por defecto en Windows 11):

```bash
sudo apt install x11-apps -y
xclock
```

Si aparece un reloj en una ventana, WSLg funciona correctamente. Si no aparece nada, hace falta instalar un servidor X para Windows (por ejemplo [VcXsrv](https://sourceforge.net/projects/vcxsrv/)) y exportar la variable `DISPLAY` antes de correr el programa:

```bash
export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0
```

### 3.2 Windows (w64devkit / MinGW)

**Paso 1 — Descargar Raylib precompilado para Windows:**

Desde [github.com/raysan5/raylib/releases](https://github.com/raysan5/raylib/releases), descargar el paquete correspondiente a tu compilador (por ejemplo, para `w64devkit`, el que dice `raylib-X.X.X_win64_mingw-w64.zip`).

**Paso 2 — Ubicar los archivos:**

Colocar el contenido de `include/` del zip descargado (principalmente `raylib.h`) junto al `include/` de este repositorio, o agregar su ruta al `-I` del comando de compilación. Igual con la carpeta `lib/` para el `-L`.

### 3.3 Errores comunes al compilar (y cómo resolverlos)

| Error | Causa | Solución |
|---|---|---|
| `fatal error: raylib.h: No such file or directory` | Raylib no está instalado, o no está en una ruta que el compilador busque | Repetir la instalación de la sección 3.1 o 3.2 según tu sistema |
| `/usr/bin/ld: cannot find -lGL` | Falta la librería de desarrollo de OpenGL (Linux) | `sudo apt install libgl1-mesa-dev -y` |
| `fatal error: sqlite3.h: No such file or directory` | El archivo no está en `include/`, o el repositorio no se clonó completo | Verificar que `include/sqlite3.h` y `src/sqlite3.c` existan; si no, descargar la *amalgamation* desde [sqlite.org/download.html](https://www.sqlite.org/download.html) (`sqlite-amalgamation-XXXXXXX.zip`) y copiar `sqlite3.h` a `include/` y `sqlite3.c` a `src/` |
| La ventana no abre en WSL2 / se queda en negro | Falta soporte gráfico (WSLg) o un servidor X | Ver sección 3.1, "Si estás en WSL2 y la ventana no llega a abrir" |

## 4. Pasos para ejecución

### Compilar

**Linux / WSL2:**

```bash
gcc src/main.c src/db.c src/sqlite3.c -o parqueo -Iinclude -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

**Windows (w64devkit):**

```bash
gcc src/main.c src/db.c src/sqlite3.c -o parqueo.exe -Iinclude -lraylib -lGL -lm -lpthread
```

O, si el proyecto tiene un `Makefile` configurado, simplemente:

```bash
make
```

### Ejecutar

```bash
./parqueo        # Linux/WSL2
parqueo.exe      # Windows
```

Al ejecutar por primera vez, el programa crea automáticamente un archivo `parqueo.db` en la misma carpeta — ahí se guardan todos los registros. Este archivo **no** se sube al repositorio (está en `.gitignore`); cada persona genera el suyo al correr el programa.

> **Si actualizaste el proyecto (`git pull`) y el programa da errores raros de columnas o falla al compilar sin razón aparente:** borrá tu `parqueo.db` local (`rm parqueo.db`) y volvé a correr el programa. Esto es necesario cuando se agregan columnas nuevas a la base de datos, ya que la tabla no se actualiza sola sobre un archivo `.db` ya existente.

## 5. Descripción del diseño

### Capa de persistencia (`db.c` / `db.h`)

Expone un conjunto de funciones que reciben una conexión `sqlite3 *` y realizan operaciones concretas sobre la tabla `registros`:

- `db_inicializar` — abre/crea la base de datos y la tabla.
- `db_registrar_entrada` — valida capacidad y duplicados, inserta un nuevo vehículo.
- `db_registrar_salida` — calcula el cobro con la función SQL `julianday()` y cierra el registro.
- `db_listar_activos` — trae los vehículos activos, con minutos transcurridos y monto estimado calculados en vivo.
- `db_cancelar_registro` / `db_eliminar_registro` — eliminan registros.
- `db_contar_disponibles`, `db_vehiculo_activo`, `db_cerrar` — utilidades de consulta y cierre.

Todas las consultas usan **sentencias preparadas** (`sqlite3_prepare_v2` + `sqlite3_bind_*`) en vez de concatenar strings, para evitar inyección SQL.

### Interfaz gráfica (`main.c`)

Raylib funciona en modo inmediato: no hay eventos ni callbacks — cada frame del `while (!WindowShouldClose())` se encarga de:

1. Revisar el estado del mouse/teclado (`CheckCollisionPointRec`, `IsMouseButtonPressed`, `GetCharPressed`).
2. Actualizar variables de estado (por ejemplo, si el formulario está abierto, qué texto se escribió en cada campo).
3. Llamar a las funciones de `db.c` correspondientes según la acción del usuario.
4. Redibujar toda la pantalla en base al estado actual.

La lista de vehículos activos se refresca automáticamente una vez por segundo (para que el tiempo transcurrido avance solo), y de inmediato después de cualquier acción exitosa (entrada, salida, eliminación), sin esperar ese refresco periódico.

## Integrantes

- Jónatan Arauz Jarquín — capa de persistencia (SQLite)
- Randy Barrantes — interfaz gráfica (Raylib)
- Kendall — *(completar rol)*
