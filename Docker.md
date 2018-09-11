# Introducción

Antes de iniciar un container necesitaremos la imagen del container, para esto la descargaremos con el comando pull:

Descargar la imagen de docker:

`docker pull mysql`

Listar imágenes de docker instaladas:

`docker images`

`REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE`

`mysql               latest              29e0ae3b69b9        12 days ago         484MB``

Una vez descargado la imagen, podemos iniciar tantas instancias de esa imagen como queramos con el comando "docker run", con el parametro --name le indicaremos un nombre único a esa instancia:

`	docker run --name mysql -e MYSQL_ROOT_PASSWORD=94785iurth -d 29e0ae3b69b9`

Una vez iniciada esta instancia podemos consultar si se esta ejecutando con "ps -a":

`docker ps -a`

`CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                 NAMES`

`b9e0abe09be2        29e0ae3b69b9        "docker-entrypoint.s…"   About a minute ago   Up About a minute   3306/tcp, 33060/tcp   mysql`


Conectarse al container:

`docker exec -it b9e0abe09be2 /bin/bash`

Consultar la IP de un container:

`docker inspect b9e0abe09be2`


# Como guardar el estado de un docker ya iniciado:

`docker ps -a    `  
                                                                                                                
`CONTAINER ID        IMAGE                            COMMAND                  CREATED             STATUS              PORTS                                                  NAMES     `
`acbd60a621f6        zabbix/zabbix-appliance:latest   "docker-entrypoint.sh"   25 hours ago        Up 38 seconds       0.0.0.0:80->80/tcp, 0.0.0.0:10051->10051/tcp, 443/tcp   zabbix-appliance `

Indicamos el container ID

`docker commit acbd60a621f6 zabbix-appliance-dani`

Verificamos que se ha creado una nueva imagen con el nombre especificado anteriormente:

`docker images`

`REPOSITORY                TAG                 IMAGE ID            CREATED             SIZE`

`zabbix-appliance-dani     latest              94e7090e6419        2 minutes ago       684MB`

`zabbix/zabbix-appliance   latest              abc93709d4dc        2 weeks ago         454MB`

Iniciamos una nueva instancia con la ultima imagen creada:

`docker run --name zabbix-dani -t -p 10051:10051       -p 80:80       -d 94e7090e6419`

# Exportar una imagen de docker personalizada a .tar:

	Exportamos el estado del docker:
`		docker save -o /tmp/zabbix-appliance-dani.tar 94e7090e6419`

	Importamos el docker guardado anteriormente:
`		docker load -i /tmp/zabbix-appliance-dani.tar`

	Ahora iniciamos una instancia con la nueva imagen de docker:
`		docker run --name zabbix-dani -t -p 10051:10051       -p 80:80       -d 94e7090e6419`