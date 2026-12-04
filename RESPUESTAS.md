## a. ¿Qué diferencia hay entre fork, clone y rama?

- **Fork:** es una copia de un repositorio en otra cuenta o organización de una plataforma como GitHub.
- **Clone:** crea una copia local de un repositorio para trabajar desde el equipo.
- **Rama:** es una línea independiente de desarrollo dentro de un repositorio que permite trabajar sin afectar directamente a la rama principal.

## b. ¿Cuándo se usa git revert y cuándo git reset --soft?

- **git revert:** se usa para deshacer un cambio creando un nuevo commit. Es seguro en ramas compartidas porque no elimina el historial.
- **git reset --soft:** mueve la rama al commit indicado y conserva los cambios en el área de preparación (staging). Se usa para corregir o reorganizar commits recientes antes de volver a confirmarlos.

## c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?

- Al agregar una nueva funcionalidad compatible hacia atrás, sigue la versión **1.3.0**.
- Al corregir un error, sigue la versión **1.2.1**.

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

Un pull request sirve para solicitar que los cambios de una rama sean revisados y combinados con otra rama, normalmente la principal. Debe revisarlo otra persona para detectar errores, comprobar la calidad del código y evitar que cambios incorrectos lleguen al proyecto.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

No se deben subir contraseñas, claves privadas, tokens, archivos de configuración con datos sensibles, dependencias descargadas, archivos compilados ni temporales. Se evita agregándolos al archivo `.gitignore` y usando variables de entorno o archivos de ejemplo como `.env.example`.
