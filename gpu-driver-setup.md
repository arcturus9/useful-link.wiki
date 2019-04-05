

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