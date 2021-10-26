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
1. Скачайте и установите Google Cloud SDK, который понадобится нам для доступа к удалённой машине. 
   -   [Сслыка для Windows](https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe)
   -   [Ссылка для WSL и других ОС](https://cloud.google.com/sdk/docs/install#deb)
    

2. Авторизуйтесь, в командной строке введите команду: 
```shell
gcloud auth login
```
[[cloud_shell_images/authorization.png|alt=authorization.png]]
	Обычно автоматически открывается браузер по ссылке из консоли. Если автоматически этого не произошло — скопируйте появившуюся в консоли  ссылку и вставьте её в браузер. Предоставьте доступ для Google Cloud SDK от имени своего google аккаунта.

3. Подгрузите подготовленный нами набор настроек для Google Cloud Shell. Для этого введите команду: 
```shell
gcloud cloud-shell ssh --command="wget -O .customize_environment https://raw.githubusercontent.com/Kovalevskyi-Academy/envs/master/google_cloud_shell/.customize_environment && source .customize_environment"
```
_В процессе работы команды, может понадобиться нажать «y» (yes) и «Return» (Enter)._

Эта штука выведет много текста в консоль. А по завершению процесса будет мигать надпись: `©Kovalevskyi Academy`


4. Начните рабочую сессию. Подключитесь к удалённой машине при помощи команды:
```shell
gcloud cloud-shell ssh --authorize-session
```
[[cloud_shell_images/start_session.png|alt=start_session.png]]
В первый раз или сразу после сброса Google Cloud Shell — запуск удаленной рабочей среды займет пару минут. Не спешите, дайте облачному компьютеру установить все необходимые для работы штуки.  
Эту команду необходимо будет использовать каждый раз, при подключении к Google Cloud Shell.  
Теперь можно творить магию в командной строке. Если какие-то типичные команды не найдены — возможно вы не дали 2 минут для их установки. Ну, или что-то упустили из предыдущих пунктов.  
Возможно потребуется сброс и перезагрузка облачной машины.

5. Завершение работы. Когда Вы не работаете более 20 минут в Cloud Shell, то вас автоматически отсоединяют. Но это съедает недельный лимит рабочего времени в Cloud Shell. 
	Поэтому в перерывах или просто для завершения работы в Cloud Shell рекомендую использовать команду `exit` или `logout`.


<a name="restart"/>

## Сброс и перезапуск облачной машины
Вкратце: нужно очистить домашнюю директорию от любых файлов, а потом через WEB-интерфейс Google Cloud Shell перезапустить машину с параметром "нужно чистое состояние виртуальной машины".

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


6. Ждем три минуты, а потом _**повторяем с 1 по 4 пункты подключения**_.
