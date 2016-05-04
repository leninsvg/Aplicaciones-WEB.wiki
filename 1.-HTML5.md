
**Estructura HTML5**

La siguiente imagen muestra como se estructura una pagina web, en forma general

![Estructura Pagina Web](https://cloud.githubusercontent.com/assets/13632034/15024399/5cfa8ed0-11fa-11e6-8634-65cf7b50644d.PNG)	

        <!DOCTYPE html>
	<html lang="es">
		<head>
			<!-- Describe información del documento, sumario de la información 
				que contiene -->
			<!-- Definición del tipo de caracteres -->
			<meta charset="utf-8">
			<!-- Información que referencia al contenido de la pagina, la 
			 descripcion en un pequena introduccion de la pagina que es
				visible en caso de realizar una busqueda.-->
			<meta name="description" content="Ejemplo de HTML5 con CSS3">
			<!-- Etiquetas que tienes relacion con nuestro ducmuento,
				Estas van separadas por "," -->
			<meta name="keywords" content="HTML5, CSS3, JavaScript">
			<!-- Especifica el titulo del documento -->
			<title>HTML5 y CSS3</title>
			<!-- COntenido que compartiran todas las paginas
			   stylesheet=Hoja de estilos y href=Direccion  -->
			<link rel="stylesheet" href="estilos.css">
		</head>
		<body>
			<div id="agrupar">
				<!-- Logo, Titulo, Subtitulos -->
				<header id="cabecera">
					<h1>Este es el título principal del sitio web</h1>
				</header>
				<!-- Menu o lista de enlazes Para facilitar la navegacion 
					de la pagina -->
				<nav id="menu">
					<ul>
						<li>principal</li>
						<li>fotos</li>
						<li>videos</li>
						<li>contacto</li>
					</ul>
				</nav>
				<!-- Contiene informacion prinsipal, el contenido de 
					la pagina, las secciones de la pagina -->
				<section id="seccion">
					<article>
						<header>
							<hgroup>
								<h1>Título del mensaje uno</h1>
								<h2>Subtítulo del mensaje uno</h2>
							</hgroup>
							<time datetime="2011-12-10" pubdate>publicado 10-11-2013</time>
						</header>
							Este es el texto de mi primer mensaje
						<figure>
							<img src="https://cloud.githubusercontent.com/assets/13632034/15024399/5cfa8ed0-11fa-11e6-8634-65cf7b50644d.PNG">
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
				<!-- Seccion del documento que generalmente guada enlaces a las redes 
					sociales, propaganda, etc -->
				<aside id="columna">
					<blockquote>Mensaje número uno</blockquote>
					<blockquote>Mensaje número dos</blockquote>
				</aside>
				<!-- Informacion del sition web o pagina, Es el pie
					de pagina -->
				<footer id="pie">
					&copy; Script BC Todos los Derechos Reservados  2013
				</footer>
			</div>
		</body>
	</html>