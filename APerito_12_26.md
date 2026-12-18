# Suite de Casos de Prueba - Peritoya - Autogestión de Inspección (HU_001 a HU_027)

> Casos ordenados según el flujo de ejecución recomendado para la regresión en DEV.
> Usuarios (U1 a U4, U-BLOQUEO), placas (P-...) y códigos (C-...) son alias de datos de prueba definidos con desarrollo.

---

## 1. HU_001 - Pantalla de Inicio

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-001** | HU_001 | Pantalla de inicio y restricción a celulares | Flujo principal | 1. En el celular, abrir la URL y observar el banner durante 90 segundos.<br>2. Dar clic en 'Crear cuenta' y luego en 'Ya tengo cuenta'.<br>3. Repetir los clics desde un computador. | En el celular se muestran el banner (cambia cada 30 s), el texto principal, los dos botones y 'Un producto de asisya'. Los botones abren 'Crea tu cuenta' e 'Inicia sesión'. En el computador los botones muestran una alerta de dispositivo no autorizado y no dejan continuar. |

---

## 2. HU_002 - Crear Cuenta

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-002** | HU_002 | Crear cuenta y recibir el código | Flujo principal | 1. Revisar 'Crea tu cuenta' y abrir los modales de Términos y de Tratamiento de datos.<br>2. Dejar un campo vacío y revisar el botón de envío.<br>3. Completar los datos, marcar los checks, elegir correo y enviar. | Se muestran todos los campos, los checks y las opciones de envío con los datos ingresados. Los modales muestran sus textos. Con un campo vacío el botón está inhabilitado. Al enviar llega el código y se abre 'Verifica tu correo electrónico'. |
| **CP-003** | HU_002 | Validaciones del registro y documento duplicado | Validación de campo | 1. Probar los límites: nombre >50, documento >12, celular con letras o >12, correo sin '@' o sin '.'.<br>2. Registrarse con el documento de U1. | Los campos respetan sus límites y el correo inválido es rechazado. Con el documento ya registrado no se crea la cuenta y se informa que el cliente ya existe. |

---

## 3. HU_003 - Iniciar Sesión

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-004** | HU_003 | Iniciar sesión por correo y por SMS | Flujo principal | 1. Dar clic en 'Ya tengo cuenta' y revisar la pantalla 'Inicia sesión'.<br>2. Elegir 'Por correo electrónico', escribir el correo y enviar el código.<br>3. Volver y repetir con 'Por mensaje de texto (SMS)'. | Se muestran las dos opciones de envío (solo una seleccionable). Con correo llega el código y se abre 'Verifica tu correo electrónico'. Con SMS se muestra el indicativo (+57 por defecto), llega el código y se abre 'Verifica tu celular'. |
| **CP-005** | HU_003 | Correo o celular no registrado | Excepción | 1. Intentar enviar el código a un correo no registrado.<br>2. Repetir con un celular no registrado.<br>3. Dar clic en 'Volver al inicio'. | No se envía código y se muestra un mensaje de credencial inválida. 'Volver al inicio' permite ingresar otro dato o crear una cuenta. |

---

## 4. HU_004 - Código de Verificación (OTP)

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-006** | HU_004 | Pantalla de verificación del código | Flujo principal | 1. Revisar la pantalla.<br>2. Intentar escribir letras y luego ingresar 5 y 6 dígitos.<br>3. Esperar a que termine el conteo de reenvío. | Se muestran el correo o celular enmascarado, 'Vence en 5 minutos' y 6 campos que solo aceptan números. 'Verificar' se habilita solo con los 6 dígitos. 'Reenviar código' se habilita al terminar el conteo de 45 s. |
| **CP-007** | HU_004 | Código correcto y uso único | Flujo principal | 1. Ingresar el código correcto y verificar.<br>2. Cerrar sesión e intentar ingresar con el mismo código. | Con el código correcto se abre 'Planes'. El código ya usado es rechazado. |
| **CP-008** | HU_004 | Bloqueo al tercer código erróneo | Excepción | Con U-BLOQUEO, ingresar un código incorrecto tres veces seguidas. | En los dos primeros intentos se informa que el código no es válido. Al tercero se bloquea temporalmente el acceso, se regresa al inicio y se muestra un mensaje de bloqueo. |
| **CP-009** | HU_004 | Código vencido y reenvío | Excepción | 1. Ingresar el código después de 5 minutos.<br>2. Dar clic en 'Reenviar código'.<br>3. Probar el código anterior y luego el nuevo. | El código vencido es rechazado. Llega un código nuevo por el mismo canal: el anterior queda invalidado y el nuevo permite el ingreso. |

---

## 5. HU_005 - Correo y SMS del Código

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-010** | HU_005 | Contenido del correo y del SMS con el código | Flujo principal | Solicitar el código por correo y luego por SMS, y revisar ambos mensajes. | El correo tiene el asunto 'Código de verificación en herramienta de Autoinspección', el saludo con el nombre, el código, la vigencia de 5 minutos, el aviso de seguridad y el footer de Peritoya. El SMS indica el código, su vigencia de 5 minutos y que no debe compartirse. |

---

## 6. HU_006 - Planes

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-011** | HU_006 | Pantalla 'Planes' y selección del plan | Flujo principal | 1. Revisar la pantalla e intentar continuar sin elegir plan.<br>2. Seleccionar 'Básica' y luego 'Completa'. | Se muestran '1 de 3', las tarjetas 'Básica' y 'Completa' (con 'Más completa') y 'Total a pagar'. Sin plan, 'Continuar al pago' está inhabilitado. Solo un plan queda seleccionado (marco naranja), el total muestra su valor y el botón se habilita. |
| **CP-012** | HU_006 | Continuar a 'Confirma tu compra' | Flujo principal | Con un plan seleccionado, dar clic en 'Continuar al pago'. | Se muestra un indicador de carga y se abre 'Confirma tu compra' con el plan elegido y valores coherentes (valor, IVA 19% y Total). |

---

## 7. HU_008 - Confirma tu Compra y Pagar

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-013** | HU_008 | Resumen de compra y cálculo del IVA | Validación de campo | 1. Con el plan Básica, revisar el resumen en 'Confirma tu compra'.<br>2. Validar IVA (19%) y Total.<br>3. Repetir con el plan Completa. | Se muestran el indicador '2 de 3', 'Tengo un código' y las etiquetas de Wompi. Valor del plan, IVA y Total son correctos, y el botón 'Pagar <<Total>>' está habilitado desde el ingreso. |
| **CP-014** | HU_008 | Datos de facturación | Validación de campo | 1. Revisar la sección 'Datos de facturación'.<br>2. Probar los límites: nombre con números o >50, teléfono con letras o >12, documento >12, dirección >50, correo inválido.<br>3. Elegir un departamento y revisar 'Ciudad'.<br>4. Dejar vacío un campo obligatorio y dar clic en 'Pagar'. | Se muestran los 8 campos ('Tipo de documento' con CC, CE, NIT y PA). Los campos respetan sus límites, 'Ciudad' solo lista las del departamento elegido y, con un obligatorio vacío, no se redirige a Wompi. |
| **CP-015** | HU_008 | Pago aprobado y correo de confirmación | Flujo principal | 1. Pagar con tarjeta aprobada del sandbox de Wompi.<br>2. Revisar el correo.<br>3. Repetir con PSE y Nequi. | Se genera una referencia única PY-XXXXXXXX, se muestra 'Pago aprobado' con el valor igual al Total y llega un correo con la referencia, el aviso de 7 días y la factura. El resultado es igual con PSE y Nequi. |
| **CP-016** | HU_008 | Pago rechazado y reintento | Excepción | 1. Pagar con tarjeta declinada.<br>2. Reintentar con tarjeta aprobada. | Se informa que el pago no fue procesado, no se cobra ni se habilita el plan y la orden se conserva. El reintento no exige volver a elegir el plan y queda un solo cobro. |
| **CP-017** | HU_008 | Pago pendiente por más de 2 minutos | Excepción | 1. Dejar una transacción PSE o Nequi pendiente más de 2 minutos.<br>2. Intentar pagar de nuevo la misma orden.<br>3. Resolver la transacción en el sandbox. | Se muestra 'Estamos confirmando tu pago con la entidad financiera', no se permite un segundo pago con la misma referencia y el resultado se notifica por correo o SMS. |
| **CP-018** | HU_008 | Pasarela de pagos sin respuesta | Excepción | Con la caída de la pasarela simulada, dar clic en 'Pagar'. | Se muestra el mensaje de que no es posible conectar con la pasarela y no se realiza ningún cobro. |
| **CP-019** | HU_008 | Doble clic en 'Pagar' y referencia única | Excepción | Dar doble clic rápido en 'Pagar' y comparar la referencia con otra compra. | Se genera una sola transacción y un solo cobro. Cada compra tiene una referencia distinta. |

---

## 8. HU_009 - Código de Descuento

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-020** | HU_009 | Aplicar código porcentual | Flujo principal | 1. Abrir 'Tengo un código'.<br>2. Dar clic en 'Usar' en el cupón C-PORC50 (50%) y en 'Aplicar código'. | 'Usar' copia el código en el campo. El resumen muestra el descuento, el subtotal con descuento, el IVA recalculado y el nuevo Total (ej. plan $76.950 → Total $45.785,25), junto con el cuadro verde '<<Código>> aplicado'. |
| **CP-021** | HU_009 | Aplicar código de valor nominal | Flujo principal | Aplicar el código C-NOM50K ($50.000) sobre un plan de $76.950. | Subtotal $26.950, IVA $5.120,5 y Total $32.070,5, reflejados en el botón 'Pagar'. |
| **CP-022** | HU_009 | Código del 100% o mayor y 'Continuar sin costo' | Flujo principal | 1. Aplicar C-100 y dar clic en 'Continuar sin costo'.<br>2. Revisar el correo.<br>3. En otra compra, aplicar C-MAYOR. | Con C-100 los valores quedan en 0, no se redirige a Wompi, se muestra 'Código aplicado' y llega el correo con la factura. Con C-MAYOR el Total queda en 0 (nunca negativo). |
| **CP-023** | HU_009 | Códigos que no aplican | Excepción | Aplicar C-VENCIDO, un código inexistente y C-CERO. | En los tres casos se informa que no se aplicará descuento y el resumen conserva los valores originales. |
| **CP-024** | HU_009 | Quitar el código aplicado | Flujo principal | 1. Aplicar C-PORC50 y quitarlo con la caneca.<br>2. Aplicar C-100 y dar clic en 'Quitar'. | Se elimina el descuento y los valores y el botón vuelven a su estado original ('Pagar <<Valor>>'). |
| **CP-025** | HU_009 | Reglas del campo 'Código' y un código por compra | Validación de campo | 1. Ingresar más de 10 caracteres y caracteres especiales.<br>2. Aplicar C-PORC50 y luego C-NOM50K. | El campo solo acepta letras y números hasta la longitud máxima. Los descuentos no se acumulan: solo queda un código aplicado. |

---

## 9. HU_010 - Resultado del Pago

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-026** | HU_010 | Pantalla 'Pago aprobado' | Flujo principal | 1. Revisar la pantalla tras un pago aprobado.<br>2. Probar 'Agrega tu vehículo' y 'Hacerlo más tarde'.<br>3. Ir al detalle del vehículo. | Se muestra 'Pago aprobado' con referencia, medio, fecha y total, y el plazo de 7 días. Los botones llevan a la consulta de placa y al inicio. El detalle muestra la tarjeta 'Tienes una Autoinspección'. |
| **CP-027** | HU_010 | Pantalla 'Código aplicado' | Flujo principal | Revisar la pantalla tras 'Continuar sin costo' y dar clic en 'Agrega tu vehículo'. | Se muestra 'Código aplicado' con medio de pago 'Código promocional' y la fecha de redención. El botón abre la consulta de placa. |
| **CP-028** | HU_010 | Pantalla 'Tu pago no fue aprobado' | Excepción | 1. Revisar la pantalla tras un pago rechazado.<br>2. Probar 'Intentar de nuevo' y 'Volver al inicio'.<br>3. Revisar el detalle del vehículo. | Se muestran la X roja, el mensaje de que no se hizo ningún cobro y la ayuda por WhatsApp. Los botones llevan a 'Confirma tu compra' y al inicio. El detalle no muestra la tarjeta de autoinspección. |
| **CP-029** | HU_010 | Pantalla 'Confirmando tu pago' | Excepción | Revisar la pantalla con una transacción pendiente y dar clic en 'Ir al inicio'. | Se muestra el reloj amarillo con 'Confirmando tu pago' y la fecha del clic en 'Pagar'. El botón lleva al inicio. |

---

## 10. HU_011 - Menú de Inicio sin Vehículos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-030** | HU_011 | Menú de inicio sin vehículos | Flujo principal | 1. Ir al menú de inicio (ej. con 'Hacerlo más tarde' en 'Pago aprobado').<br>2. Observar la animación durante 45 segundos.<br>3. Dar clic en '+ Agregar vehículo'. | Se muestran 'Aún no tienes vehículos registrados', la animación (cambia de vehículo cada ~15 s), el texto del RUNT y la barra inferior con 'Inicio' resaltado. El botón abre 'Agregar vehículo'. |

---

## 11. HU_012 - Agregar Vehículo (RUNT y OCR)

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-031** | HU_012 | Registro de vehículo con datos completos en RUNT | Flujo principal | 1. Consultar la placa P-COMPLETA en RUNT.<br>2. Revisar la información y dar clic en 'Guardar vehículo'.<br>3. Ir a 'Vehículos'. | Se muestra 'Encontramos tu vehículo en el RUNT' con imagen y todos los datos coincidentes con el RUNT (VIN con solo 6 caracteres visibles). Al guardar se notifica el éxito, se abre el detalle y el vehículo aparece en 'Mis vehículos'. |
| **CP-032** | HU_012 | Salir sin registrar ('<' y 'No es mi carro') | Flujo alterno | 1. Consultar una placa y dar clic en 'No es mi carro'.<br>2. Dar clic en '<'. | 'No es mi carro' regresa a la consulta de placa y '<' regresa a 'Mis vehículos'. No se registra ningún vehículo. |
| **CP-033** | HU_012 | Placas no permitidas o inexistentes | Excepción | Consultar las placas P-MOTO, P-PESADO y P-NOEXISTE. | Moto y pesado se rechazan indicando que solo se aceptan vehículos livianos. La placa inexistente se informa como no encontrada. Ninguna se registra. |
| **CP-034** | HU_012 | Registro de placa ya registrada | Excepción | Desde '+ Agregar otro vehículo', consultar y guardar nuevamente P-COMPLETA. | El sistema no duplica el vehículo e informa que ya está registrado. |
| **CP-035** | HU_012 | Vehículo con datos incompletos y 'Hacerlo después' | Flujo principal | 1. Consultar la placa P-INCOMPLETA.<br>2. Dar clic en 'Hacerlo después'. | Se muestra 'Faltan <<#>> datos de tu vehículo' con la cantidad y los campos faltantes correctos. 'Hacerlo después' abre el detalle con el aviso 'Faltan datos de tu vehículo'. |
| **CP-036** | HU_012 | Completar datos con foto de licencia (OCR) | Flujo principal | 1. Dar clic en 'Completar datos' y aceptar el permiso de cámara.<br>2. Capturar el frente de la licencia.<br>3. Guardar el vehículo. | Se completan los campos faltantes con el ícono 'Leído de tu licencia de tránsito' y se confirma que la placa coincide. Al guardar, el detalle ya no muestra el aviso de datos faltantes. |
| **CP-037** | HU_012 | Foto de licencia no válida | Excepción | Capturar el reverso de la licencia y luego el frente con reflejo o poca luz. | Se muestra 'No pudimos leer el frente de tu licencia...' con las opciones 'Intentar de nuevo' (reactiva la cámara) y 'Hacerlo después'. No se completa ningún dato. |

---

## 12. HU_013 - Detalle del Vehículo

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-038** | HU_013 | Acceso y elementos del detalle | Flujo principal | 1. Desde 'Vehículos', abrir el detalle de un vehículo.<br>2. Revisar la pantalla y dar clic en '<'. | Se abre el vehículo correcto con placa, imagen, datos principales, botón 'Autoinspección', documentos (SOAT y Técnico Mecánica con vencimiento) y pestañas 'Historial' y 'Datos RUNT'. '<' regresa a 'Mis vehículos'. |
| **CP-039** | HU_013 | Detalle de usuario sin plan | Flujo principal | Con U2, revisar el detalle y dar clic en 'Autoinspección'. | No aparece la tarjeta 'Tienes una Autoinspección', el historial indica que no hay autoinspecciones y el botón lleva a 'Planes'. |
| **CP-040** | HU_013 | Detalle de usuario con plan | Flujo principal | Con U3, revisar la tarjeta 'Tienes una Autoinspección' y dar clic en '>' y en 'Autoinspección'. | La tarjeta indica 'Realízala antes del <<fecha de compra + 7 días>>' y ambos accesos llevan a 'Antes de empezar'. |
| **CP-041** | HU_013 | Aviso 'Faltan datos de tu vehículo' | Flujo alterno | Abrir el detalle de P-INCOMPLETA (dar clic en el aviso y en su '>') y luego el de P-COMPLETA. | P-INCOMPLETA muestra el aviso y ambos clics abren la captura de licencia. P-COMPLETA no muestra el aviso. |
| **CP-042** | HU_013 | Pestañas 'Historial' y 'Datos RUNT' | Flujo principal | 1. En 'Historial', abrir una autoinspección (por '>' y por nombre del plan).<br>2. Abrir 'Datos RUNT'. | El historial lista plan, fecha y resultado, y ambos accesos abren el informe. 'Datos RUNT' muestra la fecha de consulta, los indicadores de estado y todos los campos (VIN con 6 caracteres y licencia con 4 dígitos visibles). |

---

## 13. HU_018 - Antes de Empezar

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-043** | HU_018 | Acceso, contenido e inicio | Flujo principal | 1. Ingresar desde 'Autoinspección', desde la tarjeta y desde su '>'.<br>2. Revisar el contenido y dar clic en las recomendaciones.<br>3. Dar clic en 'Estoy listo, empezar'. | Las tres vías abren 'Antes de empezar'. El tiempo estimado y la cantidad de fotos coinciden con el plan, se muestran las 5 recomendaciones (sin acción al dar clic) y el botón abre 'Tu autoinspección'. |
| **CP-044** | HU_018 | Plan vencido (más de 7 días) | Excepción | Con un plan comprado hace más de 7 días, dar clic en 'Autoinspección'. | Se muestra un mensaje indicando que no puede ingresar y que debe adquirir un nuevo servicio. |

---

## 14. HU_020 - Iniciar Autoinspección

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-045** | HU_020 | Inicio de la autoinspección: secciones y licencia | Flujo principal | 1. Dar clic en 'Estoy listo, empezar' y aceptar cámara y ubicación.<br>2. Dar clic en 'Empezar con Identificación'.<br>3. Tomar la foto del frente de la licencia. | Los permisos se piden la primera vez. Se ven la placa y las 5 secciones, con solo 'Identificación' habilitada. Tras la foto de la licencia (1 de 2) se pasa a la del VIN (2 de 2). |
| **CP-046** | HU_020 | Capturar el VIN y validar contra el RUNT | Flujo principal | 1. Dar clic en 'Abrir cámara'.<br>2. Tomar la foto con el VIN fuera del marco.<br>3. Tomarla con el VIN centrado. | Se muestran el ejemplo, las recomendaciones y 'Qué revisa la IA', y la captura registra fecha, hora y ubicación. Con el VIN fuera del marco se pide repetir la foto. Centrado, se valida contra RUNT y licencia y se abre 'Exterior'. |

---

## 15. HU_021 - Saltar esta Foto

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-047** | HU_021 | Saltar la foto del VIN | Flujo alterno | 1. Dar clic en 'No encuentro el VIN en el vehículo'.<br>2. Elegir un motivo y dar clic en 'Saltar esta foto'.<br>3. En 'Revisa tus fotos', abrir Identificación. | El modal muestra 3 motivos, el aviso de buscar en el marco de la puerta y los botones 'Saltar esta foto' y 'Volver a la cámara'. Se abre 'Revisa tus fotos' con el conteo y el VIN aparece como 'Saltado'. |

---

## 16. HU_022 - Sugerencias de Fotos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-048** | HU_022 | Sugerencias antes de cada foto | Flujo principal | 1. Revisar las sugerencias de 'Frontal'.<br>2. Comparar una foto por sección (Exterior, Llantas, Interior y Motor) con la tabla de la HU.<br>3. Dar clic en 'Abrir cámara'. | Se ven el conteo, el ejemplo 'Así debe verse', la posición, las sugerencias y 'Qué revisa la IA en esta foto', según la tabla de la HU. 'Abrir cámara' abre la captura de esa posición. |

---

## 17. HU_023 - Captura de Fotos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-049** | HU_023 | Capturar una foto válida | Flujo principal | 1. Revisar la pantalla de captura y probar 'Rayo' y '?'.<br>2. Tomar la foto Frontal según las sugerencias.<br>3. Dar clic en 'Siguiente foto'. | 'Rayo' enciende la linterna y '?' abre la ayuda. Tras 'Revisando tu foto con IA' aparece '¡Foto validada!', y 'Siguiente foto' abre las sugerencias de la siguiente posición. |
| **CP-050** | HU_023 | Rechazo de fotos por calidad | Excepción | Tomar fotos movidas, con el vehículo cortado, con una vista distinta a la pedida y con una persona delante (o de una pantalla). | Cada foto se rechaza con su mensaje (borrosa, vehículo cortado, vista que no corresponde, objetos tapando) y se abre 'Tomemos la foto otra vez' con 'Ver ejemplo de la foto'. |
| **CP-051** | HU_023 | Vehículo distinto y análisis demorado | Excepción | 1. Tomar la foto de otro vehículo.<br>2. Con demora simulada, tomar una foto válida y esperar más de 30 segundos. | La foto del otro vehículo se rechaza porque no coincide con el RUNT. Con la demora aparece 'Seguimos revisando tu foto', con opción de seguir o esperar. |
| **CP-052** | HU_023 | Plazo de 7 días y fotos en días distintos | Excepción | 1. Con plan vencido, intentar entrar a la autoinspección.<br>2. Con otro usuario, continuar la captura en un día diferente. | Con plan vencido se informa que no puede ingresar y debe adquirir un nuevo servicio. En días distintos se aplica la regla definida por negocio. |

---

## 18. HU_024 - Revisa tus Fotos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-053** | HU_024 | 'Revisa tus fotos' con todo validado | Flujo principal | Con todas las fotos validadas, revisar la pantalla y cada sección. | Se ven línea, placa, '<<#>> de <<#>> fotos validadas', la coincidencia de placa, VIN y color con el RUNT, y cada foto con el símbolo verde. 'Enviar autoinspección' está habilitado. |
| **CP-054** | HU_024 | Fotos pendientes y repetir una foto | Validación de campo | 1. Con una foto saltada y otra en revisión, revisar la pantalla.<br>2. Intentar tocar la foto en revisión.<br>3. Repetir la foto saltada. | El conteo aparece en amarillo, la foto saltada con recuadro naranja y la que está en revisión con punto azul; el envío está inhabilitado. La foto en revisión no se puede reemplazar. La foto repetida pasa por la IA y, con todo validado, se habilita el envío. |

---

## 19. HU_025 - Enviar Autoinspección

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-055** | HU_025 | Enviar la autoinspección | Flujo principal | 1. Dar clic en 'Enviar autoinspección'.<br>2. Dar clic en 'Volver al inicio' e ir a 'Informes'.<br>3. Esperar a que termine el análisis. | Se muestran las fotos y las 4 viñetas animadas del análisis. El informe figura como 'Analizando' y, al terminar, llega la notificación 'Tu informe está listo'. |

---

## 20. HU_026 - Tu Informe

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-056** | HU_026 | Pantalla 'Tu informe' | Flujo principal | 1. Revisar la pantalla contra los datos del vehículo.<br>2. Abrir un hallazgo y dar clic en 'Entendido'.<br>3. Dar clic en 'Ver las 22 fotos'. | Se ven fecha, foto, datos del vehículo, kilometraje, KPI y hallazgos. El modal del hallazgo muestra estado, sección, foto, comentario de la IA y recomendación. 'Ver las 22 fotos' abre las fotos con los hallazgos. |
| **CP-057** | HU_026 | Informe con el VIN saltado | Validación de campo | Revisar los KPI y las etiquetas de un informe en el que se saltó el VIN. | 'No evaluado' muestra 1 y se indica que placa y color coinciden con el RUNT, pero que el VIN no se verificó. |

---

## 21. HU_027 - Informe PDF

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-058** | HU_027 | Contenido del informe PDF | Validación de campo | Dar clic en 'Ver informe PDF' y revisar sus 5 páginas. | Todas las páginas tienen encabezado (logo, contacto, N.º de orden, fecha) y pie (placa, VIN con 6 dígitos visibles, página). Pág. 1: vehículo, RUNT, Fasecolda, historial y resultado por sección. Pág. 2: tablero y observación de la IA (máx. 80 palabras, sin calificar el vehículo). Pág. 3: hallazgos. Págs. 4 y 5: registro fotográfico. |
| **CP-059** | HU_027 | Descargar y compartir el informe | Flujo principal | 1. Dar clic en 'Descargar'.<br>2. Dar clic en 'Compartir' y probar WhatsApp, Correo y Guardar. | Se descarga 'Informe_<<Placa>>_<<Fecha>>.pdf' con el mensaje de confirmación. 'Compartir' abre WhatsApp, la app de correo o descarga el PDF, según la opción. |

---

## 22. HU_019 - Notificaciones

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-060** | HU_019 | Pantalla 'Notificaciones' y lectura | Flujo principal | 1. Revisar la campanita en 'Inicio' y abrir 'Notificaciones'.<br>2. Tocar una notificación sin leer. | La campanita muestra un punto coral y la lista va de la más reciente a la más antigua, con ícono, título, placa, hora y punto naranja en las no leídas. Al tocarla se abre su destino y queda marcada como leída. |
| **CP-061** | HU_019 | Notificaciones generadas en el flujo | Integración | 1. Revisar las notificaciones de compra, envío e informe.<br>2. Con apoyo de desarrollo, simular 24 h sin iniciar y el vencimiento del plazo.<br>3. Tocar cada notificación. | Aparecen 'Pago aprobado', 'Recibimos tus fotos', 'Tu informe está listo', 'Tu autoinspección te espera' y 'Tu autoinspección venció', cada una con su color y su destino según la HU. |

---

## 23. HU_014 - Botón Inicio

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-062** | HU_014 | Encabezado, vehículos y 'Nueva autoinspección' | Flujo principal | 1. Dar clic en 'Inicio'.<br>2. Recorrer el carrusel y dar clic en 'Ver todos (#)'.<br>3. Dar clic en 'Nueva autoinspección'. | Se muestra el saludo con el nombre del usuario y 'Inicio' resaltado. El carrusel lista todos los vehículos, 'Ver todos (#)' muestra la cantidad correcta y abre 'Mis vehículos', y 'Nueva autoinspección' abre 'Planes'. |
| **CP-063** | HU_014 | Sección 'Últimos informes' | Flujo principal | Con U4 (más de 3 informes), revisar la sección y dar clic en 'Ver todos'. | Se muestran máximo los 3 informes más recientes con su estado ('Analizando' para el que está en curso). 'Ver todos' abre 'Mis informes'. |

---

## 24. HU_015 - Botón Vehículos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-064** | HU_015 | Pantalla 'Mis vehículos' | Flujo principal | 1. Dar clic en 'Vehículos'.<br>2. Abrir un vehículo con '>'.<br>3. Dar clic en 'Empezar'.<br>4. Dar clic en '+ Agregar otro vehículo'. | Se muestra '<<#>> Vehículos registrados' con la cantidad correcta y todos los vehículos listados. '>' abre el detalle correcto, 'Empezar' (solo con plan) abre 'Antes de empezar' y el botón abre 'Agregar vehículo'. |

---

## 25. HU_016 - Botón Informes

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-065** | HU_016 | Pantalla 'Mis informes' sin y con autoinspecciones | Flujo principal | 1. Con U2, dar clic en 'Informes'.<br>2. Con U4, dar clic en 'Informes' y abrir una autoinspección. | U2 ve 'Aún no tienes informes registrados'. U4 ve todas sus autoinspecciones con los estados 'Por hacer', 'Analizando', 'Con hallazgos' y 'Sin hallazgos', cada uno en un color distinto, y '>' abre el informe correcto. |

---

## 26. HU_017 - Botón Perfil

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-066** | HU_017 | Datos del perfil y etiqueta 'Verificado' | Flujo principal | Ingresar a 'Perfil' con un usuario verificado por correo y otro por SMS. | Se muestran nombre, documento, teléfono y correo correctos. 'Verificado' aparece en verde junto al canal usado. Al final se muestran la versión del ambiente y 'Un producto asisya'. |
| **CP-067** | HU_017 | Enlaces del perfil | Flujo principal | Dar clic en el título y en el '>' de 'Ayuda por WhatsApp', 'Términos y condiciones' y 'Tratamiento de datos personales'. | Cada enlace abre su destino correcto y el título y el '>' funcionan igual. |
| **CP-068** | HU_017 | Cerrar sesión | Flujo principal | 1. Dar clic en 'Cerrar sesión'.<br>2. Usar el botón 'atrás' del celular. | Se cierra la sesión y se muestran 'Crear cuenta' y 'Ya tengo cuenta'. No es posible volver sin autenticarse de nuevo. |

---