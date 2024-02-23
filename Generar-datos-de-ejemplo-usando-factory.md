1. Crear factory para modelos ruta: app/database/factory <br>
    `php artisan make:factory EstudianteFactory` <br>
    `php artisan make:factory CursoFactory`
2. Configurar los factory en sus tipos de datos.
3. Configurar el DatabaseSeeder e indicar la cantidad de datos.
4. Migrar los datos de ejemplo → `php artisan migrate:fresh --seed`
5. Probar las relaciones con tinker → `php artisan tinker`
    1. Si sale el error de clase ejecutar este comando → `composer dump-autoload`
    2. Consultar a Estudiantes: Estudiante::all();
    3. Consultar a Cursos: Cursos::all();
    4. Consultar una $cur = Curso::find(2);
    5. Consular ambas $cur->estudiantes.