[[images/docker_intro.png]]

Содержание
=================

* [Установка Docker на Windows 10](#installation_on_windows_10)
* [Что такое докер-шмокер?](#what_is_it)
* [Дополнительные материалы](#additional_links)

<a name="installation_on_windows_10"/>

## Установка Docker на Windows 10

Самый удобный способ начать работать с Docker на Windows -- с помощью программы Docker Desktop, которую можно скачать по [этой ссылке](https://www.docker.com/get-started)
и затем установить. Если при установке возникли какие-то трудности -- тогда можно обратиться к [справочному разделу](https://docs.docker.com/docker-for-windows/install/#install-docker-desktop-on-windows) на официальном сайте Докера.

[[images/docker_tutorial_win.png]]

Если вы удачно установили программу, то вы должны в итоге при запуске увидеть что-то подобное этому.

<a name="what_is_it"/>

## Что за докер-шмокер?

Docker — это прослойка над вашей операционной системой (в терминах Docker ее называют «хост»). Эта прослойка позволяет изолировать любое приложение, поместив его в некую сущность (в терминах Docker ее называют «контейнер» по аналогии с грузовыми контейнерами, которые перевозят грузовые судна),
которая позволяет изолировать приложение (или набор приложений) от других приложений и процессов, запущенных на хосте. 

Самому же контейнеру (так как он становится изолированным от любой ОС), вообще неважно где он будет запущен (на Linux, Windows или на чем-то более экзотическом), решая тем самым проблему зависимостей в разных окружениях. Использование контейнеров устраняет проблему «А на моей машине все работало! `¯\_(ツ)_/¯`».
Главное -- чтобы на целевой операционной системе была установлена прослойка в виде Docker для запуска контейнера.

Соответственно, контейнеры -- это основная единица, с которой мы работаем. Работаем посредством передачи команд запущенному докеру или конкретному контейнеру через командную строку.

[[images/docker_automata.png]]

Немного пугающая схема состояний контейнера и переходов между ними, которая в конце курса вам будет казаться очень примитивной.

### Материалы к изучению
* [Докер с нуля: работа с контейнерами, часть 1](https://code.tutsplus.com/ru/tutorials/docker-from-the-ground-up-working-with-containers-part-1--cms-28483)
* [Докер с нуля: работа с контейнерами, часть 2](https://code.tutsplus.com/ru/tutorials/docker-from-the-ground-up-working-with-container-part-2--cms-28486)


<a name="additional_links"/>

## Дополнительные материалы
* [**Видео** | Зачем нужен и как работает Docker — ликбез](https://www.youtube.com/watch?v=KS80Knz-1Z4)
* [**Шпаргалка по командам Docker**](https://tretyakov.net/post/shpargalka-po-komandam-docker/)
* [Как запустить shell в докер контейнере?](https://unixhow.com/4511/kak-zapustit-shell-v-doker-kontejnere)  
* [Видео | Основы Docker. Большой практический выпуск](https://www.youtube.com/watch?v=QF4ZF857m44&t=966s)
* [Docker-шмокер и Kubernetes. Что это такое по-рабоче-крестьянски](https://bor64.com/2019/03/12/docker-shmoker-i-kubernetes-chto-jeto-i-zachem/)  
* [Раздел справки Microsoft по работе с Docker на Windows 10](https://docs.microsoft.com/ru-RU/windows/dev-environment/docker/overview)
* [Видео | Установка Docker на Windows 10 без поддержи WSL2 или на более ранние версии Windows с помощью Docker Toolbox](https://www.youtube.com/watch?v=PHYRSPCD69U) 
* [Установка Docker для Manjaro Linux](https://linuxconfig.org/manjaro-linux-docker-installation#h1-install-docker)


