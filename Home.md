## 1.1 Что вам нужно

### 1.1.1 Поддерживаемые лазерные датчики
- XV11 Lidar
- RPLidar
- YDLIDAR X4
- Hokuyo (SCIP 2.2 Compliant)
- Intel RealSense R200
- Kinect

### 1.1.2 Поддерживаемые IMU
- GY-85
- MPU6050
- MPU9150
- MPU9250

### 1.1.3 Микроконтроллер
- Teensy 3.1/3.2, 3.5/3.6, 4.0/4.1
- Arduino Mega

### 1.1.4 компьютер с Linux
 Концепция двух компьютеров заключается в том, что вы можете использовать одноплатный компьютер (например, Raspberry Pi) для управления роботом. Это означает, что основные узлы ROS для управления роботом работают на одноплатном компьютере, а узел визуализации, такой как rviz для картографии и др., работает на вашем обычном компьютере, и он может быть в виде виртуальной машины. Но все по-прежнему можно запускать на одном компьютере-роботе, его разделение просто обеспечивает более плавную работу программы, особенно визуализацию.

- Установленный ноутбук с Ubuntu (для разработки)
- Ubuntu устанавливает плату разработчика на базе ARM (для робота)
- Протестированные платы:

    - Raspberry Pi 3/B+/4
    - Odroid XU4 
    - Jetson TK1
    - Jetson TX1
    - Radxa Rock Pro
    - Jetson nano development platform

### 1.1.5 Поддерживаемые драйверы двигателей
- L298
- BTS7960
- Электронный регулятор скорости (ESC) с реверсом. Это было протестировано на бесщеточных двигателях, используемых в радиоуправляемых автомобилях и двигателях для ховербордов.

### 1.1.6 Мотор
- 2 двигателя с энкодерами (2WD/АККЕРМАН)
- 4 двигателя с энкодерами (4WD/МЕКАНУМ)

### 1.1.7 Колеса
- 2 колеса (2WD)
- 1 х роликовое колесо (2WD)
- 4 колеса (4WD/МЕКАНУМ/АККЕРМАН)

### 1.1.8 Батареи
- 1 х 3/4-элементные LiPo батареи
- Преобразователи напряжения (зависит от используемой вами платы разработчика и датчиков)

### 1.1.9 Разное
- 1 деревянный или акриловый лист для основы робота
- 1 комплект соединительных проводов
- 1 макетная плата или [Tensy Shield] (https://github.com/linorobot/lino_docs/tree/master/pcb)

##  1.2 Установка ROS

Установить дистрибутив ROS в зависимости от версии Ubuntu.


Альтернативно вы можете запустить [скрипт] установки (https://github.com/linorobot/rosme). Запустите следующую команду на компьютере вашего робота и компьютере разработки. Скрипт автоматически определит архитектуру вашего компьютера и версию Ubuntu, чтобы установить совместимый дистрибутив ROS для вашего компьютера.
    
    git clone https://github.com/linorobot/rosme
    cd rosme
    ./install

После установки ROS создайте и настройте среду ROS.

  * [Создание рабочей области ROS](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

ROS необходимо знать, какое рабочее пространство Catkin вы хотите использовать, чтобы найти нужные пакеты и зависимости. Было бы удобно автоматизировать это каждый раз, когда вы открываете новый терминал.
    
    
    echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
    source ~/.bashrc
    
## 1.3 Установка Linorobot

После того, как вы установили ROS на оба компьютера, установите пакеты и зависимости Linorobot.

На компьютере робота
    
    cd
    git clone https://github.com/linorobot/lino_install
    cd lino_install

Для Raspberry Pi рекомендуется иметь файл подкачки, чтобы предотвратить сбой первоначальной сборки. Вы можете отключить это после завершения установки.

    sudo apt-get install dphys-swapfile

Запустить установочный файл, где:

base = 2wd, 4wd, ackermann, mecanum

sensor = xv11, rplidar, ydlidar, hokuyo, kinect, realsense
    
    ./install base sensor

пример:

    ./install ackermann rplidar


На компьютере разработки установите пакеты, необходимые для настройки и визуализации:

    cd ~/catkin_ws/src
    git clone https://github.com/linorobot/lino_pid.git
    git clone https://github.com/linorobot/lino_msgs.git
    git clone https://github.com/linorobot/lino_visualize.git
    sudo apt-get install ros-$(rosversion -d)-teleop-twist-keyboard
    cd .. && catkin_make

## 1.4 Настройка сети

Настройте свою сеть ROS так, чтобы ваш компьютер разработки знал, где находится ROS Master (компьютер робота) в вашей локальной сети. Для начала узнайте ip-адрес компьютера вашего робота и компьютера разработки:
    
    ifconfig

Компьютер робота:
    
    export ROS_MASTER_URI=http://<robot-ip>:11311
    export ROS_HOSTNAME=<robot-ip>

Компьютер разработки:
    
    export ROS_MASTER_URI=http://<robot-up>:11311
    export ROS_HOSTNAME=<devcom-ip>

Вы можете автоматизировать этот процесс, чтобы вам не приходилось повторять его каждый раз, когда вы открываете новый терминал.

Компьютер робота:                                                                       

    echo "export ROS_MASTER_URI=http://<robot-ip>:11311" >> ~/.bashrc
    echo "export ROS_HOSTNAME=<robot-ip>" >> ~/.bashrc

Компьютер разработки:

    echo "export ROS_MASTER_URI=http://<robot-ip>:11311" >> ~/.bashrc
    echo "export ROS_HOSTNAME=<devcom-ip>" >> ~/.bashrc

где <robot-ip> -> ip адресс робота а <devcom-ip> -> ip адресс компьютера

Обратите внимание: как только IP-адрес машины изменится, вам необходимо заново настроить ROS_MASTER_URI и ROS_HOSTNAME.

## 1.5 Правила uDev

Последовательные порты для лидара и платы Teensy определяются с использованием статических имен в файлах [roslaunch](http://wiki.ros.org/roslaunch). Чтобы последовательные порты запоминались и привязывались к их статическим именам, необходимо создать правило uDev (кроме Kinect и RealSense). Запустите инструмент uDev от Linorobot на компьютере робота:
    
    rosrun lino_udev lino_udev.py

Подключить плату Teensy и введите «linobase». Сделайте то же самое с лидаром и назовите его «линолидар». Сохраните правила uDev, нажав CTRL+C.

![udev](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/1-1.png) 

Скопируйте сохраненные правила udev в /etc/udev/rules.d:

    sudo cp 58-lino.rules /etc/udev/rules.d/58-lino.rules

Перезапуск udev:

    sudo service udev reload
    sudo service udev restart

Подтвердить, сработали ли правила uDev:
    
    ls /dev/linobase
    ls /dev/linolidar

Если последовательные порты не обнаружены, перезагрузите компьютер робота и проверьте еще раз. Обратите внимание, что только что отправленные платы Teensy необходимо один раз запрограммировать, прежде чем вы сможете увидеть их порты. Перейдите к [Базовому контроллеру](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller), чтобы загрузить прошивку.

# 2. Базовый контроллер

Установка завершена. Вы можете начать создавать свой [Базовый контроллер](https://github.com/linorobot/linorobot/wiki/2.-Base-Controller).