## Índice

**Nota aclaratoria: El diseño de la aplicación en las capturas de pantalla puede variar entre perfiles. Esto no significa que la información esté desactualizada, solo debes buscar la opción correspondiente*

1. **Permisos**<br>
   1.1. [Crear un usuario](#crear-un-usuario)<br>
   1.2. [Crear un centro](#crear-un-centro)<br>
   1.3. [Permisos de gerente (crear centro)](#crear-un-centro)<br>
   1.4. [Permisos de administrativo](#permisos-de-administrativo)<br>
   1.5. [Permisos de facultativo](#permisos-de-facultativo)<br>
   1.6. [Permisos de paciente](#permisos-de-paciente)<br>
   1.7. [Permisos de personal de laboratorio](#permisos-de-personal-de-laboratorio)<br><br>

2. **Citas**<br>
   2.1 [Solictar una cita (para otro usuario)](#solicitar-una-cita-para-otro-usuario)<br>
   2.2 [Administrar citas (paciente)](#administrar-citas)<br><br>

3. **Tratamientos**<br>
   3.1 [Consultar tratamientos activos (paciente)](#consultar-tratamientos-activos)<br>
   3.2 [Consultar y modificar tratamientos](#consultar-y-modificar-tratamientos)<br><br>

4. **Informes**<br>
   4.1 [Consultar informes (paciente)]()<br>
   4.2 [Consultar informes (facultativo)]()<br>
   4.3 [Crear informe]()<br><br>

5. **Analíticas**

6. **Paneles de administración; gerente y administrativo**<br>
   6.1 [Modificar datos de un usuario]()<br><br>

7. **Varios**<br>
   7.1 [Lista de pacientes (facultativo)]()<br>
   7.2 [Notificaciones]()<br>
   7.3 [Modificar datos de mi perfil]()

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

### Permiso de personal de laboratorio
Este apartado se aplica a los siguientes usuarios: [Administrativo](#permisos-de-administrativo), [Gerente](#crear-un-centro)
   * Lo primero que debes hacer es dirigirte al apartado de `Nuevo Personal de Laboratorio` <sup>1</sup>.

   * Una vez aquí, deberás buscar el usuario y el centro al que lo quieres asignar en el formulario <sup>2</sup>.

   * Cuando estén los datos completos, pulsa el botón de `Registrar` <sup>3</sup>

![Permiso de personal de laboratorio](https://imgur.com/dj7t4E5.png)
<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;
">En futuras versiones puede no ser necesario indicar el centro.</div>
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

## Informes

## Analíticas

## Paneles de administración

## Varios