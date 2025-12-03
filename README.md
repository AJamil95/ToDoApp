# ToDoApp

Resumen
-------
ToDoApp es una aplicación web sencilla para gestionar tareas (ToDo) construida con Blazor Server. Permite crear tareas, marcarlas como realizadas y eliminarlas. Los datos se mantienen en memoria durante la ejecución (no hay base de datos por defecto).

Modelo de datos
- `TodoItem`:
  - `Title` (string): título de la tarea
  - `IsDone` (bool): indica si la tarea está completada

Características principales
- Lista de tareas con creación y eliminación desde la interfaz.
- Marcar tareas como completadas (se actualiza la UI en tiempo real gracias a Blazor Server).
- Interfaz minimalista con Bootstrap para estilos.
- Código organizado en componentes Razor: la página principal de tareas está en `Components/Pages/Todo.razor`.

Tecnologías
- .NET 9 / C# 13
- Blazor Server (render mode: `InteractiveServer`)
- Bootstrap

Requisitos
- .NET 9 SDK: https://dotnet.microsoft.com
- (Opcional) Visual Studio 2022/2023 o VS Code

Cómo ejecutar después de clonar o descargar
-----------------------------------------
1. Clonar o descargar el repositorio:

   git clone <URL_DEL_REPOSITORIO>
   cd ToDoApp/ToDoApp

2. Restaurar paquetes:

   dotnet restore

3. Ejecutar la aplicación:

   dotnet run

   El comando mostrará las URLs donde está escuchando (por ejemplo `https://localhost:5001`).

4. Usar la aplicación:
- Abrir el navegador en la URL indicada. Navegar a `/todo` o usar el menú de la aplicación para acceder a la página de tareas.
- Añadir una tarea escribiendo en el campo "New task..." y pulsando "Add Task".
- Marcar una tarea como completada usando el checkbox.
- Eliminar una tarea pulsando el icono de basura.
