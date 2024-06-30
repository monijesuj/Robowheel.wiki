Стек навигации ROS управляет роботом, публикуя команды скорости в теме /cmd_vel с использованием сообщений Geometry/Twist. Базовый контроллер на плате Teensy получает сообщения о поворотах через [rosserial_python](http://wiki.ros.org/rosserial_python) и преобразует скорости в команды двигателя. [ПИД-регулятор] (http://smithcsrobot.weebly.com/uploads/6/0/9/5/60954939/pid_control_document.pdf) поддерживает скорость робота, рассчитывая, какой объем ШИМ-сигнала должен быть сгенерирован для вращения каждого двигателя на основе от общей ошибки с течением времени. Ошибки определяются путем сравнения фактической скорости двигателя с желаемой скоростью, отправленной навигационным стеком. В этом разделе показано, как настроить ПИД-регулятор с помощью lino_pid, подключить компоненты и загрузить код базового контроллера на плату Teensy.

## 2.1 загружаем прошивку

Прежде чем загружать коды, определите и определите характеристики вашего робота в файле конфигурации.

На компьютере вашего робота откройте и отредактируйте lino_base_config.h:
    
    roscd linorobot/teensy/firmware/lib/config
    nano lino_base_config.h

Обязательно определите переменную DEBUG как 1 для последующей отладки.

Для всех поддерживаемых баз роботов существует только одна прошивка, поэтому вам нужно определить, какую из них вы собираете.

 //раскомментируем базу, которую вы строите
    #define LINO_BASE DIFFERENTIAL_DRIVE // 2WD and Tracked robot w/ 2 motors
    // #define LINO_BASE SKID_STEER      // 4WD robot
    // #define LINO_BASE ACKERMANN       // Car-like steering robot w/ 2 motors
    // #define LINO_BASE ACKERMANN1      // Car-like steering robot w/ 1 motor
    // #define LINO_BASE MECANUM         // Mecanum drive robot

Определить свой драйвер двигателя:

    //раскомментируйте драйвер двигателя, который вы используете
    #define USE_L298_DRIVER
    // #define USE_BTS7960_DRIVER
    // #define USE_ESC

Определить свой IMU:

    //раскомментируйте IMU, который вы используете
    #define USE_GY85_IMU
    // #define USE_MP6050_IMU
    // #define USE_MPU9150_IMU
    // #define USE_MPU9250_IMU

Определить спецификацию вашего робота:

    //define your robot' specs here
    #define MAX_RPM 330               // motor's maximum RPM
    #define COUNTS_PER_REV 1550       // wheel encoder's no of ticks per rev
    #define WHEEL_DIAMETER 0.10       // wheel's diameter in meters
    #define PWM_BITS 8                // PWM Resolution of the microcontroller
    #define LR_WHEELS_DISTANCE 0.235  // distance between left and right wheels
    #define FR_WHEELS_DISTANCE 0.30   // distance between front and rear wheels. Ignore this if you're on 2WD/ACKERMANN
    #define MAX_STEERING_ANGLE 0.415  // max steering angle. This only applies to Ackermann steering

Если вы не уверены, каков PPR энкодера (COUNTS_PER_REV) – вы можете проверить общее количество энкодера с терминала минимального.лаунча (см. 2.3.1). Получите последние данные и поверните колесо на 360 градусов:

PPR = abs(RECENT_COUNT – INITIAL_COUNT) 

Если у вас есть характеристики энкодера и двигателя:

PPR = MOTOR_GEAR_RATIO * ENCODER_RES

Когда вы впервые загружаете свои коды с помощью Platformio, вам будет предложено установить фреймворк (т. е. «teensy»), который вы используете. Нажмите «y», чтобы продолжить установку. После установки платформы подключите плату Teensy к компьютеру робота и загрузите коды:

    roscd linorobot/teensy/firmware
    platformio run --target upload -e <teensyXX>

где TeensyXX — это доска Teensy, которую вы используете. Доступные Варианты:
- teensy31
- teensy32
- teensy35
- teensy36 
- teensy40
- teensy41

Если вы используете IMU MPU6050, не забудьте установить для параметра use_mag в imu_madgwick_filter значение false, поскольку у него нет магнитометра. Откройте imu.launch:

    roscd linorobot/launch/include/imu
    nano imu.launch

Установите для второго параметра значение false:

    <node pkg="imu_filter_madgwick" type="imu_filter_node" name="imu_filter_madgwick" output="screen" respawn="false" >
        <param name="fixed_frame" value="base_footprint" />
        <param name="use_mag" value="true" />
        <param name="publish_tf" value="false" />
        <param name="use_magnetic_field_msg" value="true" /> 
        <param name="world_frame" value="enu" />
        <param name="orientation_stddev" value="0.05" />
    </node>

## 2.2 Сборка аппаратного обеспечения

Прежде чем подключать компоненты, постройте основу из деревянной доски, акрилового листа или любого материала, на котором можно установить электронику, двигатели и колеса. Несколько идей для вашей базы роботов:  

![klamtare-box-with-lid-in-outdoor-grey__0400256_pe564177_s4](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-1.jpg)

Ящик для хранения из [Икеа](http://www.ikea.com/au/en/catalog/products/30292361/). (Фото Икеа)

![enclosure-box-outdoor-241-x-18-x-95cm](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-2.jpg)

Пластиковый короб-корпус. Вы можете легко найти это в строительных магазинах.

![скриншот-from-2017-02-02-222246](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-3.png)

Жестяной ящик для хранения. (Более металлический вид)

Когда у вас будет основа, соедините компоненты, как показано ниже.
Если вы используете IMU MPU6050, не забудьте установить для параметра use_mag в imu_madgwick_filter значение false, поскольку у него нет магнитометра. Откройте imu.launch:

### 2.2.1 Подключение

Аппаратное обеспечение спроектировано так, чтобы быть модульным и масштабируемым в будущем.  Все платформы построены с использованием драйвера двигателя L298N (2 А) и двигателей со встроенными энкодерами. Если вашему роботу требуется гораздо более высокая мощность двигателя или более высокое разрешение энкодера, вы можете выбрать компоненты с лучшими характеристиками и использовать те же назначения контактов, что и ниже, без переписывания прошивки.

#### IMU
Прежде всего вам необходимо подключить IMU к плате Teensy для калибровки. Поскольку процесс калибровки требует наклона IMU в разных направлениях, было бы удобно, особенно для более тяжелых роботов, откалибровать IMU перед подключением остальных компонентов. Подключите IMU к плате Teensy, как показано ниже, и не забудьте отметить, какая сторона IMU будет обращена вперед. Это необходимо для того, чтобы гарантировать правильную ориентацию IMU после установки его в робота. Для калибровки выполните на роботизированном компьютере следующую команду:

Откройте новый терминал и запустите Minimal.launch:

    roslaunch linorobot minimal.launch

На другом терминале запустить узел калибровки IMU:

    Roscd линоробот/параметр/IMU
    МВ imu_calib.yaml imu_calib0.yaml 
    rosrun imu_calib do_calib

Следуйте инструкциям на терминале до завершения процесса калибровки. Это нормально, что каждый шаг может занять некоторое время, поэтому не завершать программу. После этого проверьте, сохранен ли файл калибровки.

    ls imu_calib.yaml

#### ЭНКОДЕР

Не все двигатели имеют встроенные энкодеры, особенно двигатели с высоким крутящим моментом. Если вам нужно использовать внешний энкодер, вы можете использовать двухвальный двигатель, чтобы оставить запасной вал для энкодера, или использовать шкив для привода как колес, так и энкодера. 

![скриншот-from-2016-12-18-201829](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-4.png) 

Фотография двухвального двигателя, соединенного с колесом (слева) и энкодером колеса (справа). Двигатель со встроенным энкодером

#### **Драйвер двигателя**

Если вы заменяете драйвер двигателя более высокой спецификацией, убедитесь, что потребляемая мощность двигателя меньше номинальной мощности драйвера двигателя. Вы можете использовать ту же прошивку и следовать тем же назначениям контактов, приведенным ниже, если ваш новый драйвер двигателя имеет контакты PWM, IN1 и IN2. 

#### Проводка 2WD

![linorobot_2wdrev2_bb](https://github.com/linorobot/lino_docs/blob/master/schematics/v2/linorobot_2wdrev2_bb.png)

#### Проводка 4WD и Mecanum

![linorobot_4wdrev2_bb.png](https://github.com/linorobot/lino_docs/blob/master/schematics/v2/linorobot_4wdrev2_bb.png)

#### Ackermann Проводка рулевого управления

![linorobot_ackermannrev2_bb.png](https://github.com/linorobot/lino_docs/blob/master/schematics/v3/linorobot_ackermannrev3_bb.png) 

## 2.3 Запуск робота

### 2.3.1 Управление роботом 

Теперь проверьте правильность направления колес. Поднимите робота с земли, чтобы колеса могли свободно вращаться.

Если вы собираете робота с механическим приводом, обратите внимание на ориентацию ролика ниже:

![Ориентация Mecanum](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-5.png) 

На компьютере вашего робота запустите файл запуска для запуска ROS и rosserial_python:

    roslaunch linorobot minimal.launch

На своем компьютере разработчика запустите teleop_twist_keyboard:

    rosrun teleop_twist_keyboard teleop_twist_keyboard.py

Следуйте инструкциям на терминале, чтобы переместить робота.

Для рулевых роботов Ackermann угловая скорость преобразуется в угол поворота робота, поскольку он не может вращаться на месте. Проверьте, поворачиваются ли передние колеса влево и вправо, когда вы нажимаете «j» и «l» соответственно.

### 2.3.2 Проверка показаний энкодера

Далее проверьте правильность показаний энкодера с терминала, где вы запускали minimal.launch.  Все показания энкодера должны увеличиваться при движении вперед и уменьшаться при движении назад.

### 2.3.3 Устранение неполадок

Если при движении вперед или назад направление вращения колеса неправильное, поменяйте местами назначения контактов MOTOR*_IN_A и MOTOR*_IN_B в файле конфигурации, указанном в разделе 2.1.1.

Если энкодер возвращает противоположные результаты, поменяйте местами назначения контактов для MOTOR*_ENCODER_A и MOTOR*_ENCODER_B в файле конфигурации, указанном в разделе 2.1.1.

Если передние колеса робота Аккермана вращаются в противоположном направлении, поменяйте местами PI и 0 в функции steer().

    servo_steering_angle = mapFloat (steering_angle, -MAX_STEERING_ANGLE, MAX_STEERING_ANGLE, PI, 0) * (180 / PI);

## 2.4 Калибровка ПИД-регулятора

Чтобы поддерживать скорость, передаваемую навигационным стеком, ваш ПИД-регулятор должен быть правильно настроен.  Вы можете использовать lino_pid для настройки констант PID.

На компьютере вашего робота откройте новый терминал:

Запустить minimal.launch:

    roslaunch linorobot minimal.launch

На своем компьютере разработки откройте 3 новых терминала:

Запустить pid_configure:

    rosrun lino_pid pid_configure

Запустить teleop_twist_keyboard:

    rosrun teleop_twist_keyboard teleop_twist_keyboard.py

Открыть запрос:

    rqt

После открытия панели мониторинга импортируйте файл .perspective, нажав «Перспектива» > «Импортировать», и выберите lino_pid.perspective из пакета lino_pid: ~/catkin_ws/src/lino_pid/lino_pid.perspective.

![График PID](https://github.com/linorobot/lino_docs/blob/master/imgs/wiki/2-6.png) 

Нажмите pid_configure в окне «Динамическая реконфигурация» и сдвиньте параметры в правом нижнем углу окна, чтобы настроить константы PID. Управляйте роботом и смотрите результаты на графике.

[Здесь](http://smithcsrobot.weebly.com/uploads/6/0/9/5/60954939/pid_control_document.pdf) приведены несколько советов по настройке констант PID (стр. 13).

После настройки констант PID запишите значения и отредактируйте файл конфигурации:

    roscd linorobot/teensy/firmware/lib/config
    nano lino_base_config.h

и измените значения K_P, K_I, K_D на записанные вами значения PID. Также не забудьте изменить значение переменной DEBUG обратно на 0.

    #define K_P 0.6 // константа P
    #define K_I 0.3 // константа I
    #define K_D 0.5 // константа D

Загрузите обновленные константы PID на плату Teensy:

    roscd linorobot/teensy/firmware
    Platformio run --target upload -e <teensyXX>

где TeensyXX — это доска Teensy, которую вы используете. Доступные Варианты:
- teensy31
- teensy32
- teensy35
- teensy36 
- teensy40
- teensy41

# 3. Одометрия

Большой! База роботов готова и готова к окончательному расчету. Перейдите на [страницу] одометрии (https://github.com/linorobot/linorobot/wiki/3.-Odometry).