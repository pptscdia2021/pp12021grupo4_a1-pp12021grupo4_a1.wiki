**Se definieron 4 SPRINTS**

**SPRINT 1:** Programación Estructurada - Objetivo 1 y objetivo 2 

BOLSA DE MADRID = WEBSCRAPPING
- Se crea el código que toma los datos de una tabla de la web https://www.bolsamadrid.es/esp/aspx/Mercados/Precios.aspx?indice=ESI100000000
- Estos datos obtenidos se guardan en un archivo CSV.
- Desde este CSV se arma un data frame para mostrar los datos recolectados en una tabla. 
- Obtenida la tabla la ordenamos de mayor a menor para obtener las dos acciones de mayor ganancia y de mayor perdida.

YFINANCE = API
- Como yfinance trae un data frame por cada accion consultada, lo primero que se hizo fue recolectar el dato de cuatro acciones (que también coticen en Bolsa de Madrid) en solo data frame.
- Luego este data frame se guarda en un archivo tipo CSV.
- Se obtienen las dos acciones de mayor ganancia y de mayor perdida.
 

**SPRINT 2:** Programacion Estructurada - Objetivo 3 y objetivo 4
Ya obtenidos los dos datas frames de ambas fuentes de datos:
- Se seleccionan de Bolsa de Madrid las mismas cuatro acciones que consultamos desde yfinance.
- Como estas cuatro acciones no tienen el mismo nombre, creamos una columna donde se le asigna un short name a cada una para luego poder compararlas. 
- Para poder hacer una comparación entre ambas bolsas se compararon los valores de cierre.
- Se graficó esta situación de comparación de cierre de ambas bolsas. 

**SPRINT 3:** TP_Base de Datos

**SPRINT 4:** POO

CLASE "Bolsa_madrid"
ATRIBUTOS: 
- url
- ruta_descarga
METODOS:
- buscar_datos
- crear_csv
- lee_csv
- max_valor
- min_valor
- to_max_valor
- to_min_valor

CLASE "Yfinance"
ATRIBUTOS: 
- array_monedas
- ruta_descarga
METODOS:
- df_monedas
- guardar_csv
- max_valor
- min_valor
- to_max_valor
- to_min_valor




