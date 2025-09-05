# Docker Commands

1. **docker pull** : checks locally then pulls from docker hub

2. **docker run** : Creates a brand-new container from an image

3. **docker run -it** : run new docker container in interactive mode to allow stdin in cli with i/o operation 

4. **docker start** : Starts an existing (stopped) container. Container runs, but you don’t see output or interact.

5. **docker start -ai** : Same as above, but:
 - -a = attach to container output
 - -i = interactive (stdin open)

6. **docker ps** : shows only running containers

7. **docker ps -a** : shows both running and exited containers

8. **docker rm** : deletes a exited container

9. **docker rm -f** : forcely deletes even a running container

10. **docker rmi** : removes a docker image