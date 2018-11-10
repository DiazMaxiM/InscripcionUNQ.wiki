# Visión

En la actualidad, las carreras de la **Comunidad de Programación Informática** (CPI) de la **Universidad Nacional de Quilmes**, al momento de la publicación de la oferta académica, habilita una encuesta a través de Google Forms donde los alumnos deben volcar su intención de inscripción a materias. El proceso implica ir llenando materia por materia cuáles son las asignaturas que aprobaron, cuáles quieren cursar en el cuatrimestre actual y cuáles son las que desean cursar en un futuro. 

Este procedimiento es un tanto tedioso ya que, por ejemplo, un alumno que está próximo a recibirse debe ingresar manualmente que aprobó, una por una, cada materia de la carrera.

Otro problema que surge utilizando estos formularios es que no se puede realizar un chequeo de superposición de horarios de las materias en las que un alumno intenta inscribirse.

Paralelamente, del lado de los Directores de las carreras, una vez creada la encuesta no puede modificarse. Esta situación puede ser conflictiva ya que durante el transcurso de la preinscripción y la inscripción propiamente dicha pueden realizarse cambios en cuanto el horario de algunas materias 

Esta es la motivación para desarrollar InscripciónUNQ.

InscripciónUNQ es una aplicación web que permite a los alumnos ingresar al sistema, visualizar cuáles materias tiene aprobadas y cuáles son las materias en las que puede inscribirse. Además, valida que las materias seleccionadas no posean superposición de horarios.

El proyecto tiene como objetivo que:
* los alumnos puedan modificar sus datos personales (por ejemplo: cuenta de e-mail) como las materias que el sistema le muestra como aprobadas,
* notificar al alumno las materias en las que se preinscribió y la franja horaria en que debe inscribirse presencialmente,
* modificar el horario de las materias de la encuesta,
* notificar al alumno en caso de que alguna materia seleccionada para cursar haya cambiado su horario para que pueda decidir si cambia su elección o la mantiene,
* notificar al alumno si el cambio de horario de una materia le supone una superposición con otra,
* en base a los resultados de la preinscripción, notificar a los Directores de las carreras si hay alumnos inscriptos en materias que no suponen problemas de cupo para descomprimir la inscripción presencial.