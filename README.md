practice basic docker function

References
https://youtu.be/Ozb9mZg7MVM?si=5IsmjRPrbtUY5gCz 
https://youtu.be/-Ei4HQQIxS4?si=KctWJTVlMnQ-Hfn2 


#node index.js
#git add . 
#docker build -t hello-docker . 
#ls 
#git commit -m "Add index.js and Dockerfile"
#docker image ls
#git remote -v
#git push origin main 
#docker run hello-docker

#Publish a docker container to GitHub:
#docker login ghcr.io -u YourUsername -p YourGeneratedToken
#docker logout ghcr.io
#docker build \
#--tag ghcr.io/codityco/003-how-to-dockerise-a-laravel-project:latest \
#--tag ghcr.io/codityco/003-how-to-dockerise-a-laravel-project:0.1 \
#.
#docker push ghcr.io/codityco/003-how-to-dockerise-a-laravel-project:latest
