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
![image](https://github.com/RTKlab-BYU/Proteomic-Data-Manager/assets/94769317/6c9eb42a-f30a-45be-8774-4cd15a296783)

