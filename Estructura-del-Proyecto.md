# 🧱 Estructura del Proyecto

El sistema está organizado en módulos para mantener una arquitectura clara y escalable. A continuación se describe la estructura de carpetas y archivos principales:

/interfaces/
│ Contiene las ventanas gráficas diseñadas con Tkinter para cada rol del sistema.
│ Ej: login, agenda del médico, turnos del paciente.

/models/
│ Contiene las clases y lógica de negocio como:
│ - Médico
│ - Paciente
│ - Institución
│ - Turno

/services/
│ Módulo de conexión con Supabase (PostgreSQL), incluyendo funciones para consultar y actualizar datos.

main.py
│ Punto de entrada principal de la aplicación.
│ Inicia la interfaz gráfica y carga los módulos según el tipo de usuario.


## 🔄 Dependencias

- `tkinter`: interfaz gráfica
- `tkcalendar`: calendario visual para elegir fechas
- `supabase-py`: conexión con la base de datos PostgreSQL en Supabase
