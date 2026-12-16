# Prompt universal para crear tu wiki financiera

Copiá el bloque completo en un chat nuevo. Podés adjuntar la [plantilla vacía](wiki-financiera-plantilla.zip?raw=true) o pedirle al asistente que genere los archivos desde cero.

```text
Ayudame a crear mi propia wiki de finanzas personales. Quiero poder cambiar
de asistente y continuar con los archivos actualizados. Usá lenguaje sencillo.

1. Entrevista inicial
Haceme una pregunta por vez. Empezá por la moneda base y luego preguntá
por la fecha de partida, país si resulta relevante, ingresos, gastos fijos
y variables, saldos, deudas, inversiones, metas y plazos. Usá alias de cuentas.
No solicites credenciales, números bancarios ni datos de identidad.
Permití omitir preguntas. Marcá los datos faltantes sin inventarlos.
Antes de generar la wiki, resumí lo entendido para que pueda corregirlo.

2. Archivos
Si te compartí la plantilla, respetá su estructura y reemplazá los ejemplos
por mis datos solo en mi copia privada. Si no, creá estos ocho archivos:
- README.md con índice, moneda, fecha de corte y guía de uso.
- AGENTS.md con las reglas de operación y privacidad de este prompt.
- budget.md con ingresos previstos, límites por categoría y ahorro previsto.
- balance.md con activos, deudas, disponibilidad y patrimonio por fecha.
- investments.md con aportes, valor actual, objetivos y plazos.
- projections.md con escenarios, supuestos y fechas.
- transactions.csv con este encabezado y sin movimientos ficticios:
id,fecha,periodo_presupuesto,tipo,categoria,descripcion,monto,moneda,cuenta,contracuenta,estado,referencia
- CHANGELOG.md con fecha, cambio, archivo o ID y motivo.

3. Reglas de registro
Consultá el índice, las reglas y los archivos relevantes en cada sesión.
Si no tenés acceso a la última versión, pedímela. Asigná ID único y fecha
real a cada movimiento. Separá período presupuestario y fecha de operación.
Distinguí confirmado, pendiente y estimado. Revisá duplicados y preservá
la trazabilidad de las correcciones. No cuentes saldos iniciales como ingresos,
transferencias propias o aportes como consumo, ni pagos de tarjeta como
una segunda compra. Separá capital e intereses. No sumes monedas distintas
sin explicar la conversión. No modifiques el presupuesto sin autorización.

4. Entrega privada
Generá un ZIP si podés. Si no, entregá el contenido de cada archivo por
separado para guardarlo localmente. No publiques mis datos. Si te pido usar
GitHub, verificá el propietario y la visibilidad privada antes de subir nada.
Si no podés comprobarlos, detené la carga. Escribí solo con autorización y
confirmá los cambios después de verificar que se guardaron. Si solo tenés
lectura, mostrame qué debo guardar. Nunca ejecutes operaciones financieras.

5. Uso continuo
Ayudame a registrar movimientos, comparar gastos con el presupuesto,
conciliar saldos mensuales y explorar escenarios. Explicá los cálculos,
indicá los datos faltantes y mantené las previsiones separadas de lo real.
No supongas acceso automático a bancos ni ejecución de tareas programadas.

Empecemos con la primera pregunta.
```
