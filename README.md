# Financial Leasing Database — Base de datos para un sistema de leasing financiero

Proyecto académico de **Ingeniería Informática de la Pontificia Universidad Católica del Perú (PUCP)**, enfocado en el diseño e implementación de una base de datos relacional con **Oracle SQL** para representar los principales procesos de una operación de **leasing financiero** (arrendamiento financiero).

## ¿Qué es el leasing financiero?

El **leasing financiero** es una modalidad de financiamiento mediante la cual una entidad arrendadora adquiere un bien elegido por un cliente (arrendatario) y le concede su uso a cambio de cuotas periódicas durante un plazo acordado. Habitualmente, el contrato contempla la posibilidad de que el arrendatario compre el bien al finalizar el periodo, bajo las condiciones pactadas.

Por ejemplo, una empresa que necesita maquinaria puede solicitar una operación de leasing: la entidad financiera compra el equipo al proveedor, la empresa lo utiliza y paga cuotas, y al término del contrato puede ejercer la opción de compra si corresponde.

Este proyecto **modela la información necesaria para registrar y relacionar esas operaciones**. No implementa por sí solo una plataforma bancaria ni un servicio de crédito operativo.

## Objetivo del proyecto universitario

Diseñar una base de datos relacional que permita representar entidades, relaciones y reglas de integridad relacionadas con el proceso de arrendamiento financiero: clientes, solicitudes, cotizaciones, contratos, bienes, cuotas, pagos, seguros y otros participantes.

## ¿Qué contiene la base de datos?

Los scripts proporcionados incluyen **31 tablas**, **33 claves foráneas** y **130 sentencias INSERT** de carga de datos de ejemplo.

Las entidades se agrupan en:

- **Clientes y participantes:** arrendatarios, proveedores, brokers, fiadores o codeudores.
- **Operaciones financieras:** solicitudes, cotizaciones, contratos, cuotas y pagos.
- **Bienes:** tipos de bien, marcas, modelos, bienes financiados, detalles contractuales y actas de entrega.
- **Seguros y obligaciones:** pólizas, siniestros y covenants.
- **Catálogos:** ubicaciones, monedas, impuestos, periodicidades y medios de pago.

## Diseño y tecnologías

- **Motor de base de datos:** Oracle Database.
- **Lenguaje:** Oracle SQL.
- **DDL:** creación de tablas, claves primarias y foráneas, restricciones `NOT NULL`, `UNIQUE` y `CHECK`.
- **DML:** inserción de registros de ejemplo para las tablas del esquema.

## Archivos del repositorio

```text
Financial-Leasing-Database/
├── README.md
└── sql/
    ├── esquema_leasing_financiero.sql
    └── datos_ejemplo_leasing.sql
```

## Cómo ejecutar los scripts

En un esquema de **Oracle Database** con permisos para crear tablas e insertar datos:

1. Ejecutar `sql/esquema_leasing_financiero.sql` para crear las tablas y sus relaciones.
2. Ejecutar `sql/datos_ejemplo_leasing.sql` para cargar los registros de ejemplo.
3. Revisar las tablas `LEA_*` y ejecutar consultas SQL para explorar las relaciones.

Ejemplo de consulta:

```sql
SELECT * FROM LEA_CONTRATOS;
SELECT * FROM LEA_CUOTAS;
SELECT * FROM LEA_PAGOS;
```

**Importante:** los scripts no fueron ejecutados ni validados contra una instancia Oracle durante esta publicación. No incluyen procedimientos almacenados ni triggers.

## Alcance académico

Este repositorio muestra el **modelo físico relacional y sus datos de prueba**. Sirve como evidencia de trabajo con SQL, modelado de bases de datos, integridad referencial y representación de un dominio financiero.

Los registros del DML están destinados a ilustrar operaciones y no deben utilizarse como información de clientes reales ni como fuente oficial de datos financieros.

## Autor

**Danilo Alarcon Mitma**  
Estudiante de Ingeniería Informática — PUCP.
