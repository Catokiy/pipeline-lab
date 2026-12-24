# Отчёт по лабораторной «Сквозной пайплайн»

Репозиторий: https://github.com/Catokiy/pipeline-lab

Основной workflow: [.github/workflows/ci.yml](.github/workflows/ci.yml). Деплой: [docker-compose.deploy.yml](docker-compose.deploy.yml).

## Занятие 1

- Создан открытый репозиторий `Catokiy/pipeline-lab`, исходный код отправлен в `main`. [Первый коммит и состав исходного пуша](evidence/lesson1-first-push.png).
- Локально выполнены `ruff check app` и `pytest app/tests -v`: 3 теста пройдены. Flask локально ответил `{"status":"ok"}` на `/health` и версией `dev` на `/`.
- Прогон lint + test + build + Trivy после обновления базового образа: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50113272928), [скриншот](evidence/lesson1-ci-green.png).
- До исправления Trivy остановил пайплайн на CRITICAL для `python:3.8-slim`: [Failed run](https://github.com/Catokiy/pipeline-lab/actions/runs/50112938017), [скриншот отчёта Trivy](evidence/lesson1-trivy-report.png), [полный лог](evidence/lesson1-trivy-critical-failure.log). Базовый образ заменён на `python:3.12-slim`: [лог зелёного прогона](evidence/lesson1-trivy-fixed.log).
- Образ опубликован в GHCR с SHA-тегом и `latest`: [лог публикации](evidence/lesson1-ghcr-publish.log). Пакет публичный; в полном списке видны SHA, `latest` и релизные теги `0.1.0`, `0.2.0`, `1.0.0`, `1.0.1`: [GHCR](https://github.com/Catokiy/pipeline-lab/pkgs/container/pipeline-lab), [скриншот](evidence/task02-ghcr-tags.png).
- В JCR настроены remote `docker-ghcr` → `https://ghcr.io` и virtual `docker`. Pull-through и деплой выполнены из `localhost:8081/docker/catokiy/pipeline-lab:latest`.
- Ответ приложения и статус контейнеров: [lesson1-deploy.txt](evidence/lesson1-deploy.txt). В `version` возвращён полный SHA коммита `7cf9776146b193556c97aeffeb5c78afb89b3651`.

## Занятие 2

### Задание 1. Кэши

В `actions/setup-python` добавлены `cache: pip` и `cache-dependency-path: app/requirements-dev.txt`. Docker-сборка переведена на `setup-buildx-action` + `build-push-action` с `cache-from: type=gha` и `cache-to: type=gha,mode=max`.

Сборка сначала загружается в локальный Docker (`load: true`) и проходит Trivy. Публикация выполняется отдельным `build-push-action` с тем же кэшем: так в GHCR попадает только образ, прошедший сканирование, без повторной сборки слоёв.

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: app/requirements-dev.txt

- uses: docker/setup-buildx-action@v3

- name: Build image
  uses: docker/build-push-action@v6
  with:
    context: app
    load: true
    build-args: APP_VERSION=${{ steps.version.outputs.value }}
    tags: ${{ steps.meta.outputs.tags }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

- До включения кэша docker-джоба: 47 с, [run](https://github.com/Catokiy/pipeline-lab/actions/runs/50113710047), [скриншот](evidence/task01-cache-before.png).
- Первый запуск с созданием кэша: 55 с, [скриншот](evidence/task01-cache-first.png), [лог](evidence/task01-cache-first.log).
- Повторный запуск: 48 с, [скриншот](evidence/task01-cache-second.png), [лог](evidence/task01-cache-second.log).

Второй прогон быстрее, потому что pip и неизменённые Docker-слои восстанавливаются из GitHub Actions Cache вместо повторной загрузки и сборки.

### Задание 2. Версия из git-тега

Workflow запускается по `main` и `v*`. `docker/metadata-action@v5` формирует `sha-<полный SHA>`, semver и `latest`; `APP_VERSION` получает версию без `v` для тега и SHA для ветки.

```yaml
on:
  push:
    branches: [main]
    tags: [v*]

# В джобе docker:
- name: Generate image tags
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ${{ env.IMAGE_NAME }}
    tags: |
      type=sha,prefix=sha-,format=long
      type=semver,pattern={{version}}
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

- Прогон `v0.1.0`: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50117111467), [лог](evidence/task02-v0.1.0.log).
- В GHCR присутствуют `0.1.0` и `latest`: [скриншот списка тегов](evidence/task02-ghcr-tags.png).
- После pull-through, staging и promotion приложение отвечает `{"service":"demo-app","version":"0.1.0"}`: [task06-deploy-0.1.0.txt](evidence/task06-deploy-0.1.0.txt).

### Задание 3. HIGH и ignore-unfixed

Без фильтра Trivy нашёл 60 HIGH-находок: [лог](evidence/task03-high-with-unfixed.log). У большинства статус `affected` или `fix_deferred`, а поле fixed version пустое: исправления в репозиториях дистрибутива ещё нет, поэтому обновить такие пакеты невозможно. Добавлен `ignore-unfixed: true`.

После `ignore-unfixed` осталось 11 записей с пятью уникальными CVE ([лог](evidence/task03-ignore-unfixed.log)):

- `CVE-2026-136270`, `libc-bin` / `libc6`, фикс `2.41-12+deb13u6`;
- `CVE-2026-107494` и `CVE-2026-124709`, `libssl3t64` / `openssl` / `openssl-provider-legacy`, фикс `3.5.10-1~deb13u1`;
- `CVE-2026-124851`, `libzstd1`, фикс `1.5.7+dfsg-1+deb13u1`;
- `CVE-2026-150246`, `login.defs` / `passwd`, фикс `1:4.17.5-0+deb13u1`.

Выбрано исправление вместо подавления: пакеты обновляются через `apt-get install --only-upgrade`; `libc6` и `openssl-provider-legacy` обновляются как зависимости указанных пакетов. Это устраняет уязвимости, хотя слой зависит от текущего состояния Debian-репозиториев.

```dockerfile
RUN apt-get update \
    && apt-get install --only-upgrade -y --no-install-recommends \
        libc-bin libssl3t64 openssl libzstd1 login passwd \
    && rm -rf /var/lib/apt/lists/*
```

Прогон с `CRITICAL,HIGH` зелёный: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50118848675), [лог](evidence/task03-fixed-success.log). В [.trivyignore](.trivyignore) зафиксировано отсутствие подавленных CVE.

### Задание 4. Сломанный pipeline

1. `ruff` был вложен в шаг установки зависимостей → исправлена структура YAML, каждый `run` стал отдельным шагом.
2. Имя образа содержало `DEMO-APP` и владельца `Catokiy` в верхнем регистре → всё имя приведено к lowercase.
3. Push выполнялся без аутентификации → перед ним добавлен `docker/login-action@v3` с `GITHUB_TOKEN`.

Итоговый прогон перед удалением `broken.yml`: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50120509075), [скриншот](evidence/task04-fixed-green.png), [лог](evidence/task04-fixed-success.log). Файл удалён коммитом `f3ccd85`.

### Задание 5. Smoke-тест

Джоба `smoke` зависит от публикации, скачивает образ по полному SHA-тегу, запускает его, с повторами проверяет HTTP и JSON `/health`, затем проверяет версию в `/`.

```yaml
smoke:
  needs: docker
  runs-on: ubuntu-latest
  steps:
    - name: Login to GHCR
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Pull and run published image
      run: |
        docker pull "${IMAGE_NAME}:sha-${GITHUB_SHA}"
        docker run -d --name smoke-app -p 8000:8000 "${IMAGE_NAME}:sha-${GITHUB_SHA}"

    - name: Check health and application version
      env:
        EXPECTED_VERSION: ${{ needs.docker.outputs.app-version }}
      shell: bash
      run: |
        health=""
        for attempt in {1..30}; do
          if health=$(curl -fsS http://localhost:8000/health); then
            break
          fi
          sleep 2
        done
        if [ -z "$health" ]; then
          docker logs smoke-app
          exit 1
        fi
        echo "$health"
        echo "$health" | grep -F '{"status":"ok"}'
        curl -fsS http://localhost:8000/ | tee root-response.json
        grep -F "\"version\":\"${EXPECTED_VERSION}\"" root-response.json
```

- При временном HTTP 500 smoke упал через 1 м 13 с повторных попыток: [Failed run](https://github.com/Catokiy/pipeline-lab/actions/runs/50122009337), [скриншот](evidence/task05-smoke-failure.png), [лог](evidence/task05-smoke-http500-failure.log).
- После восстановления endpoint все три джобы зелёные, JSON виден в логе: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50122857863), [скриншот](evidence/task05-smoke-green.png), [лог](evidence/task05-smoke-final-success.log).

### Задание 6. Promotion staging → release

Созданы `docker-staging-local` и `docker-release-local`. Образ `0.1.0` скачан через virtual-репозиторий, отправлен в staging и скопирован в release:

```bash
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag 0.1.0 --copy
jf rt s "docker-release-local/"
```

[Вывод promotion и список из 10 артефактов](evidence/task06-promote-0.1.0.txt). [Деплой из release](evidence/task06-deploy-0.1.0.txt).

Promotion отличается от прямого push тем, что уже проверенный в staging набор слоёв и manifest копируется между репозиториями без повторной сборки. `--copy` сохраняет образ в staging для аудита и повторных проверок; release становится отдельной точкой допущенных версий.

### Задание 7. Откат

В `0.2.0` добавлено видимое поле `track: rollback-demo`. Перед откатом `/` вернул версию `0.2.0`: [до](evidence/task07-before-rollback.txt).

Для отката изменён только тег в `docker-compose.deploy.yml`, после чего выполнено:

```bash
docker compose -f docker-compose.deploy.yml up -d app
curl http://localhost:8080/
```

Через 13 секунд `/` снова вернул `0.1.0`: [после](evidence/task07-after-rollback.txt). Код и образы при откате не пересобирались.

1. Выпуск с CI и promotion занял около двух минут, откат — 13 секунд.
2. При сборке на сервере откат потребовал бы старого исходного кода, повторной сборки и тех же версий зависимостей; результат был бы медленнее и менее воспроизводим.
3. `latest` указывает на текущую версию и со временем меняется. SHA и semver неизменяемы в рамках выпущенного артефакта, поэтому позволяют точно выбрать предыдущий образ.

### Задание 8. Полный цикл

- Main перед релизом: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50125792232), [скриншот](evidence/task08-main-green.png).
- `v1.0.0`: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50126145833), [скриншот](evidence/task08-v1.0.0-green.png). Образ закэширован JCR и скопирован staging → release: [вывод](evidence/task08-promote-1.0.0.txt).
- Деплой `1.0.0` из release: health `{"status":"ok"}`, версия `1.0.0`, контейнер `Up`: [проверка](evidence/task08-deploy-1.0.0.txt).
- `v1.0.1`: [Success](https://github.com/Catokiy/pipeline-lab/actions/runs/50126967973), [скриншот](evidence/task08-v1.0.1-green.png). Повторены GHCR → JCR → staging → release → deploy.
- Финальный деплой `1.0.1`: [health, версия и docker compose ps](evidence/task08-deploy-1.0.1.txt).
- Откат с `1.0.1` на `1.0.0` занял 12 секунд: [проверка](evidence/task08-rollback-1.0.0.txt). После проверки снова развёрнут `1.0.1`.

Чек-лист самопроверки со скриншотами:

1. В репозитории остался только `ci.yml`, `broken.yml` удалён: [список workflow](evidence/task08-no-broken-workflow.png).
2. `.trivyignore` содержит пояснение, CVE не подавлены: [содержимое файла](evidence/task08-trivyignore.png).
3. Пайплайн зелёный на main: [скриншот](evidence/task08-main-green.png); по тегам — [v1.0.0](evidence/task08-v1.0.0-green.png) и [v1.0.1](evidence/task08-v1.0.1-green.png).
4. Deploy использует `docker-release-local`: [фрагмент deploy-файла](evidence/task08-release-deploy.png), [проверка развёрнутого 1.0.1](evidence/task08-deploy-1.0.1.txt).
5. Откат `1.0.1` → `1.0.0` занял 12 секунд: [вывод с временем и версией](evidence/task08-rollback.png).
