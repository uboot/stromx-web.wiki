# Settings

Contents of `stromx-settings`:

    certificate.cer
    privatekey.key
    stromx.conf

# Docker compose

docker-compose.yml:

    web:
      image: uboot/stromx-web:0.1.x
      ports:
       - 80:8080
       - 443:8443
      volumes:
       - stromx-settings:/etc/stromx:ro 
      restart: always

# Restart container

    sudo /usr/local/bin/docker-compose stop
    sudo /usr/local/bin/docker-compose rm -v --force
    sudo /usr/local/bin/docker-compose up -d
