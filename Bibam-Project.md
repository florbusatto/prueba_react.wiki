**Prueba - Bibam Group -**

El siguiente ejercicio fue desarrollado para Bibam Group. La prueba consiste en maquetar la imagen de portada del link de referencia: https://html5up.net/telephasic

**A continuación se detallan los recursos empleados, estructura de archivos e indicaciones para instalar y correr el proyecto en un entorno local.**

**Stack Tecnológico utilizado:**

* Webpack
* React
* Styled Components

**Fuente Tipográfica:**

Source Sans Pro: https://fonts.google.com/specimen/Source+Sans+Pro. La fuente se encuentra en el archivo index.html de la carpeta "public" del proyecto.

**Device**

Maquetado disponible para versión desktop.

**Estructura de archivos y su uso**

El proyecto fue realizado empleando create-react-app. A continuación detallaré cada una de las carpetas que lo componen y su función.

****prueba_react:**** carpeta principal del proyecto que contiene la aplicación "my-app". 

**my-app: **carpeta que contiene la aplicación conformada por subcarpetas y archivos que se citan a continuación:

* node_modules: directorio que se crea cuando ejecutamos el comando npm install, contiene todas las dependencias del proyecto.
* src: carpeta en la cual se encuentra todo el código de la app distribuido en archivos y la subcarpeta "components".A saber:

**src/components:**en esta carpeta se encuentran los componentes React. Este proyecto cuenta con 6 componentes:

  1. Wrapper: Componente que funciona a modo de "div" contenedor.

  1. Link: Componente que engloba los links "Dropdown", "Left Sidebar", "Right Sidebar" y "No Sidebar". El nombre es solo 
  a modo de referencia, en el maquetado no hay links funcionales.

  1. Title: Componente que hace referencia al titulo central de la home maquetada:"Telephasic is a responsive site 
  template by HTML5 UP".

  1. Subtitle: Componente en el que se estila el subtitulo de la pieza maquetada: "Designed and built by AJ and released 
  for free under the Creative Commons Attribution 3.0 license".

  1. Button: Componente que incluye el estilado del botón "TELEPHASIC" que aparece en el centro de los "links".

  1. SecondButton: En este caso este "component", incluye al botón blanco en el que se cita la leyenda: "Get this party 
  started ".

_src/app.css y scr/index.css:_ archivos de css con estilos generales y predeterminados para nuestro proyecto. App.css es el css que se aplica al componente App de React e index.css es el css general de la aplicación. En el proyecto ninguno de estos dos archivos fueron modificados, los estilos se trabajaron en cada componente de la carpeta "components".

* src/app.js: archivo de inicio principal de nuestro proyecto. En el se renderizan los distintos componentes para mostrarlos visualmente.

* src/index.js y src/App.test.js: En index.js se encuentran importados todos los recursos de la esctructura básica de la App, a saber: React, ReactDOM, index.css, App y ServiceWorker.

1. package.json: para gestionar nuestras dependencias, también usado para las reglas babel.
1. webpack.config.js, webpack.config.prod.js: archivos de configuración webpack para modo desarrollo y producción, respectivamente.

****Setup****

Para poder instalar el proyecto e iniciarlo, realizar los siguiente pasos:

1. Al acceder al repositorio del presente proyecto, clonar el mismo en tu PC.
2. Una vez que se encuentre disponible en la PC, se sugiere copiarla al escritorio para un acceso más simple a la información. Una vez realizados estos pasos abrir la consola de preferencia y ejecutar las siguientes acciones para correr el proyecto en el entorno local:

* Posicionarse en la carpeta del proyecto a través del comando:

cd ~/Desktop/prueba_react/my-app 

(Ubicación a modo de ejemplo)

* Una vez que se ha accedido a la misma ejecutar:

npm start

Esto permite correr la App e iniciar el entorno.

* Para poder visualizar la maqueta acceder en el browser a: http://localhost:3000 . En el caso de que se desee ver si hay algún error puede accederse a la consola del browser, haciendo click derecho sobre la pantalla y accediendo a "Inspeccionar".


