Crea un nuevo proyecto Java para acceder a MySQL usando Hibernate, le damos el nombre Hibernate. Accederemos a las tablas PREGUNTAS y RESPUESTAS del usuario QUIZIT.

Desde la pestaña Name/Type seleccionar MySQL JDBC Driver o Generic JDBC Driver

Desde la pestaña JAR List pulsamos el botón Add Jar/ZIP para localizar el conector de mysql-connector-java-5.1.22-bin.jar. Si se visualiza el driver  mysql-connector-java-5.1.0-bin.jar lo eliminaremos pulsando el botón Remove Jar/Zip

Seguimos los pasos anteriores para crear el fichero de configuración de Hibernate, escribimos los siguientes valores

Session factory name: MiConexión

Database Dialect: MySQL

Driver Class: com.mysql.jdbc.Driver

Conection URL: jdbc:mysql://localhost/QUIZIT

Default Schema: QUIZIT

Username: QUIZIT

Password: QUIZIT