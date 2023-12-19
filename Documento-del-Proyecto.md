# Indicadores del Proyecto
| **Miembro**               | **Horas** | **Commits** | **LoC** | **Tests** | **Issues** | **Descripción** |
|---------------------------|-----------|-------------|---------|-----------|------------|-----------------|
| Del Hoyo Carcaboso, David | 40        | 45          |  320    | 7         | 12         | Implementación de votación Si/No y despliegue en Vercel y Supabase               |
| Mateo Capilla, Alejandro  | 40        | 26          | 264     | 13        | 11         | Creación de la funcionalidad para permitir al usuario loguearse por email, creación de una ventana de perfil de usuario, funcionalidad para que el usuario cambie su contraseña y botón para cerrar sesión y redirija al welcome en el (base). Dos archivos html que ocntienen JavaScript (welcome.html y profile.html)               |
| Muñoz Prieto, Ángel       | 40        | 17          | 353     | 10        | 9          | Creación de página de bienvenida, implementar inicio de sesión en esta, listado de votaciones abiertas y cerradas para usuarios autenticados y gráficos a las votaciones para visualizar los resultados. (archivo html que contiene javascript)                 |
| Romero Limón, Jorge       | 40        | 28          | 245     |  8        | 11         | Creación de vista de la lista de censos así como adición de la funcionalidad de importar/exportar censos mediante archivo|
| Vázquez Martín, Manuel    | 40        | 23          | 249     | 20        | 10         | Traducción completa de la aplicación tanto en vistas, formularios, modelos al español, inglés y francés. Implementar el registro de usuario a la plataforma. (Líneas de código sin los archivos .po, .mo, .html y migraciones .py)               |
| Zarandieta Ortiz, David   | 40        | 13            | 244        |  8         | 7           |  Implementacion de votaciones con voto en blanco y ayuda en workflows y traducciones              |

***
> * Horas empleadas en el proyecto
> * [Commits](https://github.com/davdelcar/decide-single-morancos01/graphs/contributors): solo contar los commits hechos por miembros del equipo, no lo commits previos.
> * [LoC (líneas de código)](https://github.com/davdelcar/decide-single-morancos01/graphs/contributors?from=2023-12-10&to=2023-12-19&type=a): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
> * Test: solo contar los test realizados por el equipo nuevos.
> * [Issues](https://github.com/davdelcar/decide-single-morancos01/issues): solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
> * Descripción de la tarea realizada

# Resumen Ejecutivo
## Descripción del Sistema
Nos complace informar sobre el exitoso desarrollo del proyecto "Decide", una aplicación Django diseñada como una plataforma de votación electrónica integral. Durante este proceso, se ha abordado y mejorado varios módulos clave, incluyendo 'voting', 'census', 'visualizer', 'authentication' y las traducciones.

En el ámbito de la administración, se ha realizado una revisión exhaustiva del apartado destinado al administrador, centrándonos en mejorar tanto su estética como su usabilidad. Desde este panel, el administrador tiene la capacidad de crear diversos elementos del proyecto, tales como votaciones, usuarios o preguntas. Para llevar a cabo un proceso de votación, es esencial que el usuario esté registrado en el sistema y que exista una votación abierta con preguntas disponibles. El administrador puede crear un censo que vincula al usuario con la votación, permitiéndole acceder y emitir su voto. Además, el administrador tiene la facultad de cerrar una votación, impidiendo interacciones adicionales, y realizar un recuento de votos (tally). Posteriormente, los resultados de la votación pueden ser visualizados gráficamente y en tablas.

Con el objetivo de mejorar la experiencia del usuario, se ha implementado una página de bienvenida accesible desde la dirección raíz "localhost:8000". Esta página proporciona detalles sobre los censos del proyecto y, para usuarios administradores, la capacidad de agregar, editar o eliminar censos, así como importar y exportar censos en formatos CSV o XLSX. La página de bienvenida también facilita el inicio de sesión, permitiendo a los usuarios autenticarse mediante nombre de usuario o correo electrónico, con la opción de registro para nuevos usuarios. Tras iniciar sesión, los usuarios son redirigidos nuevamente a la bienvenida, donde pueden acceder a su perfil, visualizar información personal y cambiar la contraseña según sea necesario.

La página de bienvenida ahora muestra un listado de votaciones abiertas y cerradas, con botones para participar en las abiertas y visualizar los resultados de las cerradas. La presentación de los resultados se ha mejorado mediante la inclusión de gráficos de pastel y barras.

En el módulo 'voting', se ha introducido un nuevo tipo de pregunta para admitir preguntas de tipo SI/No. En el módulo 'census', se ha agregado la funcionalidad de exportar e importar censos a través de archivos CSV, accesibles desde la mencionada página de bienvenida. Además, se ha incorporado una funcionalidad que permite el voto en blanco, ofreciendo a los usuarios la opción de no responder a ciertas preguntas.

Un logro significativo ha sido la implementación de traducciones completas en inglés, español y francés en toda la aplicación, mejorando significativamente la accesibilidad para usuarios de diferentes idiomas.

El principal enfoque que hemos seguido es, como decimos, mejorar la experiencia del usuario, ya que el Decide que se nos presentaba antes era muy poco “user-friendly”. Ahora, con estos cambios, el usuario puede realizar todas las acciones que tenía planteadas para él disponibles enlazadas mediante botones desde la página base, y con algunas funciones como la del perfil, cambiar la contraseña o el voto en blanco que no estaban siquiera planteadas en un inicio y aportan una mayor comodidad al usuario de la página, y por tanto una mayor satisfacción con el producto final.

En cuanto al despliegue, se ha llevado a cabo mediante Vercel, una plataforma de desarrollo que automatiza el proceso de implementación. Vercel se configura para desplegar automáticamente la aplicación después de cada commit en una URL privada. Esta práctica garantiza que el código más reciente se encuentre en un entorno operativo, facilitando las pruebas y la verificación del correcto funcionamiento del sistema.

Vercel, en este contexto, se destaca por su capacidad para simplificar y agilizar el despliegue continuo, permitiendo que los cambios realizados por el equipo de desarrollo se reflejen de manera rápida y eficiente en la aplicación en línea.

Además, se ha integrado la herramienta Codacy como parte integral del proceso de desarrollo. Codacy realiza análisis estáticos del código para identificar posibles problemas, como mal nombramiento de variables, espacios en blanco o variables declaradas pero no utilizadas. Esta verificación adicional asegura que el código se mantenga en un estado óptimo, mejorando la calidad y facilitando la colaboración entre desarrolladores.

Codacy, como herramienta de revisión continua de código, proporciona informes detallados sobre la calidad del código, ayudando al equipo a mantener altos estándares y a identificar posibles áreas de mejora.

Este enfoque ha fortalecido la calidad del código y ha añadido una capa adicional de verificación a las pruebas realizadas por el propietario de la tarea y la revisión del encargado de la pull request.

Además, se presentan los indicadores del proyecto, detallando las contribuciones individuales de cada miembro del equipo. David Del Hoyo Carcaboso se encargó de la implementación de la votación Si/No y el despliegue en Vercel y Supabase. Alejandro Mateo Capilla se ocupó de las funcionalidades de autenticación y el perfil de usuario. Ángel Muñoz Prieto lideró la creación de la página de bienvenida y mejoras en la visualización de votaciones. Jorge Romero Limón contribuyó con la creación de la vista de la lista de censos y la funcionalidad de importar/exportar censos. Manuel Vázquez Martín lideró la traducción completa de la aplicación e implementó el registro de usuario. David Zarandieta Ortiz se encargó de la implementación de votaciones con voto en blanco y colaboró en workflows y traducciones

Durante el proyecto, nos enfrentamos a diversos desafíos, especialmente en los milestones 1 y 2, que se debieron principalmente a fallos en la organización del equipo y a la falta de una metodología clara. Estos problemas complicaron el trabajo efectivo del equipo en sus tareas. Además, después del segundo milestone, los miembros del equipo tuvieron problemas personales que impidieron trabajar en el proyecto hasta una fecha cercana al tercer milestone y la entrega final. Por ello, el equipo se vio obligado a trabajar intensamente en esta fase final del proyecto para cumplir con los plazos, logrando finalizar el proyecto a tiempo.

Cabe destacar que, a pesar de este retraso y los problemas de organización, este tramo final se llevó a cabo con el equipo habiendo establecido a lo largo de las distintas sesiones de seguimiento políticas detalladas que se describirán a lo largo de este documento. Entre estas políticas se incluye la gestión del código fuente que seguirán los miembros del equipo, así como la forma de trabajar en la gestión de incidencias y ramas en el proyecto. Además, el equipo define la política de despliegue e integración continua descrita en los apartados anteriores desde antes de comenzar esta fase de trabajo intenso. Esto asegura que, a pesar de estas jornadas intensivas, todo se realice de manera correcta y controlada, minimizando los errores que puedan aparecer desde el día uno del proyecto.

Entre esa gestión del código mencionada, se establecieron normas de codificación, estrategias de ramificación en el repositorio GitHub y políticas de mensajes de commit, asegurando la coherencia en el desarrollo del proyecto. Estas prácticas abarcan desde la denominación de identificadores hasta la estructura de mensajes de commit y las políticas de versiones, proporcionando un marco organizativo integral para el equipo.

En cuanto a la gestión de incidencias, como se verá más adelante, tenemos un documento donde recogemos los distintos sucesos que han afectado de alguna forma al curso del proyecto y se ha considerado necesario registrar para tenerlos en cuenta para no repetirlos como errores. Además dentro de cada uno se analiza el impacto que este tiene sobre el proyecto, quien es la persona afectada o responsable, y que fechas tiene tanto de cuándo ocurre como cuando debe ser resuelto o cuando vence, permitiendo así ver el problema desde una perspectiva externa que permite analizar los problemas mejor de cara a la organización del proyecto y la propia prevención de riesgos utilizando esos problemas ya conocidos.


## Visión Global del Proceso de Desarrollo
[Informe de metodología](https://github.com/davdelcar/decide-single-morancos01/blob/develop/Informe%20de%20metodolog%C3%ADa.pdf)

## Entorno de Desarrollo
Se ha programado utilizando únicamente **Visual Studio Code**.

## Ejercicio de Registro de Incidencias
La gestión de incidencias se ha realizado estableciendo
una división por áera de funcionalidad, con asignaciones
personales a dichas issues.
Para llevar a cabo la creación de issues se han definido labels que indicaban
en que módulo se iba a trabajar, como por ejemplo votación,
authenticación, etc. La finalidad de estas también ha sido
mediante la creación de labels,enhacement para la creación de una nueva
funcionalidad, para las pruebas de estas funcionalidades test,
bug cuando se han producido errores inesperados
Adicionalmente, hemos creado un registro de incidencias para 
aquellas que repercuten en el proyecto.
[Registro de Incidencias](https://github.com/davdelcar/decide-single-morancos01/blob/develop/RegistroDeIncidencias.pdf)

## Conclusiones
Uno de los principales logros ha sido la exitosa implementación de nuevas funcionalidades, las cuales han mejorado significativamente la experiencia del usuario y han añadido valor sustancial a la aplicación. La gestión de incidencias ha desempeñado un papel fundamental, asegurando la resolución oportuna de problemas y contribuyendo a un desarrollo fluido.

La estrategia de despliegue mediante Vercel ha demostrado ser eficaz, proporcionando un proceso de implementación sencillo y rápido. Esto ha permitido llevar a cabo actualizaciones y mejoras de manera ágil, asegurando una disponibilidad continua de la aplicación.

En términos de eficiencia y rendimiento, los incrementos funcionales han sido diseñados y ejecutados para mejorar la calidad y la rapidez de la aplicación.

Como trabajo a futuro se pueden añadir nuevas funcionalidades con sus test respectivos, y explorando nuevas tecnologías se puede mejorar la estrategia de despliegue.