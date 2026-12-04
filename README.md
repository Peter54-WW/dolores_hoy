Dolores Hoy - Flutter con 5 APIs gratuitas y seguridad

Tablero con clima (Open-Meteo), tipo de cambio (Frankfurter), días festivos (Nager.Date), Wikipedia y la foto astronómica de la NASA (APOD, con clave). Construido con TDD siguiendo el Manual paso a paso con TDD - 5 APIs con buenas prácticas de seguridad: un solo ClienteSeguro (solo HTTPS, timeout, límite de 1 MB, JSON validado), claves fuera del código, entradas y salidas validadas (path injection, soloHttps, media_type) y resiliencia: si una API cae, las otras cuatro siguen.


APK

Lista para instalar: apk/DoloresHoy.apk (16.3 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK es para teléfonos arm64 (prácticamente todos los Android de los últimos años). Para instalar: copia el .apk al teléfono, ábrelo y acepta instalar apps de origen desconocido.

La clave de la NASA no está en el código: entra al compilar. Sin clave se usa DEMO_KEY (límite muy bajo):

flutter build apk --release --target-platform android-arm64 --dart-define-from-file=secrets.json

secrets.json no se sube al repositorio; copia secrets.json.example y pon tu clave de api.nasa.gov.


Estructura

lib/dominio/: excepciones (mensajeSeguro) y modelos (Clima, TipoCambio, Festivo, ResumenWiki, FotoAstronomica).

lib/datos/: cliente_seguro (la única puerta a internet), config_claves y servicios (una clase por API).

lib/presentacion/: tablero_viewmodel (Carga<T> por tarjeta) y pantalla_tablero.

lib/main.dart: el arranque de la app.

test/: ayudas, cliente_seguro_test, servicios_test, seguridad_test, tablero_viewmodel_test

secrets.json.example: plantilla sin secretos.


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. Al correr flutter test con lib/ todavía vacía, nada compila.

![](capturas/error_01_rojo_no_compila.png)


2. Error real atrapado por una prueba.

redactar() ocultaba la clave con uri.replace(queryParameters: ...), pero Uri codifica los asteriscos y el log quedaba como api_key=%2A%2A%2A. La prueba "oculta la clave pero conserva el resto" falló (Expected: contains 'api_key=***'). Se corrigió armando la query a mano, con *** literal para los secretos.

![](capturas/error_02_redactar.png)


3. Refactor: limpiar sin romper nada.

flutter analyze señaló avisos de estilo. Se corrigieron y se volvió a analizar hasta dejar flutter analyze limpio.

4. Verde: las 39 pruebas pasan.

Las 39 pruebas del proyecto pasan tras completar el ciclo de desarrollo y correcciones (ver la sección Pruebas de escritorio).

5. Compilación del APK.

El APK de liberación se compila en modo release para android-arm64.


Qué cubren las pruebas

Cliente seguro: rechaza http:// sin hacer la petición, acentos, cabeceras Accept y User-Agent, 429, 500, sin red, timeout, límite de tamaño, HTML en lugar de JSON.

Logs: redactar oculta api_key=*** y conserva lo demás.

5 APIs: clima y coordenadas, tipo de cambio, festivos desde hoy (frontera), Wikipedia con path injection, NASA con y sin clave, video, http, 403.

Seguridad: ConfigClaves nunca imprime la clave, DEMO_KEY, clave vacía, mensajeSeguro no filtra detalles, soloHttps.

Tablero: 5 tarjetas listas, una API caída no tumba a las demás, sin internet no truena, estado de carga.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 39 pruebas y todas pasan.

1. cliente_seguro_test.dart (11 pruebas): solo HTTPS, cabeceras, errores 429 y 500, sin red, timeout, límite de tamaño, HTML en lugar de JSON y redactar para los logs.

![](capturas/01_cliente_seguro_test.png)

2. seguridad_test.dart (7 pruebas): ConfigClaves, mensajeSeguro y soloHttps.

![](capturas/02_seguridad_test.png)

3. servicios_test.dart (17 pruebas): las 5 APIs: clima, tipo de cambio, festivos, Wikipedia y NASA.

![](capturas/03_servicios_test.png)

4. tablero_viewmodel_test.dart (4 pruebas): las 5 tarjetas cargan, una API caída no afecta a las demás, sin internet la app no se cae y el estado de carga.

![](capturas/04_tablero_viewmodel_test.png)

5. Todas las pruebas juntas (flutter test): 39 pruebas, todas pasan.

![](capturas/05_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Tablero completo

![](capturas/app_01_tablero.png)

Foto de la NASA

![](capturas/app_02_nasa.png)

Error: modo avión

![](capturas/app_04_modo_avion.png)


Qué probar en la app

Todo bien: abre la app con internet. Resultado: las 5 tarjetas se llenan casi al mismo tiempo.

Sin internet: activa el modo avión y jala para recargar. Resultado: las 5 tarjetas muestran un mensaje amable.


Cómo correr el proyecto

flutter pub get

flutter test

flutter run
