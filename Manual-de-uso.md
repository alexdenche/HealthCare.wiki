# Índice

**Nota aclaratoria: Las capturas de pantalla pueden variar entre versiones. Esto no significa que la información esté desactualizada*

1. **Permisos**
   1.1. [Crear un usuario](#crear-un-usuario)<br>
   1.2. [Crear un centro](#crear-un-centro)<br>
   1.3. [Permisos de gerente (crear centro)](#crear-un-centro)<br>
   1.4. [Permisos de administrativo](#permisos-de-administrativo)<br>
   1.5. [Permisos de facultativo](#permisos-de-facultativo)<br>
   1.6. [Permisos de paciente](#permisos-de-paciente)<br>
   1.7. [Permisos de personal de laboratorio](#permisos-de-personal-de-laboratorio)<br>

# Crear un usuario

Un usuario se puede crear desde los siguientes perfiles: Administrador, gerente y administrativo.

Tal como se explica [este apartado](https://github.com/Daext3r/HealthCare/wiki/Tipos-de-usuario-y-la-BBDD) cuando creamos un usuario no tiene permiso. Revisa los apartados 3, 4, 5 y 6 para más información.

Para crear un usuario debes dirigirte al apartado `Crear usuario` situado en el menú lateral <sup>1</sup>. Tras ello, rellena todos lso datos solicitados <sup>2</sup> y pulsa sobre el botón de la parte inferior. 

Si los datos son correctos, el usuario estará registrado. De lo contrario el sistema nos notificará el error.

![Apartado de crear usuario](https://imgur.com/gbcVvG2.png)

# Crear un centro

A diferencia de los usuarios, un centro solo puede ser creado por un usuario administrador (por defecto, solo root). Una vez hayamos [creado un usuario](#crear-un-usuario) podemos crear un centro desde el apartado `Crear centro` situado en el menu lateral <sup>1</sup>.

* Una vez en este apartado, rellenamos los datos solicitados. A la hora de indicar el gerente, podemos introducir su CIU (si lo sabemos) o de lo contrario podemos buscar por su nombre completo o una parte del nombre <sup>2</sup>.

* Si los datos son correctos, el centro se creará al pulsar el botón verde. De lo contrario el sistema nos notificará el error.

<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #856404;background-color: #fff3cd;border-color: #ffeeba;">Cuando se crea un centro, el usuario que se haya introducido en el campo 'gerente' pasará a tener los permisos del mismo.</div>

![Apartado de crear centro](https://imgur.com/z37gvMh.png)

# Permisos de administrativo

El permiso de administrativo se puede asignar desde los siguientes perfiles: [Gerente](#crear-un-centro).
* Para aplicar permisos de administrativo a un usuario, debes dirigirte al apartado `Gestionar administrativos` <sup>1</sup>.
* Tras ello, en el cuadro de búsqueda <sup>2</sup> debes introducir parte del nombre o CIU del usuario al que le quieras aplicar los permisos. Saldrá una ventana emergente, y si aceptas, el usuario tendrá los permisos correspondientes.
![Permisos de administrativo](https://imgur.com/mJvZCat.png)

* Una vez hayas añadido al administrativo, aparecerá en la lista.
![Administrativo](https://imgur.com/kUHsAZR.png)


<div style="padding: .75rem 1.25rem;border: 1px solid transparent;border-radius: .25rem;margin-bottom: 1em;color: #155724;background-color: #d4edda;border-color: #c3e6cb;">Si deseas quitarle los permisos de administrativo a ese usuario, tan solo tienes que pulsar en el botón rojo con la cruz. Simple, ¿verdad?</div>

# Permiso de facultativo
El permiso de facultativo se puede asignar desde los siguientes perfiles: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

* Para aplicar permisos de facultativo, debes dirigirte al apartado `Crear facultativo` en el menú lateral <sup>1</sup>. Al acceder a este apartado te saldrá un buscador donde debes introducir una parte del CIU o del nombre. Al seleccionarlo, te apartecerá el formulario <sup>2</sup> en el cual debes rellenar con los datos solicitados.

* Una vez rellenes los datos correctamente, el usuario será facultativo y estará trabajando en el centro que hayas indicado.
![Permiso de facultativo](https://imgur.com/WX4Kdnz.png)

# Permiso de paciente

El permiso de paciente se puede asignar desde los siguientes perfiles: Administrador, [Gerente](#crear-un-centro) y [Administrativo](#permisos-de-administrativo).

* Para aplicar estos permisos, debes dirigirte al apartado `Nuevo paciente` <sup>1</sup>. Al acceder a este apartado te saldrá un buscador donde debes introducir una parte del CIU o del nombre.

* Al seleccionarlo, te apartecerá el formulario <sup>2</sup> en el cual debes rellenar con los datos solicitados.

* Una vez rellenes los datos correctamente, se registrará al usuario como paciente. Su médico y enfermero de referencia serán los que hayas indicado en el formulario.
![Permiso de paciente](https://imgur.com/6xSVoDj.png)