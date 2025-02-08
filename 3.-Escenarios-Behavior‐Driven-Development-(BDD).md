# Escenarios

_(Aplicando Lenguaje Gherkin)_

>> * Primer escenario <br>

**Escenario: Creación exitosa de una guía con datos válidos**<br>
Dado que soy un usuario autenticado del sistema de guías<br>
Cuando envío una solicitud con el servicio "Recaudo Contra Entrega", una referencia válida y un valor dentro del rango permitido<br>
Entonces el sistema debe aceptar la solicitud y responder con un código de estado 200<br>
Y debe almacenar correctamente los datos en la base de datos.<br>

>> * Segundo escenario <br>

**Escenario: Error al exceder el límite de caracteres en la referencia**<br>
Dado que soy un usuario autenticado del sistema de guías<br>
Cuando envío una solicitud con una referencia que excede el límite de caracteres permitido<br>
Entonces el sistema debe rechazar la solicitud y responder con un código de estado 400<br>
Y debe mostrar un mensaje de error indicando el problema.<br>

>> * Tercer escenario <br>

**Escenario: Error al ingresar un valor fuera del rango permitido**<br>
Dado que soy un usuario autenticado del sistema de guías<br>
Cuando envío una solicitud con un valor menor a $1 o mayor a $16'000.000 en el campo _Valor a recaudar_<br>
Entonces el sistema debe rechazar la solicitud y responder con un código de estado 400<br>
Y debe mostrar un mensaje de error indicando que el valor está fuera del rango permitido.<br>

>> * Cuarto escenario <br>

**Escenario: Creación de guía con caracteres especiales en la referencia**<br>
Dado que soy un usuario autenticado del sistema de guías<br>
Cuando envío una solicitud con caracteres especiales en el campo _Referencia de recaudo_<br>
Entonces el sistema debe aceptar la solicitud y responder con un código de estado 200<br>
Y debe almacenar correctamente los datos en la base de datos sin errores.<br>

>> * Quinto escenario <br>

**Escenario: Error al dejar campos obligatorios vacíos**<br>
Dado que soy un usuario autenticado del sistema de guías<br>
Cuando envío una solicitud dejando vacío el campo _Referencia de recaudo_ o _Valor a recaudar_<br>
Entonces el sistema debe rechazar la solicitud y responder con un código de estado 400<br>
Y debe mostrar un mensaje de error indicando que los campos son obligatorios.<br>