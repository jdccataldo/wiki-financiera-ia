# Tu propia wiki de finanzas personales

Una guía en español para organizar tus finanzas con ayuda de inteligencia artificial. Solo necesitás una carpeta, un editor de texto y un asistente que pueda leer archivos. GitHub es opcional.

**[Descargar la plantilla de 8 archivos](wiki-financiera-plantilla.zip?raw=true)** · **[Copiar el prompt universal](PROMPT.md)**

> **Este repositorio es público.** Descargá la plantilla y completala en una carpeta local o en un repositorio privado nuevo. No publiques información personal en copias públicas, comentarios, incidencias ni solicitudes de cambio.

## Cómo funciona

Una LLM Wiki es una colección de archivos que un modelo de lenguaje puede consultar y actualizar. La carpeta conserva la información entre conversaciones. Al iniciar un chat, compartí la versión vigente y pedile al asistente que lea el índice y las reglas. Si usás GitHub, su historial permite revisar los cambios y recuperar versiones anteriores.

El ciclo es simple. Contás qué pasó, el asistente consulta tus registros, propone una actualización y vos la revisás. Si tiene permiso de escritura, puede guardarla y verificarla. Si solo puede leer, copiá el cambio en tu carpeta. La próxima consulta parte de esos archivos actualizados.

## Empezá en cinco pasos

1. Descargá el ZIP y descomprimilo en un lugar privado. Si elegís GitHub, verificá la etiqueta **Private** antes de subir datos.
2. Abrí el [prompt universal](PROMPT.md), copiá el texto del bloque y pegalo en tu asistente. Adjuntá los archivos de la plantilla si la herramienta lo permite.
3. Respondé la entrevista. Elegí moneda y fecha de inicio, anotá cuánto tenés y cuánto debés al cierre de ese día. Esos saldos iniciales no son ingresos nuevos.
4. Definí un presupuesto mensual y un objetivo. Revisá los archivos generados y guardá una copia actualizada.
5. Registrá el primer movimiento posterior al cierre. Abrí el archivo de transacciones para comprobar que aparezca una sola vez.

## Qué guarda cada archivo

Los archivos Markdown (.md) se pueden editar como texto. La tabla CSV se puede abrir en una hoja de cálculo.

| Archivo | Para qué sirve |
| --- | --- |
| README.md | Orienta al asistente y enlaza las secciones de tu copia. |
| AGENTS.md | Define cómo pedir datos, registrar cambios y evitar duplicados. |
| budget.md | Organiza ingresos previstos y límites de gasto por categoría. |
| balance.md | Guarda una fotografía fechada de activos y deudas. |
| investments.md | Detalla objetivos, aportes, valor actual y disponibilidad. |
| projections.md | Compara escenarios futuros con supuestos explícitos. |
| transactions.csv | Registra cada movimiento con identificador, fecha y estado. |
| CHANGELOG.md | Documenta qué cambió, cuándo y por qué. |

## Ejemplo ficticio

Al cierre del 1 de mayo tenés 500 USD en la cuenta «Banco» y un presupuesto de 200 USD para alimentación. Al día siguiente le decís al asistente:

> El 2 de mayo pagué 30 USD de supermercado con débito desde Banco. Registralo en alimentación y decime cuánto me queda.

Sin otros movimientos, quedan **470 USD en la cuenta** y **170 USD del presupuesto de alimentación**. El primer número indica cuánto dinero tenés. El segundo indica cuánto te queda por gastar dentro del límite que elegiste.

Si la compra fuera con tarjeta de crédito, el gasto se registraría al comprar. Al pagar la tarjeta bajarían el saldo bancario y la deuda, sin volver a sumar el gasto.

## Cómo mantenerla al día

- **Cada día**, anotá movimientos y distinguí los pendientes de los confirmados.
- **Cada semana**, preguntá «¿En qué categorías estoy cerca del límite y cuánto me queda?».
- **Cada mes**, compará los registros con los extractos, investigá diferencias y guardá un cierre fechado. Para calcular el saldo actual, partí del último cierre y sumá solo los movimientos posteriores confirmados.
- **Cuando cambien tus planes**, probá escenarios como «¿Qué pasa si ahorro 50 más al mes durante un año?». Guardá las proyecciones separadas de los movimientos reales.

## Privacidad y límites

Usá alias para tus cuentas. Omití claves, PIN, números de tarjeta e identificadores bancarios. Revisá qué archivos compartís y los permisos del asistente. Conservá copias de seguridad. Esta plantilla no incluye conexión bancaria, pagos ni informes automáticos. Verificá los cálculos antes de tomar decisiones.
