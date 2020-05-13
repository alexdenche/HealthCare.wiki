# Tipos de usuario
En la aplicación HealthCare podemos encontrar los siguientes tipos de usuarios: Paciente, Administrativo, Facultativo, Personal de Laboratorio (llamado internamente laboratorio), Gerente y Admin. Algunos de ellos comparten funcionalidades, aunque no por compartirlas quiere decir que se deban usar indistintamente.

Para entender el funcionamiento de los distintos usuarios, debemos entender el funcionamiento de la base de datos. Cuando creamos un **Usuario**, estamos creando un perfil sin permisos ni acciones. Sin embargo, cuando creamos cualquier otro tipo (admin, paciente...) estamos dando acceso a ese usuario a las funciones que realizan un admin, un paciente...

Si llegado a este punto no lo entiendes, tranquilo, seguro que te queda más claro con los siguientes apartados.

# Tablas de la BBDD
La BBDD a día de hoy (13/05/2020) tiene la siguiente estructura (abrir en pestaña nueva):
![Estructura de la base de datos](https://imgur.com/qOMmojQ.png)

* Usuarios: Es la tabla central. De esta tabla salen muchas relaciones, al ser el tipo de usuario base.
* Admins: Todo usuario que esté en esta tabla será administrador del sitio, por lo que podrá dar de alta a usuarios, gerentes, administrar centros...
* Centros: Contiene los centros del sistema. Entendemos por centro cualquier lugar de trabajo, sin distinción de si es un laboratorio, un hospital, o un centro de salud. Contiene el campo **CIU_gerente** el cual corresponde al supervisor del centro, el cual tiene acciones especiales como crear **Administrativos**.
* Administrativos: Los administrativos son una de las partes esenciales de la aplicación. Son los encargados de crear **Usuarios** y, tras ello, crear **Pacientes, Facultativos y Personal de Laboratorio**
* Facultativos: Los Facultativos son todos aquellos encargados de atender citas, solicitar análisis, administrar los tratamientos de un **Paciente**... Al igual que con los centros, un Facultativo no tiene distinción de si es Médico, Enfermero o Especialista.
* Pacientes: Un paciente es aquel usuario que tiene la capacidad de solicitar citas, ver sus tratamientos, analíticas, informes...
* Laboratorio: Los usuarios con registros en esta tabla son los encargados de cumplimentar las analíticas. En esta primera versión no tiene mucha más funcionalidad, pero en un futuro es posible que si la tenga.
* Informes: Esta tabla contiene los informes que realizan los **Facultativos**. Estos informes pueden ser consultados (en algunos casos) por los pacientes.
* Especialidades: Esta tabla contiene cerca de 50 registros con las especialidades médicas reconocidas oficialmente por el Gobierno de España. [Documentación](https://www.mscbs.gob.es/profesionales/formacion/EspecialistasExtracomunitarios/Docs/EspecialidadesReconocidasEspana.pdf)
* Notificaciones: Aquí se crean notificaciones de forma automática mediante disparadores.
* Tratamientos: Contiene los tratamientos actuales y pasados de un paciente. El campo `nregistro` hace referencia al numero de registro que el Gobierno de España ha asignado a ese medicamento. [Buscador](cima.aemps.es/cima/publico/home.html). [API REST](https://sede.aemps.gob.es/docs/CIMA-REST-API_1_19.pdf).
* Citas: Como su nombre indica, las citas que un paciente tiene con un **Facultativo**. Los estados hacen referencia a Pendiente, No Asiste y Asiste, respectivamente.
* Analíticas: Aquí se guardan las analíticas que un **Facultativo** solicita, las cuales un miembro de **laboratorio** podrá actualizar.
* Episodios: Entendemos por episodio una enfermedad o caso que investigar sobre un **Paciente**. Podría decirse que es meramente organizativo.

# Funcionalidades de cada usuario
Al principio de este apartado dije que algunos usuarios comparten funcionalidades, aunque no por compartirlas quiere decir que se deban usar indistintamente. Pues bien, ahora verás el por qué. Las funcionalidades que estén escritas en cursiva significan que no han sido creadas específicamente para ese usuario, aunque la pueda usar igualmente.

* Admin: Crear Usuario, Crear Centro, *Crear Paciente*, *Crear Facultativo*, *Datos Usuario*, Administrar Centro.
* Gerente: Crear Usuario, *Nuevo Paciente*, *Nuevo Facultativo*, Gestionar Administrativos, Traslados.
* Administrativo: Crear Usuario, Administrar Usuario, Nuevo Facultativo, Nuevo Técnico de Laboratorio, Nuevo Paciente, Nueva Cita, Ver Citas.
* Facultativo: Episodios, Nuevo Tratamiento, Ver Tratamientos, Citas (de hoy), Derivación, Nuevo Informe, Historial Informes, Nueva Analítica, Historial Analítica.
* Paciente: Citas, Tratamientos, Informes
* Personal de Laboratorio:| En construcción |