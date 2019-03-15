```
[컨테이너 실행]
docker version
docker ps # get container ID
docker stop ${TENSORFLOW_CONTAINER_ID}
docker ps -a # show all containers



docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
docker run ubuntu:16.04
docker run -d -p 8888:8888 -p 6006:6006 teamlab/pydata-tensorflow:0.1




```





* 초보를 위한 도커 안내서 - 도커란 무엇인가?  
https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html  
초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기  
https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html  
초보를 위한 도커 안내서 - 이미지 만들고 배포하기   
https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html  


* anaconda3 도커에서 설치하고 사용하기   
https://www.slipp.net/wiki/pages/viewpage.action?pageId=26640967  


* docker에서 파일 복사  
https://www.leafcats.com/163   

* docker 로그인  
https://zetawiki.com/wiki/%EB%8F%84%EC%BB%A4_%ED%97%88%EB%B8%8C_%EB%A1%9C%EA%B7%B8%EC%9D%B8_%EC%83%81%ED%83%9C_%ED%99%95%EC%9D%B8  






* jupyter로 실행되는 instance에 대해서 cpu limit 설정하려면 docker로 하라는 조언  
https://groups.google.com/forum/#!topic/jupyter/ZofSrwjlXOw  

* docker-jupyterhub 깔았네요  
https://www.clien.net/service/board/cm_nas/10588342  
```
개인설정이 많이 필요해서 딱히 범용 이미지가 없지만

기본적으로는 이거 보고 설치하시면 될 것 같네요.

https://github.com/jupyterhub/jupyterhub-deploy-docker

구조가 docker container로 jupyterhub가 돌아가고 GibHub authentication을 받아서 접속해서 웹 메뉴의 Start My Server를 누르면 docker-jupyterhub가 각각의 사용자마다 docker-jupyter-notebook을 낳는(spawn) 시스템입니다. 여기에 네트워크, ssl, proxy 설정은 당연히 따라가구요.

혼자 쓰는건데 그냥 욕심에 설치해봤습니다만 tvheadend보다는 쉬운듯해요. ㅎㅎ

참고링크 남기며 이만 줄입니다.

jupyter-notebook: 
https://github.com/jupyter/docker-stacks

jupyterhub 일반 설치: 
https://github.com/jupyterhub/jupyterhub

jupyterhub 설정 및 세팅: 
https://github.com/jupyterhub/jupyterhub/blob/master/docs/source/getting-started.md

nginx reverse proxy conf: 
https://gist.github.com/zonca/08c413a37401bdc9d2a7f65a7af44462

추가 설치 예제: 
http://jupyterhub.readthedocs.io/en/latest/config-examples.html#
```