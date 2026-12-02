## Task3. Apache

```shell
docker run -d --name my-apache -p 8081:80 httpd
```
![](https://github.com/pynzarvl-eng/MFUA/blob/main/lab/Apache/site.png)
http://localhost:8081/ до правки:

![It works](https://github.com/pynzarvl-eng/MFUA/blob/main/lab/Apache/Its_work.png)

Страница `/usr/local/apache2/htdocs/index.html` заменена на свою, с `<meta charset="UTF-8">`.

http://localhost:8081/ после правки:

![отредактированная страница](https://github.com/pynzarvl-eng/MFUA/blob/main/lab/Apache/privet.png)

Контейнер остановлен и удалён.
