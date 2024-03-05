Installing
- 
1. If you are getting this error in yellow, your .django_secrets.env file is not recognized by docker.

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/51e43999-1e65-4dc6-987f-4f51fd2b3c68)

Make sure your file is named properly.
```
.django_secrets.env
```

2. If you are getting this error in yellow, the file path in your docker-compose.yml file could be incorrect

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/4bcd2e19-05d0-4769-a016-0ebe6f5e8d3d)

To fix this open up the docker-compose.yml and scroll down to ~line 50. you should see something like this:

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/962e4161-069e-4ce0-9359-e63ff68d7cd4)

Now make sure that your divers match the file path. To check what kind of drive you have. Open up any type of folder and click on "This PC"

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/bbb879b1-8fb9-4671-82c1-58f157339696)

Find out which drive you want to store your data on and change the /D/ to that driver.
For example, mine would look like this

![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/ce71e339-b26e-41d2-a56b-d4dab4b3ac72)


