# Suite de Casos de Prueba - MeLoLlevo - develop 17 nov

> **Versiones:** back `fc60204` · front `e81b65c9` · sin migraciones
>
> **Precondiciones generales**
> - Backend y front desplegados desde la rama `develop`.
> - Usuarios de prueba: un ADMINISTRADOR, uno con solo permiso de lotes (`auctions-lots`) y uno con solo subastas de vehículos.
> - Un PDF de peritaje real de COLSERAUTOS o AUTOMAS con placa conocida, y uno de otra placa (Opcional, servicios no conectados).
> - Plantillas nuevas de carga masiva descargadas: PeritoYa, RUNT y manual.

---

## 1. Tracción 4x2 (Registro individual y carga masiva)

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **TRC-01** | Opción 4x2 en registro individual | Funcional | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al módulo de “Registrar vehículos” del panel de subastas.<br>3. Ir al apartado de “Registro de vehículo individual”.<br>4. En “Tipo de tracción” seleccionar 4x2 y guardar.<br>5. Abrir el vehículo en edición. | La opción 4x2 está disponible, se guarda correctamente y al editar el vehículo se mantiene en 4x2. |
| **TRC-02** | Carga manual con tracción 4X2 | Funcional | Realizar una carga masiva manual con `tipo_traccion = 4X2`. | El archivo se procesa sin errores y el vehículo queda registrado con 4x2 (ya no se convierte a FWD). |
| **TRC-03** | Carga RUNT y PeritoYa con tracción 4X2 | Funcional | Realizar cargas masivas RUNT y PeritoYa con vehículos de tracción 4X2 y avanzar hasta el paso 3. | En el paso 3 la tracción se muestra como 4x2 y el vehículo se registra con ese valor. |

---

## 2. Archivos del Registro Individual

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **ARI-01** | Validación OCR de peritaje COLSERAUTOS / AUTOMAS | Funcional | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar a Admin > Vehículos > “Registrar vehículo”.<br>3. Seleccionar categoría Subasta y compañía COLSERAUTOS o AUTOMAS.<br>4. Subir el PDF de peritaje correspondiente a la placa del vehículo. | Se muestra «Validando con OCR», se autocompletan kilometraje, latonería, chasis, fugas y llantas, y el PDF queda listo para guardarse. |
| **ARI-02** | Rechazo de PDF con placa distinta | Validación | Repetir el proceso previo subiendo un PDF de peritaje de otra placa. | El sistema rechaza el archivo indicando que la placa no coincide. |
| **ARI-03** | PDF de PeritoYa sin OCR | Funcional | Seleccionar compañía PERITOYA y subir un PDF de peritaje. | El archivo se acepta sin pasar por validación OCR. |
| **ARI-04** | PDF obligatorio para compañías de peritaje | Validación | Con compañía COLSERAUTOS, AUTOMAS o PERITOYA, intentar registrar el vehículo sin subir PDF. | El sistema bloquea el registro y muestra «Sube el PDF de la inspección (peritaje)». |
| **ARI-05** | Registro con compañía “SIN PERITAJE” | Funcional | Seleccionar la compañía SIN PERITAJE y completar el registro. | No se solicita PDF y el vehículo se registra normalmente. |
| **ARI-06** | Carga de documentos en categoría Litigio | Validación | Seleccionar categoría Litigio, subir varios PDF e intentar también registrar sin ningún PDF. | Se permiten hasta 10 PDF de máximo 20 MB cada uno; sin al menos un PDF no se permite el registro. |
| **ARI-07** | Gestión de archivos en edición | Funcional | Abrir en “Editar” un vehículo con archivos cargados, quitar o reemplazar alguno y guardar. | Los archivos guardados se muestran con enlace, se pueden quitar o reemplazar y los cambios persisten al guardar. |
| **ARI-08** | Visualización de documentos en vistas admin y cliente | UI | Abrir el vehículo en la vista del administrador y en la vista del cliente. | El PDF de peritaje y los documentos se visualizan igual que los cargados por el flujo anterior. |

---

## 3. Litigio sin Compañía de Peritaje

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **LSP-01** | Ocultar compañía de peritaje en Litigio | Regla de Negocio | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al módulo de “Registrar vehículos” del panel de subastas.<br>3. Ir al apartado de “Registro de vehículo individual”.<br>4. Seleccionar la categoría Litigio y guardar. | El campo “Compañía peritaje” desaparece y el vehículo se guarda como sin peritaje. |
| **LSP-02** | Compañía de peritaje obligatoria en Subasta | Regla de Negocio | En el registro individual seleccionar la categoría Subasta. | El campo “Compañía peritaje” es visible y obligatorio. |
| **LSP-03** | Litigio en paso 3 de carga masiva | Funcional / UI | Realizar una carga masiva con un vehículo en categoría Litigio y avanzar al paso 3. | No aparece el campo “Compañía peritaje” (antes se mostraba bloqueado). |
| **LSP-04** | Edición de vehículo de litigio existente | Funcional | Editar un vehículo de litigio ya registrado y guardar. | Se guarda sin errores relacionados con la compañía de peritaje. |

---

## 4. Campos Ocultos (Aire acondicionado, espejos eléctricos, sensor de parqueo, alarma, vidrios y pintura)

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **COC-01** | Campos ocultos en formularios | UI | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al “Registro de vehículo individual”.<br>3. Revisar el formulario.<br>4. Realizar una carga masiva y revisar el paso 3. | Ninguno de los seis campos aparece en el registro individual ni en el paso 3 de la carga masiva. |
| **COC-02** | Carga masiva de vehículo nuevo sin campos ocultos | Funcional | Realizar cargas PeritoYa, RUNT y manual de un vehículo nuevo y abrir su vista. | El vehículo queda sin esos datos y no se muestran en su vista. |
| **COC-03** | OCR sin pintura ni vidrios | Funcional | Subir un peritaje de COLSERAUTOS o AUTOMAS en el registro individual. | El OCR no llena los campos de pintura ni vidrios. |
| **COC-04** | Diagnóstico de vehículo nuevo en vistas de detalle | UI | Abrir un vehículo nuevo en AuctionDetails, AuctionAdminDetails y en el detalle de lote. | El diagnóstico no muestra ninguno de los seis campos. |
| **COC-05** | Compatibilidad con vehículos antiguos | Regresión | Abrir un vehículo antiguo que sí tenga registrados esos datos en las vistas de admin y cliente. | Se muestran únicamente los campos que tienen valor (SI/NO o %). |

---

## 5. Estado General (Chasis 40 %, fugas de fluidos 30 %, latonería 20 %, tapicería 10 %)

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **EGV-01** | Cálculo automático del estado general | Regla de Negocio | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al “Registro de vehículo individual”.<br>3. Diligenciar chasis 80, fugas 100, latonería 60 y tapicería 90.<br>4. Intentar escribir en el campo de estado general. | El estado general se calcula en 83 y el campo está bloqueado para edición. |
| **EGV-02** | Llantas no afectan el estado general | Regla de Negocio | Con los valores previos, modificar el valor de llantas. | El estado general no cambia. |
| **EGV-03** | Redistribución de pesos con campos vacíos | Regla de Negocio | Diligenciar solo chasis 80 y fugas 100, dejando latonería y tapicería vacíos. | El estado general es 89 (el peso de los campos vacíos se reparte proporcionalmente). |
| **EGV-04** | Estado general en carga manual | Funcional | Realizar una carga manual con los valores de EGV-01 y un `estado_general` distinto en el archivo. | En el paso 3 y en el vehículo registrado el estado general es 83, ignorando el valor del archivo. |
| **EGV-05** | Estado general en carga PeritoYa | Funcional | Realizar una carga PeritoYa. | El estado general se calcula a partir de las calificaciones de PeritoYa con los mismos pesos. |

---

## 6. Plantillas de Carga Masiva

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **PCM-01** | Columnas eliminadas en plantillas | Funcional | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al módulo de carga masiva de vehículos.<br>3. Descargar las plantillas PeritoYa, RUNT y manual.<br>4. Revisar las columnas. | Ninguna plantilla incluye aire_acondicionado, espejos_electricos, alarma, sensor_parqueo, vidrios, pintura ni estado_general. |
| **PCM-02** | Columnas opcionales en plantilla RUNT | Funcional | Revisar las columnas de la plantilla RUNT. | Incluye las columnas opcionales empresa_peritaje, tipo_transmision, latoneria, chasis_estado, tapiceria, fugas_fluidos y llantas. |
| **PCM-03** | Carga RUNT con columnas opcionales diligenciadas | Funcional | Cargar la plantilla RUNT con las columnas opcionales llenas y avanzar al paso 3. | En el paso 3 vienen diligenciados compañía, transmisión y calificaciones, como enteros (ej. 80 y no 80.0). |
| **PCM-04** | Compatibilidad con archivo RUNT antiguo | Regresión | Cargar un archivo RUNT con el formato anterior (sin las columnas opcionales). | La carga se realiza sin errores y esos campos quedan pendientes de diligenciar en el paso 3. |
| **PCM-05** | Archivo antiguo con columnas eliminadas | Regresión | Cargar un archivo antiguo que aún contenga aire_acondicionado, alarma, etc. | La carga se realiza sin errores y esos datos se ignoran. |

---

## 7. Subastas Unificadas (Admin > Subastas > Subastas en línea)

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **SUN-01** | Selector de tipo de subasta para Administrador | Funcional / UI | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al módulo de “Subastas en línea” del panel de subastas (`/admin/auctions/view`). | Se muestra el selector «Vehículos y litigios / Lotes» y las 4 pestañas. |
| **SUN-02** | Recorrido de pestañas en modo Lotes | Funcional | Seleccionar «Lotes» y recorrer las 4 pestañas. | Crear subasta por lotes, programadas, en línea (con detalle en vivo) y finalizadas funcionan correctamente; los contadores corresponden a lotes. |
| **SUN-03** | Creación de subasta por lotes | Funcional | Crear una subasta por lotes y cerrar el mensaje de éxito. | Se redirige a la pestaña de programadas y aparece la subasta recién creada. |
| **SUN-04** | Recorrido en modo Vehículos y litigios | Regresión | Seleccionar «Vehículos y litigios» y recorrer crear, programadas, en línea y finalizadas. | Todas las pestañas funcionan igual que antes. |
| **SUN-05** | Persistencia de la vista al recargar | UX | Ubicarse en Lotes > En línea y recargar la página. | Se vuelve a la misma vista; la URL contiene `?tipo=lotes&seccion=en-linea`. |
| **SUN-06** | Acceso de usuario solo con permiso de lotes | Funcional | Ingresar con un usuario que solo tenga el permiso `auctions-lots`. | Entra directamente a «Lotes» y no ve el selector. |
| **SUN-07** | Acceso de usuario solo con subastas de vehículos | Funcional | Ingresar con un usuario que solo tenga permiso de subastas de vehículos. | No ve el selector ni ninguna opción de lotes. |
| **SUN-08** | Redirección de enlace antiguo | Regresión | Abrir la ruta `/admin/auctions/batch-view`. | Redirige a Subastas en línea en la vista «Lotes». |
| **SUN-09** | Enlace desde Monitor en línea | Funcional | En el Monitor en línea, abrir una subasta por lotes finalizada. | El enlace lleva a Lotes > Finalizadas. |

---

## 8. Gestión de Lotes (Admin > Subastas > Gestión de lotes)

| ID | Título del Caso | Tipo | Pasos | Resultado Esperado |
|---|---|---|---|---|
| **GLT-01** | Nueva tarjeta en panel de Subastas | UI | 1. Ingresar como Administrador a la plataforma.<br>2. Ingresar al panel de Subastas. | Ya no aparece la tarjeta «Subastas por lotes»; en su lugar aparece «Gestión de lotes» (`/admin/auctions/lots`). |
| **GLT-02** | Operaciones sobre lotes | Regresión | Crear un lote, editarlo, ver su detalle y deshacerlo. | Todas las acciones funcionan igual que antes. |
| **GLT-03** | Carga masiva de lotes | Regresión | Realizar una carga masiva de lotes. | Funciona igual que antes. |
| **GLT-04** | Botón «Crear subasta por lotes» | Funcional | Desde Gestión de lotes, hacer clic en «Crear subasta por lotes». | Redirige a Subastas en línea > Lotes > crear. |
| **GLT-05** | Detalle y adjudicación de subasta por lotes | Funcional | Abrir el detalle de una subasta por lotes y la opción de adjudicar lote; luego usar el botón «Volver». | Ambas vistas abren en las mismas rutas y «Volver» regresa a Subastas en línea > Lotes. |

---