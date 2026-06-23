<<<<<<< HEAD
=======
[README.md](https://github.com/user-attachments/files/28835365/README.md)
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
# README - SISTEMA DE GESTIÓN Y CLASIFICACIÓN DE CARRERAS DEPORTIVAS

============================================================
1. PROYECTO
============================================================

SISTEMA DE GESTIÓN Y CLASIFICACIÓN DE CARRERAS DEPORTIVAS

============================================================
2. INTEGRANTES
============================================================

* Deleglise, Luca Agustin
* Di Palma, Valentina
* Paccapelo, Braian
* Lepiscopo, Fernando
* Rosset, Luciano Valentin
* Tapia Deleglise, Mateo Gabino
* Vazquez Camelis, Alejo

============================================================
3. OBJETIVO
============================================================

El sistema permite gestionar integralmente competencias deportivas,
administrando carreras, corredores, inscripciones y llegadas.

Además, genera automáticamente clasificaciones generales,
clasificaciones por categorías, podios y reportes exportables.

Está orientado a competencias de running y trail, permitiendo
trabajar con múltiples distancias dentro de una misma carrera.

============================================================
4. ALCANCE REAL DEL MVP
============================================================

FUNCIONALIDADES IMPLEMENTADAS

* Gestión de estados de carreras.
* Gestión de corredores.
* Gestión de estados de inscripciones.
* Clasificación automática por categorías etarias.
* Registro manual y automático de llegadas.
* Conversión y validación de tiempos.
* Generación de resultados generales.
* Generación de podios generales.
* Generación de podios por categoría.
* Exportación de reportes.
* Backup de base de datos.

LIMITACIONES ACTUALES

* Los tiempos deben cargarse manualmente.
* El sistema requiere acceso a la base de datos.
* No existe integración con hardware externo.

============================================================
5. FUNCIONALIDADES IMPLEMENTADAS
============================================================

5.1 Gestión de Carreras

* Crear carreras.
* Configurar nombre, fecha, lugar y distancias.
* Iniciar carreras.
* Finalizar carreras.
* Gestionar estados de carrera.

Estados disponibles:

* Creada
* Iniciada
* Finalizada

------------------------------------------------------------

5.2 Gestión de Corredores

* Alta de corredores.
* Administración de datos personales.
* Asociación a múltiples carreras.

Datos almacenados:

* DNI
* Apellido
* Nombre
* Sexo
* Ciudad
* Fecha de nacimiento
* Team

------------------------------------------------------------

5.3 Gestión de Inscripciones

* Inscripción de corredores.
* Asignación de números de corredor.
* Asignación automática de categorías.
* Gestión de estados de inscripción.

Estados disponibles:

* INSCRIPTO
* LLEGÓ
<<<<<<< HEAD
* NO INICIÓ
* NO FINALIZÓ
* DESCALIFICADO
=======
* DNS
* DNF
* DSQ
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
* SIN TIEMPO
* CORREGIDO

------------------------------------------------------------

5.4 Gestión de Llegadas

* Registro automático.
* Registro manual.
* Registro mediante QR (si está habilitado).
* Corrección manual de tiempos.

Información registrada:

* Tiempo registrado.
* Fecha y hora de registro.
* Tipo de registro.
* Observaciones.

Tipos de registro:

* AUTOMATICO
* MANUAL
* QR
* CORREGIDO

------------------------------------------------------------

5.5 Resultados y Clasificaciones

* Resultados generales.
* Clasificación por categorías.
* Filtrado por distancia.
* Filtrado por sexo.
* Filtrado por categoría.

------------------------------------------------------------

5.6 Podios

* Podios generales.
* Podios por categoría.

------------------------------------------------------------

5.7 Reportes

* Exportación de resultados.
* Backup de base de datos.

============================================================
6. FUNCIONALIDADES FUERA DE ALCANCE
============================================================

* Cronometraje mediante hardware externo.
* Resultados online en tiempo real.
* Aplicación móvil.
* Gestión multiusuario.
* Sincronización entre dispositivos.
* Operación offline/online.

============================================================
7. TECNOLOGÍAS UTILIZADAS
============================================================

Según el alcance definido para el MVP:

* Python     
* Tkinter   
* SQLite       
* Visual Studio Code 
* QR / Código de barras 2D
* Lector NICTOM LCB6200 
* CSV / Excel 
* PDF / TXT     
* Sistema de backup 
* PyInstaller

============================================================
8. INSTRUCCIONES DE INSTALACIÓN
============================================================

1. Clonar o descargar el repositorio.
2. Instalar las dependencias requeridas (ejecutar_windows.bat).
3. Ejecutar la aplicación.

<<<<<<< HEAD
pip install Tkinter openpyxl reportlab

=======

pip install Tkinter openpyxl reportlab


>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================
9. INSTRUCCIONES DE EJECUCIÓN
============================================================

1. Abrir el archivo main.py
2. Ejecutar *Run Python File*

============================================================
10. ESTRUCTURA DEL REPOSITORIO
============================================================

<<<<<<< HEAD
Cronometrajev2/
├── cronometraje/
│   ├── __pycache__/
│   │   ├── __init__.cpython-313.pyc
│   │   ├── app.cpython-313.pyc
│   │   ├── database.cpython-313.pyc
│   │   ├── exporters.cpython-313.pyc
│   │   └── utils.cpython-313.pyc
│   │ 
│   ├── __init__.py
│   ├── app.py
│   ├── database.py
│   ├── exporters.py
│   └── utils.py
│   
├── data/
│   └── x.txt
│   
=======
proyecto/

│
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
├── docs/
│   ├── ALCANCE_MVP.md
│   ├── MANUAL_USUARIO.md
│   └── MODELOS_DATOS.md
<<<<<<< HEAD
│   
├── exports/
│   └── x.txt
│   
├── historicos/
│   ├── Procfile
│   ├── carrera.py
│   ├── corredores.py
│   ├── cronometraje.db
│   ├── db.py
│   ├── instrucciones_cronometraje.py
│   ├── interfaz.py
│   ├── servidor.py
│   └── validaciones.py
│   
├── .gitignore
├── README.md
├── backup_cronometraje_20260608_230919.zip
├── ejecutar_windows.bat
├── main.py
└── requirements.txt
=======
│
├── README.md
│
└── src/

(Ajustar según la estructura real del repositorio)
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3

============================================================
11. CREACIÓN DE BASE DE DATOS
============================================================

TABLAS PRINCIPALES

------------------------------------------------------------

Carreras

* id_carrera (PK)
* nombre
* fecha
* lugar
* distancias
* estado
* hora_inicio
* hora_fin

Descripción:

Almacena la información general de cada carrera.

------------------------------------------------------------

Corredores

* id_corredor (PK)
* dni
* apellido
* nombre
* sexo
* ciudad
* fecha_nacimiento
* team

Descripción:

Almacena los datos personales de cada corredor.

------------------------------------------------------------

Inscripciones

* id_inscripcion (PK)
* id_carrera (FK)
* id_corredor (FK)
* numero
* distancia
* categoria
* talle
* estado

Descripción:

Relaciona corredores con carreras.

Permite asignar número, distancia y categoría.

------------------------------------------------------------

Llegadas

* id_llegada (PK)
* id_inscripcion (FK)
* tiempo_llegada
* hora_registro
* tipo_registro
* tiempo_manual
* observacion

Descripción:

Almacena los tiempos registrados para cada corredor.

------------------------------------------------------------

RELACIONES

Carrera
1 ---- N
Inscripciones

Corredor
1 ---- N
Inscripciones

Inscripción
1 ---- 1
Llegada

------------------------------------------------------------

REGLAS DE NEGOCIO

* Un corredor se identifica por DNI.
* Un corredor puede participar en múltiples carreras.
* No puede inscribirse dos veces en una misma carrera.
* No puede existir un número repetido dentro de una carrera.
* Las categorías se asignan automáticamente según la edad.

============================================================
12. DATOS DE PRUEBA
============================================================

Carrera de ejemplo

Nombre: Carrera Ciudad 2026
Fecha: 15/10/2026
Lugar: Arrecifes
Distancias: 6K - 12K - 18K

------------------------------------------------------------

Corredor de ejemplo

DNI: 12345678
Apellido: Pérez
Nombre: Juan
Sexo: Masculino
Ciudad: Arrecifes
Fecha de nacimiento: 10/05/1995

------------------------------------------------------------

Inscripción

Número: 101
Distancia: 12K
Categoría: 30 - 34 años

============================================================
<<<<<<< HEAD
13. MEJORAS FUTURAS
=======
13. CAPTURAS DE PANTALLA
============================================================

Agregar capturas de:

* Pantalla principal.
* Gestión de carreras.
* Gestión de corredores.
* Inscripciones.
* Registro de llegadas.
* Resultados.
* Podios.
* Exportación de reportes.



![Pantalla Principal](docs/img/principal.png)

============================================================
14. MEJORAS FUTURAS
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

* Cronometraje en tiempo real.
* Integración con hardware especializado.
* Aplicación móvil.
* Portal web de resultados.
* Gestión avanzada de estadísticas.
* Gestión multiusuario.
* Dashboard de métricas y rendimiento.

============================================================
<<<<<<< HEAD
14. VIDEO DEMOSTRATIVO
=======
15. VIDEO DEMOSTRATIVO
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

Enlace al video de presentación:

https://youtu.be/QurkFpIYpmc

============================================================
<<<<<<< HEAD
15. FLUJO GENERAL DEL SISTEMA
=======
16. FLUJO GENERAL DEL SISTEMA
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

Carrera
↓
Corredores
↓
Inscripciones
↓
Inicio de Carrera
↓
Registro de Llegadas
↓
Resultados
↓
Clasificaciones
↓
Podios
↓
Exportación de Reportes

============================================================
<<<<<<< HEAD
16. ESTADOS DEL SISTEMA
=======
17. ESTADOS DEL SISTEMA
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

ESTADOS DE CARRERA

* Creada
* Iniciada
* Finalizada

------------------------------------------------------------

ESTADOS DE INSCRIPCIÓN

* INSCRIPTO
* LLEGÓ
<<<<<<< HEAD
* NO INICIÓ
* NO FINALIZÓ
* DESCALIFICADO
=======
* DNS (No largó)
* DNF (No finalizó)
* DSQ (Descalificado)
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
* SIN TIEMPO
* CORREGIDO

------------------------------------------------------------

TIPOS DE REGISTRO

<<<<<<< HEAD
* AUTOMÁTICO
=======
* AUTOMATICO
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
* MANUAL
* QR
* CORREGIDO

============================================================
<<<<<<< HEAD
17. CATEGORÍAS ETARIAS
=======
18. CATEGORÍAS ETARIAS
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

* 16 - 19 años
* 20 - 24 años
* 25 - 29 años
* 30 - 34 años
* 35 - 39 años
* 40 - 44 años
* 45 - 49 años
* 50 - 54 años
* 55 - 59 años
* 60 - 64 años
* 65 - 69 años
* 70 años o más

Las categorías se asignan automáticamente según la edad
del corredor en la fecha de realización de la carrera.

============================================================
<<<<<<< HEAD
18. DISTANCIAS DISPONIBLES
=======
19. DISTANCIAS DISPONIBLES
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

* 6K
* 12K
* 18K

============================================================
<<<<<<< HEAD
19. CRÉDITOS
=======
20. CRÉDITOS
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
============================================================

Materia:
Ingeniería de Software

Institución:
<<<<<<< HEAD
UNSAdA
=======
[UNSAdA]
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3

Año:
2026

Autores:

<<<<<<< HEAD
* Deleglise, Luca Agustin.
* Di Palma, Valentina.
* Paccapelo, Braian.
* Lepiscopo, Fernando.
* Rosset, Luciano Valentin.
* Tapia Deleglise, Mateo Gabino.
* Vazquez Camelis, Alejo.
=======
* Deleglise, Luca Agustin
* Di Palma, Valentina
* Paccapelo, Braian
* Lepiscopo, Fernando
* Rosset, Luciano Valentin
* Tapia Deleglise, Mateo Gabino
* Vazquez Camelis, Alejo
>>>>>>> 542dfe708da06065e717f1fab521afcd091e92e3
