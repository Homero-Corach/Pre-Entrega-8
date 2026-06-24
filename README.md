# Checkpoint 2 – Modelo de Datos y Medidas DAX

## Objetivo
Construir un modelo dimensional en Power BI a partir del pipeline ETL desarrollado previamente.

## Modelo implementado

### Tablas
- Fact_Ventas
- Dim_Clientes
- Dim_Productos
- Dim_Categorias
- Dim_Fechas
- _Medidas

### Relaciones
- Dim_Clientes[id_cliente] → Fact_Ventas[id_cliente]
- Dim_Productos[id_producto] → Fact_Ventas[id_producto]
- Dim_Fechas[Date] → Fact_Ventas[fecha_venta]

Todas las relaciones fueron configuradas con:
- Cardinalidad 1:N
- Dirección de filtro única
- Relación activa

## Tabla Calendario

Se creó la tabla Dim_Fechas con:

- Date
- Año
- Mes Número
- Mes Nombre
- Trimestre
- Semana

La tabla fue marcada como Tabla de Fechas para habilitar inteligencia temporal.

## Medidas DAX

### Total Ventas
Calcula el importe total vendido.

### Ventas Online
Calcula las ventas realizadas por el canal Online utilizando CALCULATE.

### Ventas YTD
Calcula el acumulado anual mediante TOTALYTD.

### Ventas LY
Obtiene las ventas del mismo período del año anterior utilizando SAMEPERIODLASTYEAR.

### % Crecimiento Anual
Calcula la variación porcentual respecto al año anterior utilizando VAR y DIVIDE.

## Validación

Se creó una matriz con:

- Filas: Mes Nombre
- Columnas: Año
- Valores:
  - Total Ventas
  - Ventas YTD
  - Ventas LY
  - % Crecimiento Anual

Los resultados validan el correcto funcionamiento de la inteligencia temporal y las medidas DAX implementadas.
