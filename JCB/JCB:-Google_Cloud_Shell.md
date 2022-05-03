# Google Cloud Shell
_Это ваша среда, в которой нужно будет выполнять все задания курса JCB_

В этой статье рассказано:
- [Как подключиться](#connect).
- [Сброс и перезапуск](#restart).

<a name="connect"/>

## Как подключиться
Подключение к удаленной рабочей машине можно поделить на два типа:
- впервые, подготовительный этап — это с первого по четвертый пункт.
- на постоянной основе — только четвертый пункт.
_________________________________________________
1. **Скачайте и установите Google Cloud SDK, который понадобится нам для доступа к удалённой машине.** 
   -   Для Windows есть два подхода:
        - [Windows installer](https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe)
        - Установить Windows WSL и там уже установить Google Cloud SDK как в Linux
   -   [Unix Like](https://cloud.google.com/sdk/docs/install#deb)

   **Windows: все дальнейшие команды нужно выполнять или в Google Cloud SDK или в терминале Windows WSL.**
    

2. **Авторизуйтесь, в командной строке введите команду:** 
```shell
gcloud auth login
```
[[cloud_shell_images/authorization.png|alt=authorization.png]]
	Обычно автоматически открывается браузер по ссылке из консоли. Если автоматически этого не произошло — скопируйте появившуюся в консоли  ссылку и вставьте её в браузер. Предоставьте доступ для Google Cloud SDK от имени своего google аккаунта.

3. **Подгрузите подготовленный нами набор настроек для Google Cloud Shell. Для этого введите команду:** 
```shell
gcloud cloud-shell ssh --command="wget -O .customize_environment https://bit.ly/cust_envi && source .customize_environment" --authorize-session
```
Если вы никогда не пользовались сервисами Google Cloud Console, то в процессе выполнения этой команды придется сгенерировать SSH-ключи. Это просто — читайте буквы на экране, там много подсказак! ;)
_В процессе работы команды, может понадобиться нажать «y» (yes) и «Return» (Enter)._

Эта штука выведет много текста в консоль. А по завершению процесса будет мигать надпись: `©Kovalevskyi Academy`


4. **Начните рабочую сессию. Подключитесь к удалённой машине при помощи команды:**
```shell
gcloud cloud-shell ssh --authorize-session
```
[[cloud_shell_images/start_session.png|alt=start_session.png]]
В первый раз или сразу после сброса Google Cloud Shell: 
  - запуск удаленной рабочей среды займет пару минут. Не спешите, дайте облачному компьютеру установить все необходимые для работы штуки.
  - если через **полторы минуты** после авторизации команда `java -version` не найдена или выдает версию отличную от 17, или команда `tree` по-прежнему не найдена — введите `exit`, потом повторите третий пункт и снова начните рабочую сессию. 

Команду `gcloud cloud-shell ssh --authorize-session` необходимо будет использовать каждый раз, при подключении к Google Cloud Shell.
  

5. ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) **Завершение работы.**
    
    Google ограничивает время работы в Cloud Shell на протяжении недели. Чтобы не исчерпать лимит времени **ВСЕГДА** используйте команду `exit` когда собираетесь отойти на пару минуток или погрузится в чтение теории. **ВСЕГДА**


<a name="restart"/>

## Сброс и перезапуск облачной машины
Вкратце: нужно очистить домашнюю директорию (home) от любых файлов и папок, а потом через WEB-интерфейс Google Cloud Shell перезапустить машину с параметром "нужно чистое состояние виртуальной машины".

Теперь по пунктам.
1. Введите команды в терминале в сессии Google Cloud Shell:
    - `cd ~/..` —перемещаемся в директорию `home` 
       
	   [[cloud_shell_images/cd.png|alt=cd.png]]
    - `rm -rf *` — удаляем все
       
	   [[cloud_shell_images/remove.png|alt=remove.png]]
    - `exit` — покидаем сессию 
       
	   [[cloud_shell_images/exit.png|alt=exit.png]]
2. Идем в браузер и находим сайт Google Cloud Shell. Через поисковик это неплохо выходит. Или через Google Cloud Console. В любом случае нас интересует следующий значек:
    
	[[cloud_shell_images/shell_icon.png|alt=shell_icon.png]]
4. Нажимаем три вертикальные точки —> Restart —> 
    
	[[cloud_shell_images/3_dots.png|alt=3_dots.png]]
	
	—> need clear VM —> restart
	
	[[cloud_shell_images/reboot.png|alt=reboot.png]]


6. Ждем три минуты, а потом _**повторяем с 3 по 4 пункты подключения**_.
