Sirve para almacenar Stilos de Letra personalizados a traves de los cules se dara un estilo personalizado a una pagina web.

### Adquisición
 
Para poder hacer uso de un Font es nesesario descargarlo para lo cual se lo ara a traves del siguiente link.

https://www.fontsquirrel.com/

En este link se prodra encontrar un conjunto de Fonts, a los que se tendrá acceso y descargar.

Cabe recalcar que hay fonts pagados y gratis. Esta pagina caracteriza a los fonts gratuitos cono Download TTF

![Fonts Descarga](https://cloud.githubusercontent.com/assets/13632034/15053800/e0da1034-12c9-11e6-8141-705a45f38361.PNG)

Una vez que se descarga un font, este mismo contien varios archivos.ttf, Usted debera escoger el archivo que mas le gusto y obtener el stilo de ese archivo. Para esto se dirigen al siguiente link: https://www.fontsquirrel.com/tools/webfont-generator.

En este link suben el archivo.ttf que les gusto, y a partir de este generan un stilo que podrá ser usado en su pagina HTML5. la carpeta que contiene el estilo guarda muchas cosas mas, las cuales deveran copiar en un nuevo directorio de su proyecto quedando del siguiente modo: 

![Font Directorio](https://cloud.githubusercontent.com/assets/13632034/15054043/23e4ddc2-12cb-11e6-8a0a-257bbf991aba.PNG)

### Uso

Para su uso se tiene que realizar dos pasos.

1. Importar en su pagina HTML5 el estilo **stylesheet.css**

    <link rel="stylesheet" href="../Font/stylesheet.css" />


1. El archivo stylesheet.css del font tiene una estructura similar a la siguiente:

	@font-face {
		font-family: 'alleritalic';
		src: url('aller_it-webfont.eot');
		src: url('aller_it-webfont.eot?#iefix') format('embedded-opentype'),
			 url('aller_it-webfont.woff2') format('woff2'),
			 url('aller_it-webfont.woff') format('woff'),
			 url('aller_it-webfont.ttf') format('truetype'),
			 url('aller_it-webfont.svg#alleritalic') format('svg');
		font-weight: normal;
		font-style: normal;
	}

 Una A partir del nombre **'alleritalic'** se podrá hacer uso de este font. Para llamarlo se lo ara desde el archivo que guarda los estilos de tu pagina.

 **Sintaxis**

	#titulo {
		/*Aqui se llama entre comillas al tipo de letra 
			ya que es un stilo externo
		*/
		font: bold 36px "alleritalic", verdana, sans-serif;
		color: brown;
	}

 con esto podra hacer uso de su Font cuando lo requiera.
