Bienvenido a **test-recaudo wiki!**<br>

**Nombre: Juan Carlos Candelo Valencia**<br>
**Fecha: 06/Feb/2025**<br>

<img src="https://voyager.postman.com/illustration/postman-toolbox-api-platform-illustration.svg" width="30%"><br>

## Indice
[1. Historia-de-Usuario](https://github.com/jucarcan96/test-recaudo/wiki/1.-Historia-de-Usuario)

[2. Pruebas Manuales](https://github.com/jucarcan96/test-recaudo/wiki/2.-Prueba-Manual)

[3. Escenarios Gherkin](https://github.com/jucarcan96/test-recaudo/wiki/3.-Escenarios-Behavior%E2%80%90Driven-Development-(BDD))

[4. Pruebas Funcionales - Automatizadas](https://github.com/jucarcan96/test-recaudo/wiki/4.-Prueba-Funcional-con-Playwright-y-Screenplay)

[5. Pruebas de Carga y Estres](https://github.com/jucarcan96/test-recaudo/wiki/5.-Pruebas-de-Carga-y-Estr%C3%A9s)



# RETO TÉCNICO 


* Problema

El sistema debe permitir la creación de una guía con el servicio "Recaudo Contra Entrega", lo cual facilitará la gestión de los envíos para los usuarios. Al crear una guía con este servicio, el sistema debe realizar varias validaciones y guardar información relevante. En primer lugar, debe almacenar el servicio elegido, la referencia del recaudo y el valor a recaudar. La referencia no debe exceder el límite máximo de caracteres permitidos y el valor a recaudar debe estar entre $1 y $16'000.000. Además, los campos "Referencia de recaudo" y "Valor a recaudar" son obligatorios.<br>

* El sistema debe manejar los siguientes casos:
1.	Cuando un usuario envía una solicitud con los datos válidos, el sistema debe guardar correctamente toda la información (servicio, referencia y valor a recaudar).
2.	Si el campo "Referencia" excede el límite de caracteres permitido, el sistema debe mostrar un mensaje de error.
3.	Si el valor a recaudar está fuera del rango permitido (menor a $1 o mayor a $16'000.000), el sistema debe mostrar un mensaje de error.
4.	Si los campos "Referencia de recaudo" o "Valor a recaudar" están vacíos, el sistema debe mostrar un mensaje de error indicando que son obligatorios.
5.	Si el valor a recaudar está en el límite permitido (ya sea $1 o $16'000.000), el sistema debe aceptar estos valores y guardar correctamente la guía.<br>

* Escenarios Adicionales

1.	Creación de una guía con datos opcionales omitidos. 
2.	Prueba con datos límite (ej. valor a recaudar en $16'000.000 o $1). 
3.	Verificación de manejo de datos especiales (caracteres especiales en el campo "Referencia").

<img src="https://coordinadora.com/wp-content/uploads/2023/03/logo-coordinadora.svg" width="25%">