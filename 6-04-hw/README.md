# Домашнее задание к занятию "`Docker. Часть 2`" - `Дроздов Павел`

### Код решения полностью находится в этой же папке
[docker-compose.yml](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/docker-compose.yml)
[custom.ini](https://github.com/PablitoTordo/hw/6-04-hw/blob/main/grafana/custom.ini)
[alertmanager.yml](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/alertmanager/alertmanager.yml)
[prometheus.yml](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/prometheus/prometheus.yml)

### Задание 1

Напишите ответ в свободной форме, не больше одного абзаца текста.

Установите Docker Compose и опишите, для чего он нужен и как может улучшить лично вашу жизнь.

### Решение 1

Docker Compose — это инструмент для управления многоконтейнерными приложениями Docker. Использование Docker Compose ускоряет работу благодаря реализации подхода IaC(Infrastructure as Code)

---

### Задание 2

Выполните действия и приложите текст конфига на этом этапе.

Создайте файл docker-compose.yml и внесите туда первичные настройки:
   - version;
   - services;
   - volumes;
   - networks.

При выполнении задания используйте подсеть 10.5.0.0/16.
Ваша подсеть должна называться: <ваши фамилия и инициалы>-my-netology-hw.
Все приложения из последующих заданий должны находиться в этой конфигурации.

### Решение 2
```
version: "3"

services:

volumes:

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```
---

### Задание 3

Выполните действия:

1. Создайте конфигурацию docker-compose для Prometheus с именем контейнера <ваши фамилия и инициалы>-netology-prometheus.
2. Добавьте необходимые тома с данными и конфигурацией (конфигурация лежит в репозитории в директории 6-04/prometheus ).
3. Обеспечьте внешний доступ к порту 9090 c докер-сервера.

### Решение 3
```
version: "3"

services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    ports:
      - 9090:9090
    networks:
      - drozdovpv-my-netology-hw
    restart: always

volumes:
  prometheus_data: {}

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

### Задание 4

Выполните действия:

1. Создайте конфигурацию docker-compose для Pushgateway с именем контейнера <ваши фамилия и инициалы>-netology-pushgateway.
2. Обеспечьте внешний доступ к порту 9091 c докер-сервера.

### Решение 4
```
version: "3"

services:
  prometheus:
    image: prom/prometheus:latest
    conteiner_name: drozdovpv-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    ports:
      - 9090:9090
    networks:
      - drozdovpv-my-netology-hw
    restart: always


  pushgateway:
    image: prom/pushgateway:latest
    conteiner_name: drozdovpv-netology-pushgateway
    ports:
     - "9091:9091"
    networks:
     - drozdovpv-my-netology-hw
    restart: always

volumes:
  prometheus_data: {}

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```

### Задание 5

Выполните действия:

1. Создайте конфигурацию docker-compose для Grafana с именем контейнера <ваши фамилия и инициалы>-netology-grafana.
2. Добавьте необходимые тома с данными и конфигурацией (конфигурация лежит в репозитории в директории 6-04/grafana).
3. Добавьте переменную окружения с путем до файла с кастомными настройками (должен быть в томе), в самом файле пропишите логин=<ваши фамилия и инициалы> пароль=netology.
4. Обеспечьте внешний доступ к порту 3000 c порта 80 докер-сервера.

### Решение 5
```
version: "3"

services:
  prometheus:
    image: prom/prometheus:latest
    conteiner_name: drozdovpv-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    ports:
      - 9090:9090
    networks:
      - drozdovpv-my-netology-hw
    restart: always


  pushgateway:
    image: prom/pushgateway:latest
    conteiner_name: drozdovpv-netology-pushgateway
    ports:
     - "9091:9091"
    networks:
     - drozdovpv-my-netology-hw
    restart: always

  grafana:
    image: grafana/grafana:latest
    container_name: drozdovpv-netology-grafana
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana:/etc/grafana
    networks:
      - drozdovpv-my-netology-hw
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```
`grafana/custom.ini :`
```
[security]

admin_user = drozdovpv
admin_password = netology
```

### Задание 6

Выполните действия:

1. Настройте поочередность запуска контейнеров.
2. Настройте режимы перезапуска для контейнеров.
3. Настройте использование контейнерами одной сети.
4. Запустите сценарий в detached режиме.

### Решение 6
```
version: "3"

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: drozdovpv-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - drozdovpv-my-netology-hw
    restart: always


  pushgateway:
    image: prom/pushgateway:latest
    container_name: drozdovpv-netology-pushgateway
    ports:
      - "9091:9091"
    networks:
      - drozdovpv-my-netology-hw
    depends_on:
      - prometheus
    restart: always

  grafana:
    image: grafana/grafana:latest
    container_name: drozdovpv-netology-grafana
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana:/etc/grafana
    networks:
      - drozdovpv-my-netology-hw
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```
![](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/img/2)

### Задание 7

`Выполните действия:`

1. Выполните запрос в Pushgateway для помещения метрики <ваши фамилия и инициалы> со значением 5 в Prometheus:
```
echo "<ваши фамилия и инициалы> 5" | curl --data-binary @- http://localhost:9091/metrics/job/netology
```
2. Залогиньтесь в Grafana с помощью логина и пароля из предыдущего задания.
3. Cоздайте Data Source Prometheus (Home -> Connections -> Data sources -> Add data source -> Prometheus -> указать “Prometheus server URL = http://prometheus:9090” -> Save & Test).
4. Создайте график на основе добавленной в пункте 5 метрики (Build a dashboard -> Add visualization -> Prometheus -> Select metric -> Metric explorer -> <ваши фамилия и инициалы -> Apply).
В качестве решения приложите:
   - docker-compose.yml целиком;
   - скриншот команды docker ps после запуске docker-compose.yml;
   - скриншот графика, построенного на основе вашей метрики.


### Решение 7

`docker-compose.yml`
```
version: "3"

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: drozdovpv-netology-prometheus
    volumes:
      - ./prometheus/:/etc/prometheus/
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - drozdovpv-my-netology-hw
    restart: always


  pushgateway:
    image: prom/pushgateway:latest
    container_name: drozdovpv-netology-pushgateway
    ports:
      - "9091:9091"
    networks:
      - drozdovpv-my-netology-hw
    depends_on:
      - prometheus
    restart: always

  grafana:
    image: grafana/grafana:latest
    container_name: drozdovpv-netology-grafana
    ports:
      - "80:3000"
    environment:
      - GF_PATHS_CONFIG=/etc/grafana/custom.ini
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana:/etc/grafana
    networks:
      - drozdovpv-my-netology-hw
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  drozdovpv-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
```
![`docker ps`](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/img/4)
![График](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/img/3)

### Задание 8

`Выполните действия:`

1. Остановите и удалите все контейнеры одной командой.

### Решение 8
![](https://github.com/PablitoTordo/hw/blob/main/6-04-hw/img/5)