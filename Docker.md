> https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html

## 기본 명령어 

    docker ps [OPTIONS]
    docker ps -a

## 컨테이너 중지 

    docker stop [OPTIONS] CONTAINER [CONTAINER...]

    docker ps # get container ID
    docker stop ${TENSORFLOW_CONTAINER_ID}
    docker ps -a # show all containers

## 컨테이너 제거 

    docker ps -a 
    docker rm ${UBUNTU_CONTAINER_ID} ${TENSORFLOW_CONTAINER_ID}
    docker ps -a 

    docker rm -v ${docker ps -a -q -f status=exited)

## 이미지 목록 확인하기 
    docker images [OPTIONS] [REPOSITORY[:TAG]]

    docker pull ubuntu:14.04

## 이미지 삭제 
    docker images
    docker rmi ${TENSORFLOW_IMAGE_ID}

## 컨테이너 로그
    docker ps
    docker logs ${WORDPRESS_CONTAINER_ID}
    
    docker logs --tail 10 ${WORDPRESS_CONTAINER_ID}


