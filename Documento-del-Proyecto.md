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
Nos complace informar sobre el desarrollo exitoso del proyecto "Decide", una aplicación Django que sirve como plataforma de votación electrónica. Se han abordado y mejorado diversos módulos, entre ellos: 'voting', 'census', 'visualizer', 'authentication' y las traducciones.

Para mejorar la experiencia del usuario, se ha implementado una página de bienvenida en la dirección raíz "localhost:8000". Esta página ofrece información detallada sobre los censos del proyecto y, para usuarios con privilegios de administrador, la capacidad de añadir, editar o eliminar censos, así como la posibilidad de importar y exportar censos en formato csv o xlsx. Además, la página de bienvenida facilita el inicio de sesión, permitiendo a los usuarios autenticarse mediante nombre de usuario o correo electrónico, y la opción de registro para nuevos usuarios. Después de iniciar sesión, los usuarios son redirigidos nuevamente a la bienvenida, donde pueden acceder a su perfil, visualizar información personal y cambiar su contraseña según sea necesario.

La página de bienvenida ahora presenta un listado de votaciones abiertas y cerradas, con un botón para participar en las abiertas y visualizar los resultados de las cerradas. Se ha mejorado la presentación de resultados mediante la inclusión de gráficos de pastel y barras.

En el módulo 'voting', se ha introducido un nuevo tipo de pregunta para admitir preguntas de tipo SI/No. En el módulo 'census', se ha agregado la funcionalidad de exportar e importar censos a través de archivos CSV, accesibles desde la mencionada página de bienvenida.

Un logro significativo ha sido la implementación de traducciones completas en inglés, español y francés en toda la aplicación, mejorando la accesibilidad para usuarios de diferentes idiomas.

En cuanto al despliegue, se ha llevado a cabo mediante Vercel, configurado para implementar automáticamente tras cada commit en una URL privada para realizar pruebas y garantizar el correcto funcionamiento del sistema.

## Visión Global del Proceso de Desarrollo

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

## Conclusiones
Uno de los principales logros ha sido la exitosa implementación de nuevas funcionalidades, las cuales han mejorado significativamente la experiencia del usuario y han añadido valor sustancial a la aplicación. La gestión de incidencias ha desempeñado un papel fundamental, asegurando la resolución oportuna de problemas y contribuyendo a un desarrollo fluido.

La estrategia de despliegue mediante Vercel ha demostrado ser eficaz, proporcionando un proceso de implementación sencillo y rápido. Esto ha permitido llevar a cabo actualizaciones y mejoras de manera ágil, asegurando una disponibilidad continua de la aplicación.

En términos de eficiencia y rendimiento, los incrementos funcionales han sido diseñados y ejecutados para mejorar la calidad y la rapidez de la aplicación.

Como trabajo a futuro se pueden añadir nuevas funcionalidades con sus test respectivos, y explorando nuevas tecnologías se puede mejorar la estrategia de despliegue.