# Docker

1. Open Cloud Shell
2. Make 2 files Dockerfile, and index.html using touch command. `touch Dockerfile index.html`
3. Dockerfile

```
FROM ubuntu/apache2:latest
ADD index.html /var/www/html
```

4. index.html

```
hi test
``
5. `docker build -t mywww:1.0 .` -> `docker images` -> `docker run -d -p 8080:80 mywww:1.0`

![](https://github.com/Selesfia/ComputerNetwork/blob/main/17-12(2).png)

6. Click on web preview. Make sure the port number are the same.

![](https://github.com/Selesfia/ComputerNetwork/blob/main/17-12(1).png)



17/12/2024