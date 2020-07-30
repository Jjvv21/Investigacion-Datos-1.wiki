La terminología referida a la computación en la nube en su trasfondo más allá de un concepto monolítico, representa una arquitectura donde se conjugan las tecnologías:
#
i)	Software como servicio (SaaS: Software as a Service)
#
ii)	Plataforma como servicio (PaaS: Plataform as a Service) 
#
iii)	Infraestructura como servicio (IaaS: Infraestructure as a service)
#
De la misma forma, bajo el mismo término se le llama la evolución de las tecnologías grid o tecnologías en malla, donde se facilitan capacidades de supercomputación en modo servicio, correspondientes a un pasado no muy lejano y las cuales aún se relacionan en determinados ámbitos [1]. 
El avance de la computación en la nube empezó por medio de grandes empresas de servicios de internet como lo son Google y Amazon, los mismos construyeron  su propia infraestructura. A partir de ese momento surgió una arquitectura, un sistema de recursos divididos de manera horizontal, introducidos como servicios virtualizados de TI (tecnologías de información) escalados colosalmente y manejados como como recursos agrupados y configurados continuamente. El arquetipo de esta arquitectura tiene como origen o cimiento en “Las granjas de servidores”, estas eran similares en su arquitectura al procesamiento en red (grid), sin embargo, mientras que las redes se utilizan para aplicaciones de procesamiento técnico con un acoplamiento más bien débil, la nube por otra parte orientó sus aplicaciones a los servicios de Internet. Aunque el empleo de este modelo es reciente, la idea no es nueva ya que se ha discutido en el medio desde hace algunos años con distintos nombres como: “utility computing”, computación en demanda, computación elástica, o “grid computing” [2].
Al ser una arquitectura modelada con cierta complejidad se necesita administración o gestión y también posicionamiento o localización, aquí es donde se hacen presentes los modelos de despliegue. El NIST [3], clasifica los modelos de despliegue de las infraestructuras y servicios en nube con un posicionamiento el cual se muestra de la siguiente manera. 
#
1.	Nube Privada
2.	Nube Pública 
3.	Nube Comunitaria 
4.	Nube Híbrida 
#
Si se habla de nube publica nos referimos cuando la infraestructura está preparada para el uso exclusivo de una única organización que comprende varios consumidores (por ejemplo, unidades de negocio). Puede ser de propiedad, administrada y operada por la organización, un tercero o una combinación de ellos y puede existir dentro o fuera de las instalaciones, mientras que la nube publica está preparada para el uso abierto del público en general. Puede ser de propiedad, administrada y operada por una organización de negocios, académica o del gobierno, o una combinación de los tres. Existe dentro de las instalaciones del proveedor de la nube.
Por otro lado pero siguiendo el contexto de los modelos de despliegue cuando se habla de la nube hibrida  es una combinación de una o más infraestructuras en nube distintas (privada, pública o comunitaria) que permanecen como entidades únicas pero están unidas por tecnologías estándares o propietarias que permiten la portabilidad de los datos y las aplicaciones.
Conociendo tres de los modelos de despliegue que poseen un enfoque mayor sobre esta investigación podemos aproximarnos a comprender mejor lo que requiere un modelo considerablemente extenso el cual requiere diferentes tipos de administración y también ocupa diferentes formas de representación hacia los usuarios. Los modelos de servicio son sumamente importantes y se representan bajo el concepto de ser capaz de utilizar componentes de grano fino y reutilizables a través de la red del proveedor. Esto es ampliamente “as a service” [6]. Las ofertas con “as a service” como sufijo incluyen características como: 
#
• Barreras de entrada económicas, poniéndolas a disposición de las pequeñas empresas. 
#
• Escalabilidad grande.
#
• Servicios distribuidos (multitenancy), lo que permite compartir los recursos por varios usuarios.
#
• Independencia de dispositivos, lo que permite a los usuarios acceder a los sistemas en diferentes hardware. 
#
La computación en nube puede verse como un conjunto de servicios, los cuales se presentan como una Arquitectura de Computación en Nube en Capas [7], como ilustra la figura. 
#
![](https://github.com/Jjvv21/Investigacion-Datos-1/blob/master/Cloud.jpg)

Los servicios ofrecidos a través de la computación en nube incluyen a los servicios referidos como:  
#
1.	Software como Servicio (SaaS: Software as a Service). 
#
2.	Plataforma como Servicio (PaaS: Plataform as a Service).
#
3.	Infraestructura como Servicio (IaaS: Infraestructure as a Service).
#
Se refieren a los servicios específicos a los que se puede acceder en una plataforma de computación en la nube (software, plataforma e infraestructura como servicios) [8]. 
#
**Software como Servicio (SaaS)**
#
Al consumidor se ofrece la capacidad de utilizar las aplicaciones del proveedor que se ejecutan en una infraestructura en nube. Estas aplicaciones son accesibles desde varios dispositivos del cliente a través de interfaces de cliente ligeras, tales como un navegador web (por ejemplo, el correo electrónico basado en web). El consumidor no administra o controla la infraestructura en nube subyacente. SaaS es el modelo en el cual una aplicación es alojada como un servicio para los consumidores quienes acceden a él a través de Internet [6].

Algunas de estas aplicaciones incluyen 
#
• CRM. 
#
• Video conferencia.
#
• Administración de servicios IT.
#
• Contabilidad.
#
• Análisis Web.
#
• Administración de contenido Web
#
**Plataforma como Servicio (PaaS)**
#
Al consumidor se le proporciona la capacidad de desplegar aplicaciones en la infraestructura en nube, desarrollas por él o adquiridas, creadas utilizando lenguajes de programación, librerías, servicios y herramientas soportadas por el proveedor. El consumidor no administra o controla la infraestructura en nube inferior que incluye la red, servidores, sistemas operativos o almacenamiento, pero tiene control sobre las aplicaciones desplegadas y posiblemente sobre los ajustes de configuración del entorno donde se aloja la aplicación [3].
PaaS, también conocido como cloudware, suministra todos los recursos necesarios para desarrollar completamente aplicaciones y servicios desde Internet, sin tener que descargar o instalar software [6]. Incluye diseño de aplicaciones, desarrollo, pruebas, instalación, alojamiento y otros servicios. Una de las desventajas de PaaS, es la falta de interoperabilidad y la portabilidad entre proveedores.
#
**Infraestructura como Servicio (IaaS)**
#
Al consumidor se le suministran los recursos informáticos fundamentales, tales como procesamiento, almacenamiento y redes entre otros, en los cuales el consumidor puede instalar y ejecutar software arbitrario, incluyendo sistemas operativos y aplicaciones. El consumidor no administra o controla la infraestructura en nube subyacente, pero tiene control sobre sistemas operativos, almacenamiento y las aplicaciones instaladas y, posiblemente, un limitado control para seleccionar componentes de red (por ejemplo, cortafuegos) [3]. IaaS, también conocido como Hardware como Servicio (HaaS: Hardware as a Service), permite arrendar los recursos tales como servidores, software, redes, memoria, capacidad de procesamiento y almacenamiento, del proveedor en lugar de tener que comprarlos [6]. Adicionalmente, la infraestructura necesaria puede ser escalable dinámicamente en base a los recursos necesarios para la aplicación.
Conociendo los modelos de despliegue y de servicio es posible conocer críticamente un posicionamiento determinado para tres grandes proveedores de computación en la nube, como lo Microsoft, Amazon e IBM, según su comportamiento, entregas y ventajas. 
Empezando con Microsoft como número uno, por varios motivos. Ofrece servicios en las tres capas de la nube (IaaS, PaaS y SaaS). Está comprometido en ayudar en el desarrollo y la implementación de sus clientes en entornos de producción innovadores. Sus ingresos en los últimos 12 meses se estiman alrededor de 16,7 mil millones de dólares.
Amazon web service como segundo puesto por la profundidad y amplitud de productos y servicios que ofrece. Además, de la experiencia de usuario sencilla y elegante combinada con unos precios muy competitivos. Está en el número dos, por las carencias respecto a Microsoft en aspectos de software y por los 16 mil millones en ingresos de los últimos 12 meses.
Por otro lado en el tercer puesto se encuentra IBM que ha superado a Salesforce.com gracias a la transformación de su amplia gama de experiencia y tecnología de software desde el entorno real hasta la nube. IBM ha creado un negocio en la nube de 15.800 millones de dólares. Igual que Microsoft, IBM es uno de los proveedores de Cloud Computing que ofrece los tres servicios: IaaS, PaaS y SaaS. Esto es muy importante porque ofrece a los clientes más opciones, una integración más fluida y una mejor seguridad cibernética.
 
