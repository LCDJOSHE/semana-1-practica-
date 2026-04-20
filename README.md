
INFORMACIÓN DEL ESTUDIANTE

    Nombre       : Jose Gutierrez
    Ciclo        : Cuarto Ciclo (4)
    Carrera      : Desarrollo de Software
    Instituto    : Instituto Sudamericano


INFORME DE PRÁCTICA No. 1: COMANDOS DE LINUX


1. TÍTULO

Administración de sistemas de archivos y gestión de flujos de datos en entornos Bash.


2. TIEMPO DE DURACIÓN

60 minutos.


3. FUNDAMENTOS (TEORÍA)

La interfaz de línea de comandos (CLI) es una herramienta esencial para el desarrollo de software.
Permite una interacción directa con el kernel del sistema operativo mediante un intérprete de
comandos o Shell, en este caso, Bash. Según Shotts (2019), la CLI ofrece eficiencia y capacidad
de automatización que las interfaces gráficas no poseen (p. 15).

Conceptos clave aplicados:

    mkdir
        Comando para la creación de directorios, base de la organización jerárquica de proyectos.

    cat y echo
        Utilizados para visualizar y generar contenido textual rápidamente.

    Redireccionamiento
        El operador > dirige la salida de un comando a un archivo, sobrescribiendo su contenido.
        El operador >> realiza una concatenación (appending), añadiendo los datos al final sin
        borrar lo existente. Esto es crítico para la gestión de logs de servidores.

    cp y mv
        Comandos para copiar y mover archivos, esenciales para la gestión de respaldos.


4. CONOCIMIENTOS PREVIOS

Para realizar esta práctica, el estudiante necesita:

    - Manejo básico de la terminal Git Bash.
    - Uso del editor de texto nano.
    - Conceptos básicos de rutas relativas (../).


5. OBJETIVOS A ALCANZAR

    - Implementar una estructura jerárquica de carpetas para un proyecto.
    - Manipular archivos de texto mediante herramientas nativas de la shell.
    - Gestionar el historial de comandos para auditoría técnica.


6. EQUIPO NECESARIO

    - Computador con Windows 11.
    - Terminal Git Bash (MINGW64).
    - Cuenta de GitHub para el repositorio.


7. MATERIAL DE APOYO

    - Documentación oficial de GNU Bash.
    - Guía de la asignatura "Tendencias Tecnológicas".


8. PROCEDIMIENTO

PASO 1: CREACIÓN DE ENTORNO

Se generó la carpeta raíz del proyecto junto con sus subcarpetas (documentos/, imagenes/ y
scripts/) utilizando el comando mkdir. Posteriormente se verificó la estructura completa con
el comando ls -R, el cual lista de forma recursiva todos los archivos y directorios contenidos.

Resultado del comando ejecutado:

![alt text](image.png)

    Figura 1-1. Verificación de la estructura de directorios en Bash.
    (Ver imagen: imagenes/figura1-1.png)


PASO 2: EDICIÓN DE ARCHIVOS

Se utilizó el editor nano para crear y escribir contenido dentro del archivo notas.txt,
ubicado en la carpeta documentos/. Este editor de terminal permite modificar archivos de
texto directamente desde la línea de comandos sin necesidad de una interfaz gráfica.

![alt text](image-1.png)


PASO 3: REDIRECCIÓN Y RESPALDOS

Se aplicaron los operadores de redireccionamiento > y >> para generar el archivo resumen.txt
con información del estudiante y la práctica. Adicionalmente, se intentó realizar una copia
de seguridad del archivo notas.txt hacia la carpeta scripts/ mediante el comando cp;
sin embargo, se produjo un error de ruta al no existir el archivo de origen.

Comandos ejecutados y salida obtenida:

![alt text](image-2.png)

El error generado por cp es evidencia de la importancia de verificar la existencia de los
archivos antes de ejecutar operaciones de copia o movimiento. Este tipo de control es
fundamental en la administración de sistemas.



9. RESULTADOS ESPERADOS

Se logró dominar el flujo de creación y manipulación de archivos en entorno Bash, incluyendo
la organización jerárquica de directorios, la escritura de contenido mediante redirección de
flujos y el uso del editor nano. Los resultados fueron también verificados visualmente desde
el Explorador de Archivos de Windows, confirmando que los cambios realizados en la terminal
se reflejan correctamente en el sistema de archivos del sistema operativo.

    ![alt text](image-3.png)

10. BIBLIOGRAFÍA

    - Shotts, W. (2019). The Linux Command Line: A Complete Introduction. No Starch Press.
