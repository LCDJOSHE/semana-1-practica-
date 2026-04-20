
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
comandos o Shell, en este caso, Bash. Según Shotts (2019), la CLI ofrece eficiencia y capacidad de automatización que las interfaces gráficas no poseen (p. 15). Bajo esta premisa, la presente práctica se enfoca en el uso de Git Bash como puente de comunicación, permitiendo al estudiante ejecutar operaciones de bajo nivel que son fundamentales para el despliegue de software y la administración de entornos de desarrollo modernos.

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
Para el desarrollo óptimo de esta práctica, el estudiante debe poseer:

Fundamentos de CLI: Navegación en entornos Unix-like y gestión de permisos básicos.

Edición de archivos en terminal: Familiaridad con el editor nano o vim (modos de inserción y guardado).

Gestión de rutas: Diferenciación entre rutas absolutas y relativas, y el uso de comodines (wildcards).

Conceptos de Control de Versiones: Ciclo de trabajo básico de Git (Staging, Commit, Push).

5. OBJETIVOS A ALCANZAR
Arquitectura de Directorios: Diseñar e implementar estructuras jerárquicas escalables siguiendo estándares de organización de proyectos.

Manipulación de Data Streams: Operar con redireccionadores de flujo (>, >>) y tuberías (|) para el procesamiento de texto.

Auditoría y Trazabilidad: Documentar el flujo de trabajo mediante la exportación del historial de comandos (history) para validación técnica.

Interoperabilidad entre Entornos: Validar la persistencia de datos entre el subsistema de terminal y la interfaz gráfica del SO host.

6. EQUIPO Y SOFTWARE NECESARIO
Hardware: Computador con arquitectura x64/ARM compatible con virtualización.

Sistema Operativo: Windows 10/11 con Git for Windows instalado.

Entorno de Línea de Comandos: Terminal Git Bash (emulador MINGW64).

Plataforma de Colaboración: Cuenta activa en GitHub y llave SSH configurada para autenticación segura.

7. MATERIAL DE APOYO Y REFERENCIAS
Cheat Sheets de Bash: Referencias rápidas para comandos de manipulación de archivos.

Documentación de Proyectos: Guía de buenas prácticas de la asignatura "Tendencias Tecnológicas".

Manuales de GNU Coreutils: Documentación sobre comandos esenciales como mkdir, touch y cat.

Recursos de Git: Pro Git Book para la sincronización de archivos con repositorios remotos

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

Se consolidó el dominio sobre el ciclo de vida de archivos y directorios en el entorno Bash. Esto incluyó la estructuración jerárquica del sistema, la edición de archivos mediante el editor nano y la gestión de flujos de datos a través de redirecciones. La integridad de las operaciones fue validada mediante el Explorador de Archivos de Windows, confirmando la sincronización bidireccional y la correcta persistencia de los cambios en el sistema de archivos host

    ![alt text](image-3.png)

10. BIBLIOGRAFÍA

    - Shotts, W. (2019). The Linux Command Line: A Complete Introduction. No Starch Press.
