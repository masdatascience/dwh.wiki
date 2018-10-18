# AMAZON RDS - CREAR UNA BASE DE DATOS SQL SERVER 

El objetivo es crear una base de datos sql server en la capa gratuita que nos da AWS

## Paso 1: Acceder a la consola de RDS
Cuando haga [click aquí](https://console.aws.amazon.com/console/home?region=us-east-1), se abrirá la consola de administración de AWS en una ventana del navegador nueva para que pueda seguir teniendo abierta esta guía paso a paso. Cuando se cargue esta pantalla, busque RDS bajo Database y haga clic para abrir la consola de Amazon RDS.

![](https://github.com/masdatascience/pbi/blob/master/paso1rds.png?raw=true)

 
## Paso 2: Crear una instancia de base de datos Microsoft SQL Server
La capa gratuita permite crear una base de datos clase db.t2.micro, 20 GB de almacenamiento y backups automatizados activados con un periodo de retención de un día.  

### a. seleccione la región en la que desea crear la instancia de base de datos.

![](https://github.com/masdatascience/pbi/blob/master/paso2a.png?raw=true)

 rds-2-location
(Haga clic para ampliar).

### b. En el menú de navegación de la izquierda, seleccione Instances. A continuación, haga clic en Launch DB Instance.

![](https://github.com/masdatascience/pbi/blob/master/paso2b.png?raw=true)

 
### c.  Seleccione Microsoft SQL Server y, a continuación, SQL Server Express.

![](https://github.com/masdatascience/pbi/blob/master/paso2c.png?raw=true)

### d. Ahora debe configurar su instancia de base de datos.

Para evitar cargos, marque la casilla junto a "Only show options that are eligible for RDS Free Tier" e introduzca los ajustes de configuración que se indican más abajo en el menú desplegable.

![](https://github.com/masdatascience/pbi/blob/master/paso2d.png?raw=true)

 
### e. Haga clic en Launch DB Instance.
En este punto se visualiza la configuración del servidor de RDS 

![](https://github.com/masdatascience/pbi/blob/master/paso2e.png?raw=true)


### f. Se comienza  a crear la base de datos .
* La creación no es instantanea, el sistema internamente esta generando una serie de configuraciones requeridas para que esta base de datos sea altamente disponibile, escalable y tolerante a fallos. 
* Cuando acabe el proceso haga clic en View Your DB Instance.

![](https://github.com/masdatascience/pbi/blob/master/paso2f.png?raw=true)


 
## Conenctemonos a la nueva base de datos


Tipo de servidor: Seleccione motor de base de datos.
Nombre de host: copie y pegue el nombre del host desde la consola de Amazon RDS, como se muestra en la captura de pantalla ubicada a la derecha. A continuación, reemplace los dos puntos entre el DNS y el número de puerto por una coma. Por ejemplo, el nombre del servidor debería ser similar a  sample-instance.cg034hpkmmjt.us-east-1.rds.amazonaws.com,1433.
Nombre de usuario: Escriba el nombre de usuario que ha creado para la base de datos de Amazon RDS.  Nuestro ejemplo es "masterUsername".
Contraseña: Introduzca la contraseña que ha utilizado al crear la base de datos de Amazon RDS. 
Haga clic en Connect.

 

 ms-sql-14a
(Haga clic para ampliar).
b. Ya se ha conectado a la base de datos. En SQL Server Management Studio, verá varios objetos de esquema disponibles en la base de datos. Ya puede comenzar a crear tablas, introducir datos y realizar consultas.

 ms-sql-15
(Haga clic para ampliar).
Paso 5: Eliminar la instancia de base de datos
Puede eliminar con facilidad la instancia de base de datos Microsoft SQL Server desde la consola de Amazon RDS. De hecho, se recomienda eliminar las instancias que ya no utilice para que no le sigan cobrando por ellas.
a. Vuelva a la consola de Amazon RDS.  Seleccione Instance Actions y haga clic en Delete del menú desplegable.

 

 ms-sql-17
(Haga clic para ampliar).

b. Se le pedirá que cree una última snapshot. Para este ejemplo, seleccione No en el menú desplegable, marque la casilla de aceptación y haga clic en Delete.

    Nota: La eliminación de la instancia de base de datos puede tardar unos minutos.

 rds-21-deleteInstance

