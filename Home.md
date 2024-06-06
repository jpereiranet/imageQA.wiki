ImageQA nos permite realizar las siguientes operaciones:

1º Cargar una imagen para un análisis sencillo, o cargar múltiples imágenes imágenes para un análisis por lotes

2º Cargar un archivo de referencia (CGATS FILE) en formato CGATS con la colorimetría de nuestra carta o escala a analizar. Aunque por ejemplo, el archivo de referencia de nuestra Colorchecker contenga los parches neutros, debemos configurar dos archivos de referencia, uno para los cálculos de Delta-e  y otro que solo contenga la escala densitométrica para los análisis de OECF.

3º Elegir el tipo de carta (TARGET TYPE) que estamos usando, es decir, el tipo de carta. Por ahora los tipos de carta soportados son:

* Familia Colorchecker (Classic, Mini, Passport, etc)
* Colorchecker SG
* Kodak Q13
* IT8

Para las cartas Colorchecker se adjunta un archivo de referencia por defecto, aunque sea igualmente  recomendable cargar nuestro propio archivo. Para cartas IT8 y escalas Q13 es necesario cargar nuestros archivos de referencia.

4º Si fuese de interés podemos cambiar el perfil de color de la imagen de nuestro repositorio del perfiles del sistema o un directorio que nosotros determinemos en los ajustes. Este proceso hace una  tarea de re-asignación del perfil, lo que nos permite comprobar las cualidades de diferentes perfiles sobre una misma imagen sin la necesidad de crear múltiples imágenes. El cambio de perfil afectará tanto al Delta-e como a la OECF.

Finalmente se ejecuta el análisis pertinente:

1. [Delta-e](https://github.com/jpereiranet/imageQA/wiki/Delta-%E2%80%90-e)
1. [OECF](https://github.com/jpereiranet/imageQA/wiki/OECF)
1. [Caída de luz](https://github.com/jpereiranet/imageQA/wiki/Uniformidad)
1. [MTF, LSF, ESF](https://github.com/jpereiranet/imageQA/wiki/Resoluci%C3%B3n-SFR-MTFp)
1. [Ruido](http://imageqa.jpereira.net/ES/features-NOISE.php)
1. Proceso por lotes: deltas, OECF, Ruido y Sensitometría
1. Desde el menú de ajustes, aunque la ruta a nuestro directorio donde se almacenan los perfiles ICC por defecto se resuelve automáticamente, podemos ajustar dicho directorio manualmente.
1. En el diálogo de información de cámara, debemos introducir los datos de nuestro sensor para poder calcular ciertas métricas de la MTF. Los datos que se solicitan se extraen dentro de lo posible de los metadatos de cámara y nuestra imagen, pero dichos datos pueden no estar presentes o ser precisos por lo que es necesario revisarlos con cada imagen que se cargue.
1. [Distorsiones de lente](https://github.com/jpereiranet/imageQA/wiki/Distorsiones-y-aberraciones-de-lente)
1. [Noise Power Spectrum](https://github.com/jpereiranet/imageQA/wiki/Noise-Power-Spectrum)
1. [Referencia completa](https://github.com/jpereiranet/imageQA/wiki/Referencia-completa)
