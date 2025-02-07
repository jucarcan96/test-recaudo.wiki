# HU – Recaudo Contra Entrega

**Titulo:** Creación guía con servicio Recaudo Contra Entrega

***

**Descripción:** Como usuario, requiero crear una guía con el servicio Recaudo Contra Entrega, para gestionar envíos de manera eficiente. Lo cual, durante el proceso el sistema debe validar y guardar la información proporcionada, asegurándose de que los datos sean correctos y cumplan con los requisitos establecidos.

***

**Criterios de Aceptación**

1.	El sistema debe almacenar correctamente el servicio seleccionado, la referencia del recaudo y el valor a recaudar y mostrar un mensaje de éxito: Guía creada correctamente.

2.	La referencia de recaudo no debe exceder el límite máximo de caracteres permitidos. Si la referencia excede el sistema debe mostrar un mensaje de error indicando: La referencia de recaudo no debe exceder el límite de caracteres permitidos.

3.	Los campos Referencia de recaudo o Valor a recaudar están vacíos, el sistema debe mostrar un mensaje de error indicando: Campo obligatorio.

4.	El sistema debe aceptar caracteres especiales en la referencia de recaudo y continuar con el proceso correctamente.

5.	Si el valor a recaudar es menor a $1 o mayor a $16'000.000, quiere decir que esta por fuera del rango permitido, por lo tanto, el sistema debe mostrar un mensaje de error indicando: El valor a recaudar debe estar entre $1 - $16'000.000

6.	Si el valor a recaudar es exactamente $1 o $16'000.000, el sistema debe aceptar y guardar correctamente la guía.

7.	En caso de omitir campos opcionales, el sistema debe permitir la creación de la guía sin errores.


## Técnicas de pruebas

### Partición de equivalencia

Clase Valida:<br>
1.	Referencia de recaudo sin exceder el límite de caracteres.
2.	Campos obligatorios diligenciados.
3.	Valor a recaudar = $500.000
