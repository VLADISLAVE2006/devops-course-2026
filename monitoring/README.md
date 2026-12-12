# DevOps VM — Иванов

На учебной Ubuntu VM с Docker Compose из каталога monitoring выполните `docker compose config -q`, затем `docker compose up -d`. Сервисы слушают loopback. Пробросьте через SSH порты 9090 и 3000. При первом входе смените пароль Grafana. Импортируйте dashboard.json. Проверьте up в Prometheus. Для остановки с сохранением данных используйте docker compose down без -v.
