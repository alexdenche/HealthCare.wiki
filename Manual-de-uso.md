## Índice

**Nota aclaratoria: El diseño de la aplicación en las capturas de pantalla puede variar entre perfiles. Esto no significa que la información esté desactualizada, solo debes buscar la opción correspondiente*

1. **Usuarios**<br>
   1.1. [Crear un usuario](#crear-un-usuario)<br>
   1.2. [Crear un centro](#crear-un-centro)<br>
   1.3. [Permisos de gerente (crear centro)](#crear-un-centro)<br>
   1.4. [Permisos de administrativo](#permisos-de-administrativo)<br>
   1.5. [Permisos de facultativo](#permisos-de-facultativo)<br>
   1.6. [Permisos de paciente](#permisos-de-paciente)<br>
   1.7. [Permisos de personal de laboratorio](#permisos-de-personal-de-laboratorio)<br>
   1.8 [Modificar datos de un usuario](#modificar-datos-de-un-usuario)<br><br>

2. **Citas**<br>
   2.1 [Solictar una cita (para otro usuario)](#solicitar-una-cita-para-otro-usuario)<br>
   2.2 [Administrar citas (paciente)](#administrar-citas)<br>
   2.3 [Atender citas (facultativo)](#atender-citas)<br><br>

3. **Tratamientos**<br>
   3.1 [Consultar tratamientos activos (paciente)](#consultar-tratamientos-activos)<br>
   3.2 [Consultar y modificar tratamientos](#consultar-y-modificar-tratamientos)<br>
   3.3 [Enfermedades](#enfermedades)<br><br>

4. **Informes**<br>
   4.1 [Consultar informes (paciente)](#consultar-informes-desde-paciente)<br>
   4.2 [Consultar informes (facultativo)](#consultar-informes-desde-facultativo)<br>
   4.3 [Crear informe](#crear-informes)<br><br>

5. **Analíticas**
   5.1 [Solicitar analíticas](#solicitar-analíticas)<br>
   5.2 [Cumplimentar analíticas](#cumplimentar-analíticas)<br>
   5.3 [Ver resultado de analíticas](#ver-resultado-de-analíticas)<br>
   5.4 [Ver historial de analíticas (perosnal de laboratorio)](#Ver-historial-de-analíticas-cumplimentadas)<br><br>

6. **Varios**<br>
   6.1 [Lista de pacientes (facultativo)](#lista-de-pacientes)<br>
   6.2 [Notificaciones](#notificaciones)<br>
   6.3 [Modificar datos de mi perfil](#modificar-datos-de-mi-perfil)

## Permisos
### Crear un usuario

Este apartado se aplica a los siguientes usuarios: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

Tal como se explica [este apartado](https://github.com/Daext3r/HealthCare/wiki/Tipos-de-usuario-y-la-BBDD) cuando creamos un usuario no tiene permiso. Revisa los apartados 3, 4, 5 y 6 para más información.

Para crear un usuario debes dirigirte al apartado `Crear usuario` situado en el menú lateral <sup>1</sup>. Tras ello, rellena todos lso datos solicitados <sup>2</sup> y pulsa sobre el botón de la parte inferior. 

Si los datos son correctos, el usuario estará registrado. De lo contrario el sistema nos notificará el error.

![Apartado de crear usuario](https://imgur.com/gbcVvG2.png)

### Crear un centro

A diferencia de los usuarios, un centro solo puede ser creado por un usuario administrador (por defecto, solo root). Una vez hayamos [creado un usuario](#crear-un-usuario) podemos crear un centro desde el apartado `Crear centro` situado en el menu lateral <sup>1</sup>.

* Una vez en este apartado, rellenamos los datos solicitados. A la hora de indicar el gerente, podemos introducir su CIU (si lo sabemos) o de lo contrario podemos buscar por su nombre completo o una parte del nombre <sup>2</sup>.

* Si los datos son correctos, el centro se creará al pulsar el botón verde. De lo contrario el sistema nos notificará el error.

<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;">Cuando se crea un centro, el usuario que se haya introducido en el campo 'gerente' pasará a tener los permisos del mismo.</div>

![Apartado de crear centro](https://imgur.com/z37gvMh.png)

### Permisos de administrativo

El permiso de administrativo se puede asignar desde los siguientes perfiles: [Gerente](#crear-un-centro).
* Para aplicar permisos de administrativo a un usuario, debes dirigirte al apartado `Gestionar administrativos` <sup>1</sup>.
* Tras ello, en el cuadro de búsqueda <sup>2</sup> debes introducir parte del nombre o CIU del usuario al que le quieras aplicar los permisos. Saldrá una ventana emergente, y si aceptas, el usuario tendrá los permisos correspondientes.
![Permisos de administrativo](https://imgur.com/mJvZCat.png)

* Una vez hayas añadido al administrativo, aparecerá en la lista <sup>3</sup>.
![Administrativo](https://imgur.com/kUHsAZR.png)


<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #155724;background-color: #d4edda;border-color: #c3e6cb;">Si deseas quitarle los permisos de administrativo a ese usuario, tan solo tienes que pulsar en el botón rojo con la cruz. Simple, ¿verdad?</div>

### Permisos de facultativo
El permiso de facultativo se puede asignar desde los siguientes perfiles: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

* Para aplicar permisos de facultativo, debes dirigirte al apartado `Crear facultativo` en el menú lateral <sup>1</sup>. Al acceder a este apartado te saldrá un buscador donde debes introducir una parte del CIU o del nombre. Al seleccionarlo, te apartecerá el formulario <sup>2</sup> en el cual debes rellenar con los datos solicitados.

* Una vez rellenes los datos correctamente, el usuario será facultativo y estará trabajando en el centro que hayas indicado.
![Permiso de facultativo](https://imgur.com/WX4Kdnz.png)

### Permisos de paciente
Este apartado se aplica a los siguientes usuarios: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

* Para aplicar estos permisos, debes dirigirte al apartado `Nuevo paciente` <sup>1</sup>. Al acceder a este apartado te saldrá un buscador donde debes introducir una parte del CIU o del nombre.

* Al seleccionarlo, te apartecerá el formulario <sup>2</sup> en el cual debes rellenar con los datos solicitados.

* Una vez rellenes los datos correctamente, se registrará al usuario como paciente. Su médico y enfermero de referencia serán los que hayas indicado en el formulario.
![Permiso de paciente](https://imgur.com/6xSVoDj.png)

### Permisos de personal de laboratorio
Este apartado se aplica a los siguientes usuarios: [Administrativo](#permisos-de-administrativo), [Gerente](#crear-un-centro)
   * Lo primero que debes hacer es dirigirte al apartado de `Nuevo Personal de Laboratorio` <sup>1</sup>.

   * Una vez aquí, deberás buscar el usuario y el centro al que lo quieres asignar en el formulario <sup>2</sup>.

   * Cuando estén los datos completos, pulsa el botón de `Registrar` <sup>3</sup>

![Permiso de personal de laboratorio](https://imgur.com/DWDk2lX.png)
<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;
">En futuras versiones es posible que no sea necesario indicar el centro.</div>

### Modificar datos de un usuario
Este apartado se aplica a los siguientes usuarios: Administrador y [Administrativo](#permisos-de-administrativo).

   * Para modificar los datos de un usuario primero debes dirigirte al apartado `Admin. usuario` del menú lateral. <sup>1</sup>

   * Tras ello nos aparecerá un buscador donde tenemos que ingresar el nombre o CIU del usuario a modificar.

   * Si se encuentra el usuario, nos saldrá el formulario <sup>2</sup> con los datos actuales. Tan solo tenemos que actualizarlos a los datos deseados y pulsar el botón verde de la parte inferior.

![Modificar datos](https://imgur.com/12PhUJ8.png)


## Citas
### Solicitar una cita para otro usuario

Este apartado se aplica a los siguientes usuarios: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

Aunque ambos tienen acceso al mismo panel, está pensado que el Administrativo solicite cita únicamente al médico y enfermero de referencia, aunque puede hacerlo a cualquier otro si así lo cree conveniente.

Por parte del facultativo, esta opción se llama `Derivación`, y está pensado que la use para solicitar cita a un especialista de cualquier rama.

   * Para realizar esta acción, debes dirigirte al apartado `Derivación` (facultativo) o desde el apartado `Citas -> Nueva Cita`<sup>1</sup> como administrativo.

   * Tras esto, debes rellenar los datos solicitados. En el momento que selecciones un usuario, te saldrá en una ventana emergente el médico y enfermero de referencia. Así tendrás de una forma más sencilla su información.

   * Cuando pulses el botón de buscar, te saldrá en una ventana emergente las 10 (como mínimo) citas más próximas.

   <div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #155724;background-color: #d4edda;border-color: #c3e6cb;">En el momento que confirmes la cita, el paciente recibirá una notificación informativa, además de poder ver el día y la hora de la cita</div>

   ![Cita ajena](https://imgur.com/rmjYWkc.png)

### Administrar citas
Este apartado se aplica a los siguientes usuarios: [Paciente](#permisos-de-paciente)

   * Lo pirmero que debe hacer el paciente es digirse al panel lateral y pulsar sobre el apartado de `Citas`<sup>1</sup>

   * Para solicitar una nueva cita, deberá hacer clic en el botón correspondiente <sup>2</sup> y rellenar los datos solicitados; el facultativo al cual desea solicitar cita, y la fecha y horas aproximada.

   * Al igual que en el apartado <i>2.1</i>, se buscarán las 10 posibles citas más próximas posible a la fecha y hora indicadas.

   * Una vez se haya confirmado la cita, podrá verla en la tabla superior <sup>3</sup>.

   * Para anular una cita, tan solo tiene que pulsar en el botón rojo correspondiente a la cita.

![Cita propia](https://imgur.com/p98xJj4.png)

<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;">Los pacientes están limitados a solo poder solicitar cita para el médico y enfermero de referencia. Para obtener una cita con cualquier otro profesional, deberá hacerlo un administrativo o médico <i>(2.1)</i></div>

### Atender citas
Este apartado se aplica a los siguientes usuarios: [Facultativos](#permisos-de-facultativo).

Los facultativos tienen un par de acciones muy sencillas para tratar las citas.

   * Para acceder a estas acciones debes dirigirte al apartado `Citas` del menú lateral <sup>1</sup>.

   * En este panel podrás ver todas las citas que tienes programadas para el día de hoy.

   * Si atiendes una cita <sup>2</sup> esta pasará a estar en la lista de pacientes. Revisa el apartado 6.1 para más información.

   * Además, con el menú desplegable <sup>3</sup> podrás ajustar el estado de la cita entre: Pendiente, Asistido o No Asistido

   ![Anteder citas](https://imgur.com/8QwQSki.png)

   <div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #155724;background-color: #d4edda;border-color: #c3e6cb;">El estado de las citas es meramente informativo, por el momento no tiene ninguna utilidad real. En un futuro puede que se use para realizar estadísticas</div>


## Tratamientos
### Consultar tratamientos activos

Este apartado se aplica a los siguientes usuarios: [Paciente](#permisos-de-paciente).

   * Para consultar los tratamientos activos, debes pulsar sobre el apartado `Tratamientos`<sup>1</sup> en el menú lateral.

   * Tras ello nos aparecerá en el panel <sup>2</sup> los tratamientos que tenemos asignados actualmente+

   * Si hacemos clic en el tratamiento, nos saldrá una ventana con la información del tratamiento.


![Tratamientos](https://imgur.com/AedfniJ.png)
![Info tratamiento](https://imgur.com/jkYebOn.png)


### Consultar y modificar tratamientos

Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo).

   * Un facultativo puede añadir, tratamientos desde el apartado `Tratamientos -> Nuevo tratamiento` <sup>1</sup>.

   * Al entrar en este apartado, le aparecerá un pequeño formulario que debe rellenar <sup>2</sup>

   * Haciendo clic en el botón de `Nueva toma` <sup>3</sup> podrá añadir una toma del medicamento a una hora concreta y la dosis correspondiente a esa hora. Si se equivoca añadiendo tomas de más, puede eliminarla pulsando en el botón rojo con la 'x'.

![Agregar tratamientos](https://imgur.com/T46w2jS.png)

   **Nota: Actualmente no existe la posibilidad de modificar un tratamiento. En su lugar, se debe eliminar y volver a crear*

   * Para eliminar un tratamiento el proceso es bastante sencillo; simplemente hay que dirigirse al apartado `Tratamientos -> Ver tratamientos`<sup>1</sup> y eliminar el tratamiento deseado pulsando en el botón rojo <sup>2</sup>.

   ![Eliminar tratamiento](https://imgur.com/r9hYpAL.png)

### Enfermedades
   Como soporte al punto anterior, existe un apartado de Enfermedades donde se puede escribir las enfermedades conocidas de un paciente. Es recomendable echarle un ojo antes de recetar ninguna medicación.

   * Dirígete al apartado de `Enfermedades` en el menú lateral.

   * Pulsa en el botón de `Añadir enfermedad`para agregar una enfermedad conocida a la lista.
   
   * Para quitar una enfermedad basta con pulsar el botón rojo con la papelera.

   ![Enfermedaes](https://imgur.com/4um2TIN.png)
## Informes
### Consultar informes desde paciente
Este apartado se aplica a los siguientes usuarios: [Paciente](#permisos-de-paciente)

   * Para consultar los informes de un paciente, debes dirigirte al apartado `Informes` en el menú lateral
   
   * Puedes usar los filtros de búsqueda <sup>2</sup> para filtrar entre todos los informes de un paciente.

   * Todos los informes que coincidan con los filtros, serán mostrados en la lista <sup>3</sup>

![Consultar informes desde paciente](https://imgur.com/tdRsnK4.png)


### Consultar informes desde facultativo
Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo). Además es necesario revisar el apartado 6.1 [Lista de pacientes](#lista-de-paciente)

   * Para consultar los informes de un paciente, debes dirigirte al apartado `Hist. Informes` en el menú lateral
   
   * Después tendrás que seleccionar un paciente en la parte superior. Revisa el apartado 6.1 para más información.
   
   * Con el paciente seleccionado, puedes usar los filtros de búsqueda <sup>2</sup> para filtrar entre todos los informes de un paciente.

   * Todos los informes que coincidan con los filtros, serán mostrados en la lista <sup>3</sup>

![Consultar informes desde facultativo](https://imgur.com/NjxY9Do.png)


### Crear informes
Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo). Además es necesario revisar el apartado 6.1 [Lista de pacientes](#lista-de-paciente)

   * Primero, debes dirigirte al apartado de `Nuevo Informe` <sup>1</sup> en el menú lateral.

   * Después tendrás que seleccionar un paciente en la parte superior. Revisa el apartado 6.1 para más información.

   * A continuación, puedes seleccionar un episodio del paciente <sup>2</sup> (si se diera el caso) o seleccionar la opción `Ninguno`.

   * También puedes marcar el informe como privado <sup>4</sup>. En caso de hacerlo, este informe solo podrá ser leído por facultativos, el paciente no tendrá acceso.

   * Por último, solo te queda rellenar el contenido del informe <sup>5</sup> y guardarlo <sup>3</sup>

![Crear informes](https://imgur.com/JVvIrG2.png)

<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;">Ten en cuenta que los informes no se pueden modificar.</div>

## Analíticas

### Solicitar analíticas
 Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo).
 * Para solicitar una analítica debes dirigirte al apartado `Nueva Analítica` del menú lateral <sup>1</sup>.

 * Después tendrás que seleccionar un paciente en la parte superior. Revisa el apartado 6.1 para más información.

 * Tras ello, puedes expandir las categorías del menú de pruebas <sup>2</sup> y arrastrar las pruebas deseadas al cuadro de la derecha <sup>3</sup>.

* Una vez hayas terminado, puedes enviar la analítica pulsando el botón <sup>4</sup>

* Para terminar, te aparecerá un mensaje indicándote el número de analítica. Este numero deberá ser proporcionado a un personal de laboratorio para que acepte la solicitud de analítica

![Solicitar analítica](https://imgur.com/p5P1p1K.png)
### Cumplimentar analíticas
 Este apartado se aplica a los siguientes usuarios: [Personal de laboratorio](#permisos-de-personal-de-laboratorio).

* Primero, debes atender la analítica. Para ello deberás ingresar en el formulario <sup>2</sup> del apartado `Atender analíticas`<sup>1</sup> la ID de la analítica.

![Atender analítica](https://imgur.com/BWk2VoU.png)


* Tras ello la analítica aparecerá en la lista de analíticas atendidas <sup>2</sup> del apartado `Analíticas atendidas`<sup>1</sup>. Para rellenarla, debes pulsar el botón con el lápiz <sup>3</sup>. Si quieres terminarla y cerrarla, deberás pulsar el botón del candado <sup>4</sup>. Al hacerlo, te solicitará una confirmación de la acción y además podrás ingresar alguna observación que deseas que el personal pueda ver.
 
 ![Lista de analiticas](https://imgur.com/JDcSaaQ.png)


* Cuando le des al lapiz, te saldrán las pruebas solicitadas y un campo de texto donde puedes ingresar el valor deseado. Puedes guardar los cambios tantas veces como desees.

 ![Rellenar analitica](https://imgur.com/W82eyfV.png)

### Ver resultado de analíticas
 Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo).
   * Primero, debes dirigirte al apartado `Hist. Analíticas` en el menú lateral <sup>1</sup>

    * Después tendrás que seleccionar un paciente en la parte superior. Revisa el apartado 6.1 para más información.

    * Tras ello, podrás ver las analíticas de ese paciente <sup>2</sup>.

    * Podrás ver los resultados pinchando en el botón del ojo de la analítica deseada.

![Resultados de analíticas](https://imgur.com/skexSCo.png)

<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;"> Las analíticas marcadas como <i>No terminada</i> indican que los resultados pueden no ser concluyentes, aunque es posible que el personal de laboratorio ya haya escrito algunos datos.</div>

### Ver historial de analíticas cumplimentadas
 Este apartado se aplica a los siguientes usuarios: [Personal de laboratorio](#permisos-de-personal-de-laboratorio).

 * Los miembros de un laboratorio tienen la posibilidad de ver el historial de las analíticas que ellos han cumplimentado. Para ello deben dirijirse a la opción `Historial analíticas` en el menú lateral <sup>1</sup>.

 * En el panel <sup>2</sup> aparecerán todas las analíticas cumplimentadas ordenadas por orden cronológico. Haciendo clic en el ojo podrán ver los detalles de las pruebas realizadas en esa analítica.
 
![Historial](https://imgur.com/EKdqZMZ.png)

## Varios
### Lista de pacientes
 Este apartado se aplica a los siguientes usuarios: [Facultativo](#permisos-de-facultativo).

 La lista de pacientes es una herramienta que los facultativos tienen a su disposición con el fin de atender a varios pacientes de forma simultánea. Su uso es muy sencillo:

   * En los apartados en los que se pueda usar esta herramienta, aparecerá en la barra superior algo parecido a esto:
   
   ![Imagen](https://imgur.com/N68FQUX.png)

   * El usuario marcado en azul, es el que estamos atendiendo en este momento. Podemos cambiar de usuario simplemente haciendo clic en el usuario al que queremos cambiar.

   * Para atender a un paciente tenemos dos vias; podemos o bien hacer clic en el `+` y aparecerá un cuadro de búsqueda en el que debemos introducir el nombre o el CIU. Otra opción es, desde el apartado `Citas`, hacer clic en el botón de `Atender`:
   ![Atender desde cita](https://imgur.com/oUTclXA.png)

   * Para quitar a un paciente de esta lista, solo tienes que hacer clic en la `X` correspondiente, y automáticamente se seleccionará otro usuario.

### Notificaciones

Este apartado se aplica a los siguientes usaurios: Todos.

Las notificaciones son una parte importante de la aplicación, ya que permiten a los usuarios saber datos relacionados a su cuenta. Estos datos pueden ser una anulación de cita o una solicitud de análisis entre varios.

   * Para leer las notificaciones debes dirigirte al menú superior y pasar el ratón por encima.

   ![](https://imgur.com/2BowA7K.png)

   * Si hay notificaciones, se abrirá un menú desplegable en el cual podemos seleccionar una notificación para verla en detalle

   ![](https://imgur.com/pzPaRfH.png)<br>
   <div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;">
En el momento de leer una notificación se borra, ya que el tipo de notificaciones que salen en la aplicación, no necesitan de un historial, como lo puede necesitar una red social.</div>

### Modificar datos de mi perfil
Los datos que un usuario normal puede modificar sobre su perfil son unos pocos, debido a motivos obvios de seguridad. No tiene sentido que un simple usuario modifique su DNI, o su nombre.

   * Para modificar los datos de tu perfil, debes dirigirte al apartado `Mi perfil` del menú superior

   ![Mi perfil](https://imgur.com/yCf4fll.png)

   * Haciendo clic en esa opción, se abrirá una ventana donde puedes escribir los nuevos datos

   ![](https://imgur.com/cwjaRaH.png)

   <div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #155724;background-color: #d4edda;border-color: #c3e6cb;">Por el momento la única forma de cambiar la foto de perfil es desde este apartado.</div>