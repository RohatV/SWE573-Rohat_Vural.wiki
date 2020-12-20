solution for docker deamon socket permission denied error

sudo chown *your-username* /var/run/docker.sock

https://stackoverflow.com/questions/34471074/cannot-connect-to-the-docker-daemon-is-the-docker-daemon-running-on-this-host

## Commands ## 

* sudo apt  install docker.io  # version 19.03.8-0ubuntu1.20.04.1

* docker build -t hello-world -f Dockerfile .

* docker run -it -p 80:8888 twhisper

* docker run -it -d -p 80:8888 twhisper // runs in bacground

* sudo service docker status

* sudo systemctl enable --now docker

* sudo usermod -aG docker rohat

* touch Dockerfile

* docker images

* docker image rm id(id or name)

* docker ps -a

* docker run -it hello-world

* docker stop containerid

* docker rm containerid
### tutorial ###
[https://www.codingforentrepreneurs.com/blog/django-on-docker-a-simple-introduction](https://www.codingforentrepreneurs.com/blog/django-on-docker-a-simple-introduction)



