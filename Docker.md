Build and save the Docker image:

1.  Build the Docker image (this is based on the Dockerfile - modify as needed)

sudo docker build -t dockerfillet .
sudo docker save -o /home/cannonbeach/fillet/docker/dockerfillet.tar dockerfillet