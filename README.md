# Universe Database (Relational Database Project)

Este proyecto es parte de la certificación de **Relational Databases** de freeCodeCamp. 
Consiste en la creación de una base de datos PostgreSQL que modela un universo con galaxias, estrellas, planetas y lunas.

## Características:
- **Estructura:** Incluye 5 tablas con relaciones de llaves foráneas.
- **Validación:** Uso de restricciones de datos (UNIQUE, NOT NULL), tipos de datos variados (NUMERIC, TEXT, BOOLEAN) y llaves primarias autoincrementales.

## Cómo reconstruir la base de datos:
Si tienes PostgreSQL instalado, puedes importar el archivo ejecutando:
`psql -U postgres < universe.sql`
