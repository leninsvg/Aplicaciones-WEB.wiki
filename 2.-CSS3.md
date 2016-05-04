## Tipos de Estilo

En la practica se ara uso de Archivos externos. Pero a continuación describo el resto  de tipos de estilos.

### Estilos en linea

En una misa etiqueta se proporciona un estilo que se quiera aplicar. Este método esta en desuso, solo se usa para hacer pruebas.

    <p style="font-size: 20px"> Hola </p>

### Estilos enbevidos

Estos estilos van en la cabecera en el head.
   <head>
      <style>
          p {font-size:20px}
      </style>
   </head>

En el ejemplo escrito todas las etiquetas de parrafo se ven afectadas.

### Archivos Externos

Son estilos portables y para su uso se hace la referencia de la pagina de estilo. Este es el mejor método para usar estilos

      <link rel="stylesheet" href="../CSS/estilos.css">


# CSS3 Metodos

Los Estilos se usan de la siguiente manera.

### Selector Universal

	/*Selector Universal, Se utliza a todos los elemntos
		de la pagina web
	*/
	* {
	margin: 0px;
	padding: 0px;
	}

### Por uso de etiquetas

	/*Con el uso de las palabras clave se dice que todos los elementos que 
		esten en el grupo de pabras tendran el Stylo a continuacion
	*/
	header, section, footer, aside, nav, article, figure, figcaption,
	hgroup{
	display: block;
	}

### Referencia Por ID

En caso que se quiera ocupar estilos específicos a cada elemento. Para construir un estilo con id Se tiene la siguiente sintaxis.

	#agrupar {
		width: 90%; /*Ancho del contenedor*/
		margin: 15px auto; /*auto= margen superior e inferior*/
		text-align: left; /*text-align es hereditaria por lo tanto 
							debemos regresarla a su configuración normal*/
	}

Para su uso se llama al id de la siguiente manera

	<nav id="agrupar">
		<ul>
			<li>principal</li>
			<li>fotos</li>
			<li>videos</li>
			<li>contacto</li>
		</ul>
	</nav>


# Elementos Estructura

### En bloque

Esta compuesto por los header, nav, div, footer,etc.
Se posiciona un bloque sobre otro.

Bloque1

Bloque2

Bloque3

**Sintaxis**

        #menu li {
		display: block;
		list-style: none;
		padding: 5px;
		font: bold 14px verdana, sans-serif;
	}

**Uso**

	<nav id="menu">
		<ul>
			<li>principal</li>
			<li>fotos</li>
			<li>videos</li>
			<li>contacto</li>
		</ul>
	</nav>

**Resultado**

![Bloque](https://cloud.githubusercontent.com/assets/13632034/15031192/849c1de2-121c-11e6-85a3-0cb5ae4392e3.PNG)

### Inline bloque

Los bloques estan posicionados de lado a lado

Bloque1 Bloque2 Bloque3

**Sintaxis**

        #menu li {
		display: inline-block;
		list-style: none;
		padding: 5px;
		font: bold 14px verdana, sans-serif;
	}

**Uso**

	<nav id="menu">
		<ul>
			<li>principal</li>
			<li>fotos</li>
			<li>videos</li>
			<li>contacto</li>
		</ul>
	</nav>

**Resultado**

![INline](https://cloud.githubusercontent.com/assets/13632034/15031223/b7bb5fda-121c-11e6-912a-04000a3b7eea.PNG)

# Class (Clases)

Las clases son usadas en HTML5 sirve de manera muy similar a las referencias por ID. La sintaxis de una clase es la siguiente:

**Sintaxis**

	/*Uso de Clases
	*/
	.h1 {
		color: red;
	}

**Uso**

	<!-- Se esta haciendo el uso de una clase para pintar
		la pabra de un color diferente -->
	<header id="cabecera">
		<h1 class="h1">Este es el título principal del sitio web</h1>
	</header>


## Referencias a una clase

### Referencias por tipo de elemento

Una clase se puede hacer referencias complejas, es decir especificar los elementos que van a hacer afectados. Por ejemplo si yo especifico referencio a mi clase con un párrafo, esta sera de uso exclusivo para los párrafos. No importa que se ponga en otro lado, no sera afectada a menos de tratarse de un párrafo. Por ejemplo:


**Sintaxis**

	/*Uso de Clases
	*/
	/*Referencias a una clase*/
	h2.head1{
		color: green;
	}

**Uso**

	<hgroup>
		<h1 class="head1">Título del mensaje uno</h1>
		<h2 class="head1">Subtítulo del mensaje uno</h2>
	</hgroup>

**Resultado**

![Resultado](https://cloud.githubusercontent.com/assets/13632034/15029275/7b788b6a-1212-11e6-971d-2804fed93606.PNG)

### Referencias por atributo

Con el uso de esta referencia se puede asignar estilos en función de los atributos de un elemento es decir. Que si tengo un elemento un titulo con nombre="nombre1". Todos los titulos que tengas este mismo nombre serán afectados por el Estilo.

**Sintaxis**

        /*Referencias por atributo
		En funcion del tipo de elemento y el valor del atributo puedo dar 
		estilo simultáneamente a todos los que coincidan con 
		el valor de sus atributos
	*/

	h3[prefix="prueba"]{
		font-size: 20px;
		color: blueviolet;
	}

En caso de no filtrar por tipo de elemento

	[prefix="prueba"]{
		font-size: 20px;
		color: blueviolet;
	}


**Uso**
	
	<h3 prefix="prueba">Prueba 2</h3>
	<h2 prefix="prueba">Prueba 3</h2>
	<h3 prefix="prueba">Prueba 4</h3>
	<h1 prefix="prueba">Prueba 5</h1>


**Resultado**

![Referencia por atributo](https://cloud.githubusercontent.com/assets/13632034/15030294/19ebae0e-1217-11e6-9951-99ac5c8f288a.PNG)

**mas usos**

![Mas usos](https://cloud.githubusercontent.com/assets/13632034/15030567/a6b0b20c-1218-11e6-8efc-75af55cd277f.PNG)

## Ejemplo Completo

### CSS3 Extencion css
	/*Selector Universal, Se aplica a todos los elementos
		de la pagina web
	*/
	* {
	margin: 0px;
	padding: 0px;
	}
	/*Con el uso de las palabras clave se dice que todos los elementos que 
		esten en el grupo de pabras tendran el Stylo a continuacion
	*/
	header, section, footer, aside, nav, article, figure, figcaption,
	hgroup{
	display: block;
	}

	h1 {
	font: bold 20px verdana, sans-serif;
	}
	h2 {
	font: bold 14px verdana, sans-serif;
	}

	body {
	text-align: center;
	}
	/*En este caso agrupar es el identificador de este estilo. Quiere decir 
		que para ser usado tiene que llamarce al id del estilo
	*/
	#agrupar {
		width: 90%; /*Ancho del contenedor*/
		margin: 15px auto; /*auto= margen superior e inferior*/
		text-align: left; /*text-align es hereditaria por lo tanto 
							debemos regresarla a su configuración normal*/
	}
	/*Uso de Clases
	*/
	.head2 {
		color: red;
	}
	/*Referencias a una clase*/
	h2.head1{
		color: green;
	}

	#cabecera {
		background: #FFFBB9;
		border: 1px solid #999999;
		padding: 20px;
	}

	#menu {
		background: #CCCCCC;
		padding: 5px 15px;
	}
	#menu li {
		display: inline-block;
		list-style: none;
		padding: 5px;
		font: bold 14px verdana, sans-serif;
	}

	#seccion {
		width: 70%;
		margin: 20px;
		float: left;
	}

	#columna {
		width: 20%;
		margin: 20px 0px;
		float: left;
		padding: 20px;
		background: #CCCCCC;
	}

	#pie {
		clear: both;
		background: #CCCCCC;
		text-align: center;
		padding: 20px;
		border-top: 2px solid #999999;
	}

	article {
		background: #FFFBCC;
		border: 1px solid #999999;
		padding: 20px;
		margin-bottom: 15px;
	}

	article footer {
		text-align: right;
	}

	time {
		color: #999999;
	}

	figcaption {
		font: italic 14px verdana, sans-serif;
	}

### HTML5 extencion html

	<!DOCTYPE html>
	<html lang="es">
		<head>
			<meta charset="utf-8">
			<meta name="description" content="Ejemplo de HTML5 con CSS3">
			<meta name="keywords" content="HTML5, CSS3, JavaScript">
			<title>HTML5 y CSS3</title>
			<!-- Sirve para hacer referncia a los stilos 
				existentes -->
			<link rel="stylesheet" href="../CSS/estilos.css">
		</head>
		<body>
			<div id="agrupar">
				<!-- Se esta haciendo el uso de una clase para pintar
					la pabra de un color diferente -->
				<header id="cabecera">
					<h1>Este es el título principal del sitio web</h1>
				</header>
				<nav id="menu">
					<ul>
						<li>principal</li>
						<li>fotos</li>
						<li>videos</li>
						<li>contacto</li>
					</ul>
				</nav>
				<section id="seccion">
					<article>
						<header>
							<hgroup>
								<h1 class="head1">Título del mensaje uno</h1>
								<h2 class="head1">Subtítulo del mensaje uno</h2>
								<h3 class="head1">Prueba 3</h3>
							</hgroup>
							<time datetime="2011-12-10" pubdate>publicado 10-11-2013</time>
						</header>
							Este es el texto de mi primer mensaje
						<figure>
							<img src="http://minkbooks.com/content/myimage.jpg">
							<figcaption>
								Esta es la imagen del primer mensaje
							</figcaption>
						</figure>
						<footer>
							<p>comentarios (0)</p>
						</footer>
					</article>
					<article>
						<header>
							<hgroup>
								<h1>Título del mensaje dos</h1>
								<h2>Subtítulo del mensaje dos</h2>
							</hgroup>
							<time datetime="2011-12-15" pubdate>publicado 05-11-2013</time>
						</header>
							Este es el texto de mi segundo mensaje
						<footer>
							<p>comentarios (0)</p>
						</footer>
					</article>
				</section>
				<aside id="columna">
					<blockquote>Mensaje número uno</blockquote>
					<blockquote>Mensaje número dos</blockquote>
				</aside>
				<footer id="pie">
					&copy; Script BC Todos los Derechos Reservados  2013
				</footer>
			</div>
		</body>
	</html>



## Bibliografia 

https://www.youtube.com/watch?v=Pk1hrQn2rrk