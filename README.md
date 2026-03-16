# esencia-dermatologica-management-system
# Esencia Dermatologica - Sistema de Gestion

Sistema de gestion operativa y financiera desarrollado en Microsoft Excel para el negocio Esencia Dermatologica, empresa dedicada a la comercializacion de productos dermocosmeticos y de belleza de marcas como Eucerin, Isdin, CeraVe y Mary Kay, entre otras.

El sistema opera como un libro de trabajo integrado de nueve paginas interconectadas mediante formulas dinamicas, permitiendo el seguimiento en tiempo real del inventario, las ventas, la cartera de clientes y los estados financieros del negocio.

---

## Estructura del sistema

### 1. clientes

Registro de todas las transacciones de venta realizadas. Cada fila representa una venta individual e incluye el codigo del producto, el nombre del producto, el valor de la transaccion, el nombre del cliente y el estado de pago.

Los estados de pago reconocidos son `pago`, `pago` y `pendiente`. La pagina calcula automaticamente el total vendido a cada cliente, el saldo pendiente por cobrar y el numero de productos disponibles en inventario en tiempo real. Actualmente contiene mas de 1.000 registros.

Funcionalidades:
- Sumatoria dinamica de ventas por cliente mediante `SUMIF`
- Calculo del saldo pendiente de cobro filtrado por estado
- Consulta cruzada con la pagina de inventario para conocer disponibilidad
- Filtro automatico de transacciones pendientes por cliente

---

### 2. Inventario

Registro de cada unidad de producto que ha ingresado al negocio. Cada fila corresponde a una unidad fisica e incluye la categoria comercial, el trimestre de ingreso, el nombre del producto, observaciones, el precio de compra (PC), el precio de venta (PV), el estado de la unidad y el cliente asignado si aplica.

Los estados posibles de una unidad son `disponible` (en stock listo para vender) y `encargado` (reservado o en proceso de entrega a un cliente).

Funcionalidades:
- Calculo del precio de compra con margen automatico del 40% sobre el precio de venta
- Consulta de precio de venta promedio por producto filtrado por estado
- Conteo de unidades disponibles por nombre de producto
- Valor total del inventario disponible y del inventario encargado por periodo
- Integracion con la pagina `codigo producto` para validacion de nombres

---

### 3. panel

Panel de control centralizado que consolida los indicadores clave del negocio por trimestre. Organiza la informacion en cuatro bloques de analisis: rentabilidad, eficiencia operativa, liquidez y solvencia.

Indicadores calculados:

**Rentabilidad**
- ROE bimestral: retorno sobre el patrimonio en ventana corta
- ROE anual: retorno anualizado sobre el patrimonio
- ROA: retorno sobre activos totales
- ROIC: retorno sobre el capital invertido ponderado

**Eficiencia operativa**
- Rotacion de activos
- Rotacion de inventarios con ponderacion por antiguedad de stock
- Dias de cuentas por cobrar: tiempo promedio desde la fecha de venta hasta hoy para transacciones pendientes
- Dias de cuentas por pagar

**Liquidez**
- Razon corriente: activos corrientes sobre pasivos corrientes
- Prueba acida: activos liquidos sobre pasivos corrientes

**Solvencia**
- Indice de endeudamiento
- Razon de cobertura de intereses

El panel tambien consolida la distribucion de la deuda por trimestre, el balance entre clientes pendientes e inventario encargado, y una proyeccion del flujo de caja operativo.

---

### 4. codigo producto

Catalogo maestro de productos del negocio. Cada fila define una referencia unica de producto con su marca, nombre especifico y un codigo numerico generado automaticamente a partir de la combinacion de la marca y el numero de referencia.

Funcionalidades:
- Generacion automatica del codigo numerico de producto
- Estandarizacion del nombre del producto en mayusculas para uso en busquedas
- Validacion cruzada con la pagina de inventario para verificar coincidencia de nombres
- Actualmente registra mas de 20 referencias de la marca Eucerin y referencias de otras marcas

---

### 5. finanzas

Modulo de consolidacion financiera trimestral. Registra para cada trimestre los ingresos totales, el costo de ventas, la utilidad bruta, las compras realizadas, los gastos operativos, las cuentas por cobrar, las cuentas por pagar, el valor del inventario a costo y el efectivo disponible.

Los periodos estan etiquetados por trimestre desde Q1-2025 hasta Q2-2026, con datos reales hasta el periodo actual y proyecciones hacia adelante.

Tambien desagrega el desempeno por linea de negocio:
- Mary Kay
- Dermatologico
- Belleza

Para cada linea calcula ingresos, costo de ventas, ganancia bruta y margen porcentual, tanto para el inventario disponible como para el inventario encargado.

Adicionalmente incluye una serie de tiempo mensual con datos de efectivo desde agosto de 2024 para calcular tasas de crecimiento logaritmico y proyecciones de tendencia mediante `FORECAST`.

---

### 6. ER - Estado de Resultados

Estado de resultados trimestral comparativo. Presenta para cada trimestre desde Q1-2025 hasta Q2-2026 la siguiente estructura:

- Ingresos operacionales
- Costo de ventas (unidades usadas o compras utilizadas segun el trimestre)
- Salarios (dos socios)
- Gastos operativos
- Utilidad neta
- Variacion en cuentas por cobrar
- Incremento en inventario
- Patrimonio agregado en el periodo
- Utilidad final post-reinversion

A partir de la utilidad neta se calcula la distribucion entre los dos socios del negocio, separando salario fijo, anticipos y participacion en utilidades. La participacion se distribuye en proporciones de 60% y 40% sobre la mitad de la utilidad neta.

El margen neto de cada trimestre se muestra como cabecera de cada bloque para facilitar la comparacion de rentabilidad entre periodos.

---

### 7. flujo de caja

Registro cronologico de todas las transacciones del negocio desde la fecha de inicio (agosto de 2024). Cada fila corresponde a un movimiento individual con fecha, descripcion de la actividad, y clasificacion en una de las siguientes columnas:

- Abono o venta: ingresos por ventas realizadas
- Compras: salidas por adquisicion de inventario
- Gasto: salidas por gastos operativos
- Salarios y utilidades: retiros de los socios
- Patrimonio: aportes de capital de los socios
- Flujo de caja: saldo acumulado calculado transaccion a transaccion

La pagina consolida en sus primeras filas los totales por trimestre para cada tipo de movimiento, permitiendo ver el flujo neto de cada periodo. El saldo de caja resultante alimenta directamente los modulos de finanzas y el Estado de Situacion Financiera.

---

### 8. ESF - Estado de Situacion Financiera

Balance general del negocio con dos cortes: uno dinamico actualizado a la fecha actual y uno historico correspondiente al cierre de septiembre de 2025.

Estructura del balance:

**Activos corrientes**
- Efectivo
- Cuentas por cobrar de corto plazo
- Inversiones de corto plazo
- Inventarios
- Salarios por cobrar

**Activos no corrientes**
- Cuentas por cobrar de largo plazo
- Marcas y patentes

**Pasivos corrientes**
- Cuentas por pagar de corto plazo
- Obligaciones financieras de corto plazo
- Gastos en salarios

**Patrimonio**
- Capital aportado
- Utilidad o perdida del ejercicio
- Utilidad o perdida acumulada

Todos los valores se obtienen automaticamente de las paginas de finanzas, flujo de caja y panel, garantizando que el balance cuadre en todo momento.

---

### 9. lista productos existencia

Lista dinamica generada automaticamente con los nombres unicos de todos los productos que tienen al menos una unidad en estado `disponible` en el inventario. Sirve como referencia rapida de existencias actuales y como fuente para validaciones en otras paginas.

Actualmente muestra productos como crema de manos, crema de noche, gel de cejas, brillo labial, prebase SPF15, estuche de brochas, CeraVe contorno, duo de sombras, perfumes, brochas, bases de maquillaje, Eucerin hidratante facial, pestanina, paleta de maquillaje, Isdin labial, entre otros.

---

## Relaciones entre paginas

El sistema esta disenado con un flujo de datos unidireccional que parte del registro operativo hacia los estados financieros:

```
flujo de caja  ---->  finanzas  ---->  ER (Estado de Resultados)
                         |                        |
Inventario    ---------->|                        |
                         |                        v
clientes      ---------->|             ESF (Balance General)
                         |                        |
                         v                        |
                       panel  <-------------------+
```

Las paginas `clientes` e `Inventario` alimentan a `finanzas` con los valores de cuentas por cobrar, inventario disponible e inventario encargado. La pagina `flujo de caja` provee el efectivo real y los totales de compras y gastos. `finanzas` consolida todo y alimenta el `ER` y el `ESF`. Finalmente, `panel` cruza datos de todas las paginas anteriores para calcular los indicadores de gestion.

---

## Tecnologias y formulas utilizadas

El sistema hace uso extensivo de las siguientes funciones de Excel y Google Sheets:

- `SUMIF` y `SUMIFS` para consolidaciones condicionales entre paginas
- `COUNTIF` y `COUNTIFS` para conteos de inventario y cartera
- `AVERAGEIF` y `AVERAGEIFS` para precios promedio por condicion
- `MINIFS` para calcular la fecha de la cuenta por cobrar mas antigua
- `FILTER` y `UNIQUE` (Google Sheets) para listas dinamicas de productos
- `FORECAST` para proyecciones de tendencia de caja
- `EFFECT` para conversion de tasas nominales a efectivas
- `LN` para calculo de tasas de crecimiento logaritmico entre periodos
- Referencias cruzadas entre paginas con notacion `NombrePagina!Columna:Columna`

---

## Contexto del proyecto

Este sistema fue construido y operado para gestionar un negocio real de venta de productos dermocosmeticos y de belleza. Los datos registrados cubren desde el inicio del negocio en agosto de 2024 hasta el primer trimestre de 2026, con mas de 1.000 transacciones de venta y mas de 1.000 unidades registradas en inventario.

El diseno del sistema refleja criterios de economia aplicada: estructura de costos por unidad, calculo de margenes reales, seguimiento de la rentabilidad del capital invertido, y analisis de liquidez y solvencia adaptados a la escala de un negocio en etapa de crecimiento.
