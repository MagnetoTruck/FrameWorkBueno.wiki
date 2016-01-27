# Documentacion Funcionex Model #

### query ###

Recibe la consulta SQL y la guarda en la variable stmt.

### bind ###

Recibe los parametros,valores y type(null)
Y dependiendo del tipo de valor (STR,INT,NULL) le asigna un valor a type.

### execute ###

Ejecuta la sentencia previamente almacenada.

### resultSet ###

Devuelve el resultado de ejecutar la sentencia.

### single ###

Como la anterior, pero esta la usaremos si sabemos que la consulta va a devolver solo 1 registro.

### lastinsertID ###

Devuelve la ultima ID añadida.

### beginTransaction ###

Empieza una transaccion.

### endTransaction ###

Hace un commit de la transaccion.

### cancelTransaction ###

Cancela la transaccion con un rollback y vuelve al estado anterior.

### debugDumpParams ###

Devuelve la consulta depurada.