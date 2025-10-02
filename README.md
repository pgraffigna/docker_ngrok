# docker_ngrok

Docker-compose para desplegar un servicio ngrok para exponer servicios locales en internet via tuneles.

Testeado con qemu + ubuntu2404 + vagrant

---

### Descripción

El proyecto cuenta con los archivos necesarios para levantar usando docker un servicio [ngrok](https://ngrok.com/docs/getting-started#debian-linux) para pruebas de laboratorio.

### Dependencias

* [Docker](https://docs.docker.com/engine/install/ubuntu/)
* [Docker-Compose](https://docs.docker.com/compose/install/standalone/)
* [Vagrant](https://developer.hashicorp.com/vagrant/install) (opcional)

### Uso
```shell
git clone https://github.com/pgraffigna/docker_ngrok.git
cd docker_ngrok
docker-compose up -d
```

### Extras
* Vagrantfile: Archivo de configuración para desplegar una VM descartable con ubuntu-24.04 con libvirt como hipervisor.
* env: variables de entorno
* ngrok.yaml: configuracion de los tuneles

