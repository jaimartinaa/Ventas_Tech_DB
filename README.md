
# RetailPro | Ventas_Tech_DB

## Descripción del proyecto

Proyecto desarrollado para el curso de Data Analytics de Coderhouse, orientado al análisis de ventas de una empresa comercial de productos tecnológicos.

## Objetivos

- Analizar la facturación y el comportamiento comercial.
- Identificar los productos con mayor facturación y volumen de ventas.
- Identificar clientes recurrentes y oportunidades de seguimiento comercial.
- Construir indicadores de facturación, cantidad de pedidos y ticket promedio.
- Documentar el proceso de análisis de datos.

## Herramientas utilizadas

- SQL Server: diseño de consultas y modelo relacional.
- Power Query: extracción, transformación y limpieza de datos.
- Power BI: modelado y visualización de datos.
- DAX: creación de medidas e indicadores.
- GitHub: documentación y almacenamiento de código.
- ChatGPT: asistencia en revisión y documentación.

## Modelo de datos SQL

La base de datos está compuesta por cuatro tablas:

- clientes
- productos
- categorias
- ventas

El conjunto de datos inicial contiene 5 clientes, 6 productos, 4 categorías y 10 registros de ventas.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| ventas_tech_db.sql | Creación de tablas y carga de datos. |
| m4_consultas_negocio.sql | Consultas e indicadores comerciales. |
| m5_consultas_joins.sql | Consultas con JOINs y UNION ALL. |

## Instrucciones de ejecución

1. Descargar los archivos SQL del repositorio.
2. Abrir SQL Server Management Studio.
3. Conectarse a una instancia de SQL Server.
4. Ejecutar ventas_tech_db.sql.
5. Seleccionar la base de datos correspondiente.
6. Ejecutar m4_consultas_negocio.sql.
7. Ejecutar m5_consultas_joins.sql.

## Alcance y limitaciones

Los datos SQL corresponden a un conjunto de datos académico de marzo de 2024.

Los indicadores comerciales se calcularon a partir de los registros originales del proyecto.

La etapa de Power BI utiliza un conjunto de datos ampliado, por lo que sus cifras no deben compararse directamente con las del modelo SQL inicial.

## Uso responsable de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para revisar consultas, generar propuestas de insights y mejorar la documentación.

Las sugerencias requieren revisión crítica y validación contra los datos originales, manteniendo el criterio del analista como filtro de calidad.

## Autora

Jai Martina

Proyecto académico - Data Analytics - Coderhouse.
