# Suite de Casos de Prueba - Peritoya - Autogestión de Inspección (HU_008 a HU_018)

> Casos ordenados según el flujo de ejecución recomendado para la regresión en DEV.
> Usuarios (U1 a U4), placas (P-...) y códigos (C-...) son alias de datos de prueba definidos con desarrollo.

---

## 1. HU_011 - Ingreso y Menú de Inicio

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-001** | HU_011 | Ingreso con OTP por correo y por SMS | Flujo principal | 1. Abrir la URL y dar clic en 'Ya tengo cuenta'.<br>2. Solicitar el OTP por correo e ingresarlo.<br>3. Cerrar sesión y repetir solicitando el OTP por SMS. | El código llega por el canal elegido y, al verificarlo, el usuario ingresa al menú principal ('Mis vehículos'). |
| **CP-002** | HU_011 | Ingreso con OTP incorrecto | Excepción | Solicitar el OTP e ingresar un código diferente al recibido (ej. 000000). | El sistema no permite el ingreso y muestra un mensaje de código no válido. |
| **CP-003** | HU_011 | Menú de inicio sin vehículos | Flujo principal | 1. Con un usuario sin vehículos (U1), revisar la pantalla posterior al login.<br>2. Observar la animación durante 45 segundos.<br>3. Dar clic en '+ Agregar vehículo'. | Se muestran el mensaje 'Aún no tienes vehículos registrados', la animación (cambia de vehículo cada ~15 s), el texto del RUNT y la barra inferior con 'Inicio' resaltado. El botón abre 'Agregar vehículo'. |

---

## 2. HU_012 - Agregar Vehículo (RUNT y OCR)

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-004** | HU_012 | Registro de vehículo con datos completos en RUNT | Flujo principal | 1. Consultar la placa P-COMPLETA en RUNT.<br>2. Revisar la información y dar clic en 'Guardar vehículo'.<br>3. Ir a 'Vehículos'. | Se muestra 'Encontramos tu vehículo en el RUNT' con imagen y todos los datos coincidentes con el RUNT (VIN con solo 6 caracteres visibles). Al guardar se notifica el éxito, se abre el detalle y el vehículo aparece en 'Mis vehículos'. |
| **CP-005** | HU_012 | Salir sin registrar ('<' y 'No es mi carro') | Flujo alterno | 1. Consultar una placa y dar clic en 'No es mi carro'.<br>2. Dar clic en '<'. | 'No es mi carro' regresa a la consulta de placa y '<' regresa a 'Mis vehículos'. No se registra ningún vehículo. |
| **CP-006** | HU_012 | Placas no permitidas o inexistentes | Excepción | Consultar las placas P-MOTO, P-PESADO y P-NOEXISTE. | Moto y pesado se rechazan indicando que solo se aceptan vehículos livianos. La placa inexistente se informa como no encontrada. Ninguna se registra. |
| **CP-007** | HU_012 | Registro de placa ya registrada | Excepción | Desde '+ Agregar otro vehículo', consultar y guardar nuevamente P-COMPLETA. | El sistema no duplica el vehículo e informa que ya está registrado. |
| **CP-008** | HU_012 | Vehículo con datos incompletos y 'Hacerlo después' | Flujo principal | 1. Consultar la placa P-INCOMPLETA.<br>2. Dar clic en 'Hacerlo después'. | Se muestra 'Faltan <<#>> datos de tu vehículo' con la cantidad y los campos faltantes correctos. 'Hacerlo después' abre el detalle con el aviso 'Faltan datos de tu vehículo'. |
| **CP-009** | HU_012 | Completar datos con foto de licencia (OCR) | Flujo principal | 1. Dar clic en 'Completar datos' y aceptar el permiso de cámara.<br>2. Capturar el frente de la licencia.<br>3. Guardar el vehículo. | Se completan los campos faltantes con el ícono 'Leído de tu licencia de tránsito' y se confirma que la placa coincide. Al guardar, el detalle ya no muestra el aviso de datos faltantes. |
| **CP-010** | HU_012 | Foto de licencia no válida | Excepción | Capturar el reverso de la licencia y luego el frente con reflejo o poca luz. | Se muestra 'No pudimos leer el frente de tu licencia...' con las opciones 'Intentar de nuevo' (reactiva la cámara) y 'Hacerlo después'. No se completa ningún dato. |

---

## 3. HU_013 - Detalle del Vehículo

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-011** | HU_013 | Acceso y elementos del detalle | Flujo principal | 1. Desde 'Vehículos', abrir el detalle de un vehículo.<br>2. Revisar la pantalla y dar clic en '<'. | Se abre el vehículo correcto con placa, imagen, datos principales, botón 'Autoinspección', documentos (SOAT y Técnico Mecánica con vencimiento) y pestañas 'Historial' y 'Datos RUNT'. '<' regresa a 'Mis vehículos'. |
| **CP-012** | HU_013 | Detalle de usuario sin plan | Flujo principal | Con U2, revisar el detalle y dar clic en 'Autoinspección'. | No aparece la tarjeta 'Tienes una Autoinspección', el historial indica que no hay autoinspecciones y el botón lleva a 'Planes'. |
| **CP-013** | HU_013 | Detalle de usuario con plan | Flujo principal | Con U3, revisar la tarjeta 'Tienes una Autoinspección' y dar clic en '>' y en 'Autoinspección'. | La tarjeta indica 'Realízala antes del <<fecha de compra + 7 días>>' y ambos accesos llevan a 'Antes de empezar'. |
| **CP-014** | HU_013 | Aviso 'Faltan datos de tu vehículo' | Flujo alterno | Abrir el detalle de P-INCOMPLETA (dar clic en el aviso y en su '>') y luego el de P-COMPLETA. | P-INCOMPLETA muestra el aviso y ambos clics abren la captura de licencia. P-COMPLETA no muestra el aviso. |
| **CP-015** | HU_013 | Pestañas 'Historial' y 'Datos RUNT' | Flujo principal | 1. En 'Historial', abrir una autoinspección (por '>' y por nombre del plan).<br>2. Abrir 'Datos RUNT'. | El historial lista plan, fecha y resultado, y ambos accesos abren el informe. 'Datos RUNT' muestra la fecha de consulta, los indicadores de estado y todos los campos (VIN con 6 caracteres y licencia con 4 dígitos visibles). |

---

## 4. HU_008 - Confirma tu Compra y Pagar

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-016** | HU_008 | Resumen de compra y cálculo del IVA | Validación de campo | 1. Con el plan Básica, revisar el resumen en 'Confirma tu compra'.<br>2. Validar IVA (19%) y Total.<br>3. Repetir con el plan Completa. | Se muestran el indicador '2 de 3', 'Tengo un código' y las etiquetas de Wompi. Valor del plan, IVA y Total son correctos, y el botón 'Pagar <<Total>>' aparece inhabilitado al ingresar. |
| **CP-017** | HU_008 | Pago aprobado y correo de confirmación | Flujo principal | 1. Pagar con tarjeta aprobada del sandbox de Wompi.<br>2. Revisar el correo.<br>3. Repetir con PSE y Nequi. | Se genera una referencia única PY-XXXXXXXX, se muestra 'Pago aprobado' con el valor igual al Total y llega un correo con la referencia, el aviso de 7 días y la factura. El resultado es igual con PSE y Nequi. |
| **CP-018** | HU_008 | Pago rechazado y reintento | Excepción | 1. Pagar con tarjeta declinada.<br>2. Reintentar con tarjeta aprobada. | Se informa que el pago no fue procesado, no se cobra ni se habilita el plan y la orden se conserva. El reintento no exige volver a elegir el plan y queda un solo cobro. |
| **CP-019** | HU_008 | Pago pendiente por más de 2 minutos | Excepción | 1. Dejar una transacción PSE o Nequi pendiente más de 2 minutos.<br>2. Intentar pagar de nuevo la misma orden.<br>3. Resolver la transacción en el sandbox. | Se muestra 'Estamos confirmando tu pago con la entidad financiera', no se permite un segundo pago con la misma referencia y el resultado se notifica por correo o SMS. |
| **CP-020** | HU_008 | Pasarela de pagos sin respuesta | Excepción | Con la caída de la pasarela simulada, dar clic en 'Pagar'. | Se muestra el mensaje de que no es posible conectar con la pasarela y no se realiza ningún cobro. |
| **CP-021** | HU_008 | Doble clic en 'Pagar' y referencia única | Excepción | Dar doble clic rápido en 'Pagar' y comparar la referencia con otra compra. | Se genera una sola transacción y un solo cobro. Cada compra tiene una referencia distinta. |

---

## 5. HU_009 - Código de Descuento

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-022** | HU_009 | Aplicar código porcentual | Flujo principal | 1. Abrir 'Tengo un código'.<br>2. Dar clic en 'Usar' en el cupón C-PORC50 (50%) y en 'Aplicar código'. | 'Usar' copia el código en el campo. El resumen muestra el descuento, el subtotal con descuento, el IVA recalculado y el nuevo Total (ej. plan $76.950 → Total $45.785,25), junto con el cuadro verde '<<Código>> aplicado'. |
| **CP-023** | HU_009 | Aplicar código de valor nominal | Flujo principal | Aplicar el código C-NOM50K ($50.000) sobre un plan de $76.950. | Subtotal $26.950, IVA $5.120,5 y Total $32.070,5, reflejados en el botón 'Pagar'. |
| **CP-024** | HU_009 | Código del 100% o mayor y 'Continuar sin costo' | Flujo principal | 1. Aplicar C-100 y dar clic en 'Continuar sin costo'.<br>2. Revisar el correo.<br>3. En otra compra, aplicar C-MAYOR. | Con C-100 los valores quedan en 0, no se redirige a Wompi, se muestra 'Código aplicado' y llega el correo con la factura. Con C-MAYOR el Total queda en 0 (nunca negativo). |
| **CP-025** | HU_009 | Códigos que no aplican | Excepción | Aplicar C-VENCIDO, un código inexistente y C-CERO. | En los tres casos se informa que no se aplicará descuento y el resumen conserva los valores originales. |
| **CP-026** | HU_009 | Quitar el código aplicado | Flujo principal | 1. Aplicar C-PORC50 y quitarlo con la caneca.<br>2. Aplicar C-100 y dar clic en 'Quitar'. | Se elimina el descuento y los valores y el botón vuelven a su estado original ('Pagar <<Valor>>'). |
| **CP-027** | HU_009 | Reglas del campo 'Código' y un código por compra | Validación de campo | 1. Ingresar más de 10 caracteres y caracteres especiales.<br>2. Aplicar C-PORC50 y luego C-NOM50K. | El campo solo acepta letras y números hasta la longitud máxima. Los descuentos no se acumulan: solo queda un código aplicado. |

---

## 6. HU_010 - Resultado del Pago

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-028** | HU_010 | Pantalla 'Pago aprobado' | Flujo principal | 1. Revisar la pantalla tras un pago aprobado.<br>2. Probar 'Agrega tu vehículo' y 'Hacerlo más tarde'.<br>3. Ir al detalle del vehículo. | Se muestra 'Pago aprobado' con referencia, medio, fecha y total, y el plazo de 7 días. Los botones llevan a la consulta de placa y al inicio. El detalle muestra la tarjeta 'Tienes una Autoinspección'. |
| **CP-029** | HU_010 | Pantalla 'Código aplicado' | Flujo principal | Revisar la pantalla tras 'Continuar sin costo' y dar clic en 'Agrega tu vehículo'. | Se muestra 'Código aplicado' con medio de pago 'Código promocional' y la fecha de redención. El botón abre la consulta de placa. |
| **CP-030** | HU_010 | Pantalla 'Tu pago no fue aprobado' | Excepción | 1. Revisar la pantalla tras un pago rechazado.<br>2. Probar 'Intentar de nuevo' y 'Volver al inicio'.<br>3. Revisar el detalle del vehículo. | Se muestran la X roja, el mensaje de que no se hizo ningún cobro y la ayuda por WhatsApp. Los botones llevan a 'Confirma tu compra' y al inicio. El detalle no muestra la tarjeta de autoinspección. |
| **CP-031** | HU_010 | Pantalla 'Confirmando tu pago' | Excepción | Revisar la pantalla con una transacción pendiente y dar clic en 'Ir al inicio'. | Se muestra el reloj amarillo con 'Confirmando tu pago' y la fecha del clic en 'Pagar'. El botón lleva al inicio. |

---

## 7. HU_018 - Antes de Empezar

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-032** | HU_018 | Acceso, contenido e inicio | Flujo principal | 1. Ingresar desde 'Autoinspección', desde la tarjeta y desde su '>'.<br>2. Revisar el contenido y dar clic en las recomendaciones.<br>3. Dar clic en 'Estoy listo, empezar'. | Las tres vías abren 'Antes de empezar'. El tiempo estimado y la cantidad de fotos coinciden con el plan, se muestran las 5 recomendaciones (sin acción al dar clic) y el botón abre 'Tu autoinspección'. |
| **CP-033** | HU_018 | Plan vencido (más de 7 días) | Excepción | Con un plan comprado hace más de 7 días, dar clic en 'Autoinspección'. | No se permite iniciar la autoinspección: el sistema lleva a 'Planes' o informa que el plan venció. |

---

## 8. HU_014 - Botón Inicio

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-034** | HU_014 | Encabezado, vehículos y 'Nueva autoinspección' | Flujo principal | 1. Dar clic en 'Inicio'.<br>2. Recorrer el carrusel y dar clic en 'Ver todos (#)'.<br>3. Dar clic en 'Nueva autoinspección'. | Se muestra el saludo con el nombre del usuario y 'Inicio' resaltado. El carrusel lista todos los vehículos, 'Ver todos (#)' muestra la cantidad correcta y abre 'Mis vehículos', y 'Nueva autoinspección' abre 'Planes'. |
| **CP-035** | HU_014 | Sección 'Últimos informes' | Flujo principal | Con U4 (más de 3 informes), revisar la sección y dar clic en 'Ver todos'. | Se muestran máximo los 3 informes más recientes con su estado ('Analizando' para el que está en curso). 'Ver todos' abre 'Mis informes'. |

---

## 9. HU_015 - Botón Vehículos

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-036** | HU_015 | Pantalla 'Mis vehículos' | Flujo principal | 1. Dar clic en 'Vehículos'.<br>2. Abrir un vehículo con '>'.<br>3. Dar clic en 'Empezar'.<br>4. Dar clic en '+ Agregar otro vehículo'. | Se muestra '<<#>> Vehículos registrados' con la cantidad correcta y todos los vehículos listados. '>' abre el detalle correcto, 'Empezar' (solo con plan) abre 'Antes de empezar' y el botón abre 'Agregar vehículo'. |

---

## 10. HU_016 - Botón Informes

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-037** | HU_016 | Pantalla 'Mis informes' sin y con autoinspecciones | Flujo principal | 1. Con U2, dar clic en 'Informes'.<br>2. Con U4, dar clic en 'Informes' y abrir una autoinspección. | U2 ve 'Aún no tienes informes registrados'. U4 ve todas sus autoinspecciones con los estados 'Por hacer', 'Analizando', 'Con hallazgos' y 'Sin hallazgos', cada uno en un color distinto, y '>' abre el informe correcto. |

---

## 11. HU_017 - Botón Perfil

| ID | HU | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|---|
| **CP-038** | HU_017 | Datos del perfil y etiqueta 'Verificado' | Flujo principal | Ingresar a 'Perfil' con un usuario verificado por correo y otro por SMS. | Se muestran nombre, documento, teléfono y correo correctos. 'Verificado' aparece en verde junto al canal usado. Al final se muestran la versión del ambiente y 'Un producto asisya'. |
| **CP-039** | HU_017 | Enlaces del perfil | Flujo principal | Dar clic en el título y en el '>' de 'Ayuda por WhatsApp', 'Términos y condiciones' y 'Tratamiento de datos personales'. | Cada enlace abre su destino correcto y el título y el '>' funcionan igual. |
| **CP-040** | HU_017 | Cerrar sesión | Flujo principal | 1. Dar clic en 'Cerrar sesión'.<br>2. Usar el botón 'atrás' del celular. | Se cierra la sesión y se muestran 'Crear cuenta' y 'Ya tengo cuenta'. No es posible volver sin autenticarse de nuevo. |

---