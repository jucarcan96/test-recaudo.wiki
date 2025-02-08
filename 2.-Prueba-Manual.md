# Casos de Pruebas

_(Se utilizo la herramienta Postman para el testeo de la API)_

| **CP1: Solicitud con datos válidos**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud con todos los datos válidos.<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: "JC#12345"<br>Valor a recaudar: 500000<br>|
|**Resultado esperado:**<br>El sistema muestra un mensaje con el número de guía y mensaje de éxito: _Guía creada correctamente_|

* **Ejecución CP1** <br>
![Imagen2](https://github.com/user-attachments/assets/838532d3-3728-49d5-926d-6f2496077161)<br>
![Imagen3](https://github.com/user-attachments/assets/bf11a4fc-0f87-4252-b233-3b4ee96dd65c)

* **Resultado:** Entrega correcta del numero de guía, como elemento código_remision, se obtuvo una respuesta de estado 200 OK, en un tiempo de 3.16 segundos. <br>
![Imagen4](https://github.com/user-attachments/assets/58e0cac5-3a5f-4c75-8e6c-e6b7245a079e)

* Con ese numero se consulta la guía en el siguiente endpoint: https://apiv2-test.coordinadora.com/guias/cm-guias-consultas-ms/guia/ <br>
**Resultado:** correcta respuesta con la información del número de guía solicitando. Garantizando un correcto almacenamiento de los datos.<br>
![Imagen5](https://github.com/user-attachments/assets/f9741d52-0477-4807-93d8-8251d4bcf33c)

| **CP2: Referencia excede el límite de caracteres**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud con una referencia que excede el límite de caracteres permitido.<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: "RF*12345@121542326541AA4571563214789651"<br>Valor a recaudar: 500000<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _La referencia de recaudo no debe exceder el límite de caracteres permitidos_|

* **Ejecución CP2** <br>
![Imagen6](https://github.com/user-attachments/assets/a211e4c4-cdbe-4d58-9069-adce0a1d3831)

* **Resultado:** Cumple enviado el mensaje esperado y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta.<br>
![Imagen7](https://github.com/user-attachments/assets/06b5fe62-04a5-43f0-8be1-1045ae44922c)

| **CP3: Valor a recaudar fuera del rango permitido (Valor menor a $1)**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud con un valor a recaudar fuera del rango permitido. Valor menor a $1<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: "RF-5432178"<br>Valor a recaudar: 0<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _El valor a recaudar debe ser mayor a $1_|

* **Ejecución CP3** <br>
![Imagen8](https://github.com/user-attachments/assets/2db21249-9a87-40bf-8163-336949b256ed)

* **Resultado:** Cumple enviado el mensaje esperado y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta.<br>
![Imagen9](https://github.com/user-attachments/assets/2334fd4c-ab2a-42dd-89be-f381191d8bb7)

| **CP4: Valor a recaudar fuera del rango permitido (Valor mayor a $16’000.000)**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud con un valor a recaudar fuera del rango permitido. Valor mayor a $16’000.000<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: "RF-5432178"<br>Valor a recaudar: 16500000<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: "_El valor a recaudar debe menor a $16'000.000_|

* **Ejecución CP4** <br>
![Imagen10](https://github.com/user-attachments/assets/e398d71e-d920-4185-a55f-40bd81dc0f88)

* **Resultado:** No Cumple con el requerimiento (el valor a recaudar debe estar entre $1 y $16'000.000). El mensaje está indicando que el límite superior del valor del recaudo es de $500.000 y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta. __(GENERAR BUG)__<br>
![Imagen11](https://github.com/user-attachments/assets/aedceb2d-ea4c-4033-ae3f-8d7e03f810a8)

| **CP5: Campos obligatorios vacíos (Referencia de recaudo vacía)**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud sin completar los campos obligatorios<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: ""<br>Valor a recaudar: 300000<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _La referencia de recaudo es obligatoria_|

* **Ejecución CP5** <br>
![Imagen12](https://github.com/user-attachments/assets/e4ec4cc7-bcec-4d60-a56e-666406e496e3)

* **Resultado:** Cumple enviado el mensaje esperado y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta.<br>
![Imagen13](https://github.com/user-attachments/assets/877ff5b6-0d0d-4279-ba81-43837324a49b)

| **CP6: Campos obligatorios vacíos (Valor a recaudar vacío)**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud sin completar los campos obligatorios<br>|
|**Datos de entrada:**<br> nivelServicio: 22 - Recaudo Contra Entrega.<br>Referencia de recaudo: "RF9876541"<br>Valor a recaudar:""<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _El valor a recaudar es obligatorio_|

* **Ejecución CP6** <br>
![Imagen14](https://github.com/user-attachments/assets/7e9a3aef-7f00-43a8-845e-7d6f1e285453)

* **Resultado:** Cumple enviado el mensaje informando de que el campo debe ser tipo número y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta.<br>
![Imagen15](https://github.com/user-attachments/assets/85c73bc3-b856-413a-a1d8-eadefcdd71a0)

| **CP7: Campos obligatorios vacíos (Servicio)**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud sin completar los campos obligatorios<br>|
|**Datos de entrada:**<br> nivelServicio: ""<br>Referencia de recaudo: "RF9876541"<br>Valor a recaudar:400000<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _El servicio es obligatorio_|

* **Ejecución CP7** <br>
![Imagen16](https://github.com/user-attachments/assets/f5741e42-5ed4-42ac-bca1-ab0c8ae15cbb)

* **Resultado:** Cumple enviado el mensaje informando de que el campo debe ser tipo número y código estado 400 donde la solicitud no pudo realizarse debido a una sintaxis incorrecta.<br>
![Imagen17](https://github.com/user-attachments/assets/793148fd-af47-49b2-ad34-3489831040d5)

| **CP8: Nivel de Servicio diferente al de Recaudo contra entrega**<br>|
| ---------------------------------------- |
|**Descripción:**<br> El usuario envía una solicitud sin completar los campos obligatorios<br>|
|**Datos de entrada:**<br> nivelServicio: 21<br>Referencia de recaudo: "RF9876541"<br>Valor a recaudar:400000<br>|
|**Resultado esperado:**<br>Los datos no guardan y muestra un mensaje de error: _El servicio no corresponde_|

* **Ejecución CP8** <br>
![Imagen18](https://github.com/user-attachments/assets/5f584770-1109-46a3-8eb3-510addf5befb)

* **Resultado:** muestra la restricción de que no es un valor admitido y entrega los valores de servicios correspondientes, con un código de estado 400.<br>
![Imagen19](https://github.com/user-attachments/assets/093c51a0-c93e-4091-85b2-eed9a0391bac)

## Resultados

| Casos de Prueba | Estado (Pass/Fail) | Report Bug |
| :---  |:---: |:--- |
| CP1: Solicitud con datos válidos | Pass | |
| CP2: Referencia excede el límite de caracteres | Pass | |
| CP3: Valor a recaudar fuera del rango permitido (Valor menor a $1) | Pass | |
| CP4: Valor a recaudar fuera del rango permitido (Valor mayor a $16’000.000) | Fail | No cumple con el requerimiento. Solo permite como limite superior $500.000 |
| CP5: Campos obligatorios vacíos (Referencia de recaudo vacía) | Pass | |
| CP6: Campos obligatorios vacíos (Valor a recaudar vacío) | Pass | |
| CP7: Campos obligatorios vacíos (Servicio) | Pass | |
| CP8: nivel de Servicio diferente al de Recaudo contra entrega | Pass | |