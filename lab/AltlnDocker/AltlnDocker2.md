## 2. Загрузить готовый образ Alt

```shell
docker pull alt:sisyphus
```

Запустить и использовать

```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

Установить приложение Fastfetch в контейнере

```shell
apt-get update && apt-get install fastfetch
```

Запустить Fastfetch

```shell
fastfetch
```

![]([место од скрин](https://github.com/pynzarvl-eng/MFUA/blob/main/lab/AltlnDocker/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0-alt.png)

Выйти из контейнера с Alt

```shell
exit
```
