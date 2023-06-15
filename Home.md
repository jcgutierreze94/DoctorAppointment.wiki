Welcome to the DoctorAppointment wiki!

• Acerca de: El programa DoctorAppointment desarrollado en Java fue diseñado para gestionar citas medicas en un centro de salud u hospital

El programa puede hacer las siguientes tareas:
1. Registrar doctores
2. Registrar pacientes
3. Crear citas
4. Mostrar todos los doctores registrados
5. Mostrar todos los pacientes registrados
6. Mostrar todas las citas registradas


• Proyecto:

Las "java classes" creadas para poder ejecutar el programa son:
* Doctor con 3 atributos (int id, String name, String speciality) - está clase es la responsable de almacenar los datos de los doctores
* Patient con 2 atributos (int id, String name) - está clase es la responsable de almacenar los datos de los pacientes
* Appointment con 3 atributos (int id, Date appointmentDate, String motive)
* DoctorAppointmentSystem con 3 ArrayList (List<Doctor>, List<Patient>, List<Appointment>

Los metodos creados fueron los siguientes:
* authenticateUser - creado para autentificar el usuario admin que puede hacer cambios
* registerDoctor - con el uso de un Scanner nos ayuda a guardar los datos de los doctores que se typean en el programa
* registerPatient - con el uso de un Scanner nos ayuda a guardar los datos de los pacientes que se typean en el programa
* createAppointment - con el uso de un Scanner nos ayuda a guardar los datos de las citas que se typean en el programa
* listDoctors - mostrar todos los doctores registrados
* listPatients - mostrar todos los pacientes registrados
* listAppointments - mostrar todas las citas registradas
* findDoctorbyId - este metodo nos ayuda a vincular la cita con el ID del doctor
* findPatientbyId - este metodo nos ayuda a vincular la cita con el ID del paciente
* loadAppointment - este metodo funciona en conjunto con listAppointments para traer los datos del doctor, paciente y cita, con ayuda de un BufferedReader carga los datos que esten almacenados en el archivo .txt
* saveAppointment - este metodo funciona en conjunto con createAppointments para traer los datos del doctor, paciente y cita, con ayuda de un BufferedWriter guarda/escribe los datos en el archivo .txt

• Guías: 
Al inicio del programa se pedira una autentificacion.
* El usuario es: jgutierr
* El password es: Pass123


