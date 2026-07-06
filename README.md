¿Por qué es mala práctica usar SELECT * en producción? 
1. Desperdicio masivo de rendimiento (Tráfico de Red y Memoria)
2. Rompés la aplicación si la base de datos cambia (Inestabilidad)
3. Anulás la optimización del motor de bases de datos (Índices)
¿Por qué son importantes los alias para un stakeholder no técnico? 
Usando Alias (Lo que necesita ver el Stakeholder)
Ahora, aplicás tu ojo de analista y transformás la consulta usando alias (AS) y comillas para poner espacios y acentos:
SELECT 
    id_venta AS [Número de Factura], 
    fecha_venta AS [Fecha de Compra], 
    total_amount AS [Total Facturado ($)] 
FROM sales;

Número de Factura,Fecha de Compra,Total Facturado ($)
      10042          2026-07-01        150000.00

¿Por qué esto te transforma en un mejor analista?
Evitás malas interpretaciones
Ahorrás reuniones innecesarias
Dejás la pelota lista para el dashboard
