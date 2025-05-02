[commit del código](https://github.com/js-rom/test-app-frontend/tree/3ce06ed518ec50b49e471b6af8f21066f31de32f)

Proponer y seguir las pautas marcadas por la arquitectura es clave para mantener escalabilidad, mantenibilidad y calidad del código a medida que crece tu aplicación. Aquí te explico las razones más importantes:

1. Escalabilidad: Una buena arquitectura permite organizar el proyecto por módulos, componentes y servicios, haciendo que sea fácil de extender sin generar caos.
2. Mantenibilidad: Separar responsabilidades (como lógica de negocio en servicios, vistas en componentes y rutas en módulos) hace que cualquier desarrollador pueda entender y modificar el código sin romper otras partes.
3. Reutilización de código: Permite crear componentes y servicios reutilizables en distintas partes de la app, evitando duplicaciones y errores.
4. Testeabilidad: Una estructura bien definida favorece el testing unitario y de integración, facilitando el uso de herramientas.
5. Buen rendimiento y carga modular: Angular aprovecha el lazy loading si la arquitectura modular está bien definida, cargando solo lo necesario y mejorando la experiencia de usuario.
6. Trabajo en equipo: Una arquitectura clara facilita el trabajo colaborativo, donde varios equipos pueden trabajar en módulos separados sin conflictos.

## Diagrama de paquetes de la arquitectura en Angular. 

![package-diagram](https://github.com/user-attachments/assets/d38faab9-1672-4023-a71e-0b91349c4bab)

[package-diagram.txt](https://github.com/user-attachments/files/20010277/package-diagram.txt)

### Descripción de los principales paquetes

- App:
    - features
        - home: página principal de la aplicación que contien una jerarquía de carpetas con las partes fijas de la aplicación como son el head, foot, body. A su vez contendrá sub rutas a todos los casos de usos de students
        - admin: sofware for employees of the business to manage stundents, courses and cuestionaires.
    - shared: pueden aparecer en distintos niveles de la aplicación y se utiliza para contener elementos comunes de varios componentes que está en un mismo nivel jerárquico. El paquete shared en el primer nivel jeráquico es utilizado por toda la aplicación. La diferencia entre este paquete shared y el core es que está orientado a la aplicación mientras que el core es general para todas las aplicaciones.
        - generic components
        - dialogs
        - pipes
        - end points
    - core: contiene elementos genéricos que son comunes a todas las aplicaciones Angular
        - AuthService
        - HttpService
        - Interceptor
        - ...

Es recomendable no partir demasiado, por ejemplo en shared si solo tenemos menos de 20 clases es recomendabla tener todos las clases en ficheros si organizar en carpetas y a medida que vamos creciendo en cantidad empezamios a organizar en carpoetas por naturaleza de las clases.

De igual forma no es obligatorio tener una carpeta por componente, si por ejemplo el caso de uso item tiene una vista para crear item y otra para actualizar item es perfectamente normal que estas clases convivan dentro de la misma carpeta, si no crece demasiado la jerarquía de paquetes.

## Estructura de componentes orientada a las vistas

La organización de carpetas la haremos orientada a la vista, cada porción de la vista se traduce en una carpeta con un componente.

![view-oriented-package-estructure](https://github.com/user-attachments/assets/f5ad9226-9cf2-41f8-98b9-c42c3e0329b1)

[view-oriented-package-structure.txt](https://github.com/user-attachments/files/20011307/view-oriented-package-structure.txt)


Incluiremos un componente principal vacio simplemente con la gestión de rutas para incorporar diferentes componentes. Los dos componenetes principale a incorporar serán home y admin.

- home: tendremos un componente cabecera, un enrutador para presentar el cuerpo variable y otro compoenente con el pie de página.
En el body variable de home es donde se incluirán cada una de las carpetas con la feature de student pertinentes como courses, cuestionaires, califications, etc..

- admin: tendremos un componente cabecera, un enrutador para presentar el cuerpo variable y otro compoenente con el pie de página. En el body variable de admin es donde se incluirán cada una de las carpetas con la feature de admin pertinentes como students, courses, cuestionaires, califications, etc..

## Enrutamiento principal con lazy loading

Como hemos analizado en el punto anterior tenemos dos casos de uso muy diferenciados, por un lado tenemos a lo alumnos y por otro lado al adminsitrador de la plataforma. Por Ello vamos a cargar estos componetes raiz con lazy loading así  cada tipo de usuario no tendrá que cargar el código de la aplicacióm completa sino solo la parte que necesita.

- Por un lado tendremos el componente princcipal app.component vacio solo con un router-outlet.
- app.component enrutará a uno de los dos compoentes principales definidos en app.routes (home, admin) y estos componentes se cargarán perezosamente cuando entremos a su ruta.
- A su vez, cada unos de estos componetes tiene un route-outlet para mostrar sus subcomponetes. Estos subconmponentes estarán definicos en app.routes como sus children.

Rutas principales:
Si no ponemos nada redirige a home/wellcome así que esta es nuestra página princiapl. En caso de enrutar a home o shop se hace la carga de ese componente bajo demanda.

app.routes.ts con lazy loading

![image](https://github.com/user-attachments/assets/ec305442-1157-4e66-b2fd-222e623459ad)

