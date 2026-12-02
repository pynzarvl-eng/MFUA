## Task3. Apache

```shell
docker run -d --name my-apache -p 8081:80 httpd
```

![запуск]()

http://localhost:8081/ до правки:

![It works]()

Страница `/usr/local/apache2/htdocs/index.html` заменена на свою, с `<meta charset="UTF-8">`.

http://localhost:8081/ после правки:

![отредактированная страница]()

Контейнер остановлен и удалён.
