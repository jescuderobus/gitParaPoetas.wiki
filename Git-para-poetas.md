El poeta ha revisado estos recursos para aprender Git.

## Recursos

- [Documentación oficial de Github](https://docs.github.com/en/get-started)

- Cursos en YTB  
  - [Tutorial de Lucas Moy](https://www.youtube.com/watch?v=CK5ZcKZsMRs)
  - [Tutorial de Hola Mundo](https://www.youtube.com/watch?v=VdGzPZ31ts8)
  - [Tutorial de pildoras informáticas](https://www.youtube.com/watch?v=ANF1X42_ae4&list=PLU8oAlHdN5BlyaPFiNQcV0xDqy0eR35aU) (preferido)

- [Gestión de versiones con Git](https://aprendeconalf.es/docencia/git/manual/) del profesor Alfredo Sánchez Alberca, creo que la página es muy sintética y está muy bien organizada.


## Casos reales Git

### Podcast MateBreak
- https://www.ivoox.com/player_ej_48458249_6_1.html
- https://www.ivoox.com/player_ej_48901911_6_1.html

## VOCABULARIO

**repository** → Un repositorio es el elemento más básico de GitHub. Es más fácil imaginarlos como carpetas de proyecto. Un repositorio contiene todos los archivos de un proyecto (incluyendo la documentación), almacena el histórico de modificaciones de cada archivo. Los repositorios pueden tener múltiples colaboradores y pueden ser tanto públicos como privados.

**commit** → Un commit se puede entender como la confirmación de una modificación individual en un archivo (o serie de archivos). Es como cuando guardas un archivo, excepto que con Git, cada vez que haces commit se crea un ID único (también conocido como SHA o hash) que te permite registrar qué cambios se hicieron y quién los hizo. Los commits generalmente contienen un mensaje de commit que consiste en una breve descripción de los cambios realizados.

**push** → Literalmente, empujar. Se refiere a enviar tus cambios confirmados (tus commits) a un repositorio remoto, como por ejemplo un repositorio alojado en GitHub. Si cambias algo localmente, querrás hacer push de esos cambios para que los demás miembros de tu equipo puedan acceder a ellos.


**pull** → Literalmente, tirar. Se refiere a traer los cambios del servidor remoto y combinarlos con tu copia local. Por ejemplo, si alguien ha editado el archivo remoto en el que ambos estáis trabajando, querrás hacer pull de esos cambios a tu copia local para que esté actualizada.

**issue** → Los issues son sugerencias de mejora, tareas o cuestiones relacionadas con el repositorio o el proyecto. Cualquiera puede crear issues (en un repositorio público), y los moderan los colaboradores del repositorio. Cada issue contiene su propio foro de dissusión, y se puede etiquetar y asignar a un usuario.

**pull request** → Los pull requests o, literalmente, solicitudes de tirar, son cambios propuestos para un repositorio que un usuario ha enviado, y que pueden ser aceptados o rechazados por los colaboradores del repositorio. Igual que los issues, los pull requests tienen cada uno su propio foro de discusión.

**branch** → Un branch o, literalmente, rama, es una versión paralela de un repositorio. Está contenido dentro del repositorio, pero no afecta al branch principal o master, permitiéndote trabajar libremente sin estropear la versión “real”. Cuando has terminado de realizar los cambios que querías hacer, puedes hacer merge de tu branch al branch principal para publicar tus cambios.

**merge** → Literalmente, combinar. Hacer merge toma los cambios de un branch (en el mismo repositorio o también desde un fork), y los aplica en otro. Esto a menudo ocurre como un pull request (que se puede entender como una solicitud de hacer merge), o a través de la línea de comandos. Un merge puede realizarse automáticamente a través de un pull request en la interfaz web de GitHub siempre y cuando no haya cambios que generen conflictos, o puede hacerse siempre via línea de comandos.

**remote** → La versión remota es una versión de algo que está alojada en un servidor, muy probablemente GitHub en este contexto. Puede estar conectado a clones locales de forma que los cambios se sincronicen.

**local** → La versión local es la copia que tienes del repositorio en tu ordenador, sobre la que trabajas.

**clone** → Un clon es la copia de un repositorio que se aloja en tu ordenador, en lugar de en un servidor en alguna parte, o el acto de realizar esa copia. En tu clone puedes editar los archivos en tu editor preferido y utilizar Git para llevar un registro de esas modificaciones sin necesidad de tener conexión a internet. Sin embargo, este clon está conectado a la versión remota de forma que los cambios se puedan sincronizar entre ambos. Puedes hacer push de tus cambios locales a la versión remota para mantenerlas sincronizadas cuando estés online.

**fork** → Un fork o, literalmente, tenedor, es una copia personal de un repositorio de otro usuario que se aloja en tu cuenta. Los forks te permiten modificar libremente cualquier proyecto sin alterar el original. Los forks se mantienen relacionados con el original, de manera que puedes enviar un pull request al autor del repositorio original para que lo actualice con tus cambios. También puedes mantener tu fork actualizado haciendo pull de las modificaciones del original.

____

•	Repository. El repositorio almacena todo el proyecto, el cual puede vivir tanto en local como en remoto. Al tener todo el proyecto, el repositorio guarda un historial de versiones y, más importante, de la relación de cada versión con la anterior para que pueda hacerse el árbol de versiones con las diferentes ramas.
•	Fork. Si en algún momento quisieras contribuir al proyecto de otra persona, o si deseas utilizar el proyecto de alguien como el punto de partida para tu propio proyecto. Esto se conoce como «fork».
•	Clone. Una vez que decidiste hacer un fork , hasta ese momento sólo existe en GitHub. Para poder trabajar en el proyecto, tendrás que clonar el repositorio elegido a tu máquina local.
•	Branch. Un branch o rama es una bifurcación del proyecto que se está realizando para añadir una nueva funcionalidad o corregir un bug. Al menos debería haber una rama estable que fuera la que estuviera descargada en producción, esto es el producto en una versión X. Una buena práctica sería, por ejemplo hacer una rama Y nueva de la rama X que estuviera en producción, hacer la mejora, corregir que no haya errores y, cuando estuviera todo hecho, reintegrar la rama a la rama X. Al reintegrarla a la rama X (o master) tendría esta nueva funcionalidad.
•	Master. La rama master es aquella rama donde se almacena la última versión estable del proyecto que se está realizando. En teoría la rama master es la que está en producción en cada momento  (o casi) y debería estar libre de bugs. Así, si esta rama está en producción, sirve como referente para hacer nuevas funcionalidades y/o arreglar bugs de última hora.
•	Commit. El commit consiste, en subir cosas a tu versión local del repositorio. De esta manera se puede trabajar en la rama de forma local sin tener que modificar ninguna versión en remoto ni tener que tener la última versión remota, cosa muy útil en grandes desarrollos trabajados por varias personas.
•	Push. Consiste en enviar todo lo que has confirmado con un commit al repositorio remoto. Aquí sí que es donde se une tu trabajo con el de los demás.
•	Checkout. El checkout es la acción de descargarse una rama del repositorio GIT local (sí, GIT tiene su propio repositorio en local para poder ir haciendo commits) o remoto.
•	Fetch. La acción fetch actualiza el repositorio local bajándose los datos del repositorio remoto a tu repositorio local sin actualizarlo, es decir, se guarda una copia del repositorio remoto en tu local.
•	Merge. La acción de merge es la continuación natural del fetch. El merge permite unir la copia del repositorio remoto con tu repositorio local, mezclando los diferentes códigos.
•	Pull. Un pull consiste en la unión del fetch y del merge, esto es, recoge la información del repositorio remoto y luego mezcla tu trabajo en local con esta.


***

- https://apuntes.ml/reiniciar_git/