
#!/bin/bash
whoami
sudo apt update
sudo apt install git -y
git clone https://github.com/krishnansai/docker-test.git
cp -R docker-test/* .
sudo docker build . -t 533267343330.dkr.ecr.ap-south-1.amazonaws.com/myrepo-ecr
sudo aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 533267343330.dkr.ecr.ap-south-1.amazonaws.com
sudo docker push 533267343330.dkr.ecr.ap-south-1.amazonaws.com/myrepo-ecr
sudo docker run -d -p 80:80 533267343330.dkr.ecr.ap-south-1.amazonaws.com/myrepo-ecr
