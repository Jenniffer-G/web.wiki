# Análisis de Movimientos Transaccionales
## Descripción General
### Caso WWImporters
Wide World Importers[^1] es un importador y distribuidor de productos de primera categoría, que funciona desde el área de la bahía de San Francisco. Como mayorista, los clientes de WWI son principalmente empresas que revenden a individuos. WWI vende a los clientes de venta al por menor en el Estados Unidos como tiendas especializadas, supermercados, almacenes informáticos, tiendas de atracción turística y otras personas. WWI también vende a otros mayoristas a través de una red de agentes que promocionan los productos en el nombre de WWI. A pesar de que todos los clientes de WWI se basan actualmente en el Estados Unidos, la empresa está intentando impulsar la expansión en otros países.

WWI compra mercancías de proveedores, incluidos los fabricantes de la novedad y el juguete, y otros mayoristas. Almacenan las mercancías en el almacén de WWI y reordenan a los proveedores según sea necesario para satisfacer los pedidos de los clientes. También compran grandes volúmenes de materiales de embalaje y los venden en cantidades más pequeñas, por comodidad para los clientes.

Los objetivos de Wide World Importers son:

* Ofrecer a los clientes productos que deseen cuándo y dónde lo deseen
* Dar un servicio de calidad que maximice las ganancias por ventas
* Optimizar el manejo de inventario de los productos

## Contenido del Notebook
1. Importación de Librerías
Se importan las librerías necesarias para el análisis de datos, tales como PySpark y Pandas, así como Matplotlib para la visualización de los datos.


2. Configuración de la Sesión de Spark
Se configura la sesión de Spark para poder utilizar sus funcionalidades.


3. Carga de Datos
Se cargan los datos de transacciones en un DataFrame de Spark.


4. Análisis de Frecuencia Diaria de Movimientos
Se agrupan los datos por fecha de transacción y se cuenta el número de movimientos por día.


5. Visualización de Resultados
Se convierte el DataFrame de Spark a un DataFrame de Pandas para facilitar la visualización de los resultados.

### Análisis del Reporte
Estructura de los Datos:

* 10 variables y 204,292 registros.
* Variables: 6 numéricas, 2 categóricas, 1 booleana, 1 datetime.
* Sin datos vacíos en las columnas principales.
* Tamaño en memoria: 16 MB.
* Sin registros duplicados.

### Variables:

* TransaccionProductoID: 100% de valores distintos, alta cardinalidad.
* ClienteID: 0.5% de valores distintos, indicando transacciones recurrentes.
* ProveedorID: Distribución relativamente amplia.
* FechaTransaccion: 140,038 registros con el formato correcto (68.5%).

### Correlaciones:

* Correlaciones significativas (Spearman) entre algunas columnas, indicando información redundante.
* Conclusiones de Consultoría
* Para satisfacer las necesidades de WWImporters, es posible implementar una solución de analítica 1.0 para comprender el comportamiento de clientes y vendedores a partir de las órdenes de venta. Es esencial corregir los datos y obtener clarificaciones adicionales del negocio para asegurar la precisión del análisis.

### Recomendaciones
Limpieza de Datos: Corregir los formatos incorrectos en la columna FechaTransaccion.
Análisis Adicional: Investigar la alta cardinalidad de TransaccionProductoID y su impacto en el análisis.
Clarificación del Negocio: Obtener más detalles sobre las relaciones entre ClienteID y ProveedorID para entender mejor las correlaciones observadas.