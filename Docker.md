The best and most efficient way to deploy fillet is to containerize it and run it as a micro-service on Linux clusters.  So far I have found Docker to be the best out of all the technologies that I have had a chance to use for containerizing applications and turning them into services.  

Build and save the Docker image:

1.  Build the Docker image (this is based on the Dockerfile - modify as needed)

**cannonbeach@insanitywave:$: sudo docker build -t dockerfillet .**

2.  Extract the Docker image (so it can be copied over to another node)

**cannonbeach@insanitywave:$: sudo docker save -o /home/cannonbeach/fillet/docker/dockerfillet.tar dockerfillet**

3.  Import the Docker image (after coyping)

**cannonbeach@insomniacoffee:$: sudo docker load -i dockerfillet.tar**

4.  Run the Docker image

**cannonbeach@insomniacoffee:$: sudo docker run -itd --net=host -p 4000:4000 -v /var/www/html/hls:/var/www/html/hls dockerfillet**


Misc Commands:<br>
sudo docker ps<br>
sudo docker attach<br>


