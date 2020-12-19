solution for docker deamon socket permission denied error

sudo chown *your-username* /var/run/docker.sock

https://stackoverflow.com/questions/34471074/cannot-connect-to-the-docker-daemon-is-the-docker-daemon-running-on-this-host

## Commands ## 

* sudo apt  install docker.io  # version 19.03.8-0ubuntu1.20.04.1

* docker build -t hello-world -f Dockerfile .

* sudo service docker status

* sudo systemctl enable --now docker

* sudo usermod -aG docker rohat

* docker images

* docker run -it hello-world

* docker stop containerid

* docker rm containerid

