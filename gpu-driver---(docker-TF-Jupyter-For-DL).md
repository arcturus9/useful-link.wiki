# GPU driver  

* Ubuntu 16.04 Desktop에 nvidia driver 설치 삽질기  
https://mc.ai/ubuntu-16-04-desktop%EC%97%90-nvidia-driver-%EC%84%A4%EC%B9%98-%EC%82%BD%EC%A7%88%EA%B8%B0/  

* Ubuntu 16 Stuck in Login Loop after Installing Nvidia 364 Drivers   
https://askubuntu.com/questions/762831/ubuntu-16-stuck-in-login-loop-after-installing-nvidia-364-drivers/848668#848668  
```
sudo ubuntu-drivers list
sudo ubuntu-drivers autoinstall

After autoinstall, invoke another tty (ex. ctrl+alt+f1) and
sudo service lightdm restart
```

# Setup nvndia-docker/jupyter/ for deep learning   

* Ubuntu 18.04 설치 #2-3 Install Tensorflow with Docker  
https://eungbean.github.io/2018/11/09/Ubuntu-Installation2-3/  

* Docker Tensorflow Jupyter Notebook  
https://jeongchul.tistory.com/534  

* Jupyter + Tensorflow + Nvidia GPU + Docker + Google Compute Engine  
https://medium.com/google-cloud/jupyter-tensorflow-nvidia-gpu-docker-google-compute-engine-4a146f085f17

* [환경구성] Tensor Flow 설치, jupyter notebook - 생각 정리 - 티스토리  
https://cozynow.tistory.com/8    

* Use nvidia-docker to create awesome Deep Learning Environments for R (or Python) PT I  
https://klichtenberg.com/?p=151  

* ufoym/deepo  
https://github.com/ufoym/deepo  

* Docker를 활용한 deep learning 개발 환경 구축  
http://haanjack.github.io/docker/2017/12/01/nvidia-docker-ngc.html  

