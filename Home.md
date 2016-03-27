# Использование платформы GO+ с Raspberry Pi и Intel Edison


## Подготовка оборудования:

### Intel Edison
* Скачать дистрибутив [Intel Edison Board Software](https://software.intel.com/en-us/iot/hardware/edison/downloads)
* Подключаемся к консоли Edison
* Обновляем версию mraa до последней версии
```
echo "src mraa-upm http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586" > /etc/opkg/mraa-upm.conf
opkg update
opkg install mraa
```
* Устанавливаем pip для установки модулей python (возможно не требуеться для последних версий).
```
wget https://bootstrap.pypa.io/get-pip.py
python get-pip.py
```
* Устанавливаем mqtt клиента для python
```
pip install paho-mqtt
```

### Raspberry Pi
* Скачать дистрибутив [Raspbian](http://downloads.raspberrypi.org/raspbian_latest)
* Подключаемся к консоли Raspbian
* Устанавлиываем библиотеку mraa с помощью следующей [инструкции](http://www.elec-tron.org/?p=996).
В будущем библиотка libmraa будет доступна в репозитории дистрибутива и тогда предыдущий шаг не понадобится.
* Устанавливаем mqtt клиента для python
```
pip install paho-mqtt
```

## Работа со скриптами
* Скачиваем примеры скриптов
```
git clone https://github.com/goplusplatform/pyton.git
```
* Создаем вещь на платформе и копируем идентификатор вещи DID. Записываем его в скрипт <имя>.py
* При подключение к RPi необходимо помнить, что маппинг пинов в mraa отличается от нумерации пинов RPi.
Соответствии портов можно посмотреть по следующей ссылке [mraa: Raspberry Pi](http://iotdk.intel.com/docs/master/mraa/rasppi.html)
* Запускаем скрипт с помощью команды
```
python <имя>.py
```

## Полезные ссылки
* [Go+ docs](http://goplusplatform.com/devcenter/)
* [Go+ github](https://github.com/goplusplatform)
* [mraa API for Python](http://iotdk.intel.com/docs/master/mraa/python/)
