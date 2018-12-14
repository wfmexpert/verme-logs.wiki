Логирование предполагает возможность экспорта записей через действия, приложение `applogs` требует для работы приложение`xlsexport`.

Приложение `applogs` пишет логи в отдельную базу, поэтому необходимо внести изменеия в settings.py, добавив соответствующий роутер (`'applogs.db_router.LogsDBRouter'`) в секцию роутеров

пример:
```
DATABASE_ROUTERS = [
    'wfm.default_db_router.DefaultDBRouter',
    **'applogs.db_router.LogsDBRouter',**
]
```
класс фильтра логов

пример:
```
class F(logging.Filter):
    """ Этот "фильтр" не фильтрует, а добавляет в объекты record айпи и имя
        юзера, делающего запрос, чтоб форматтер их вставил потом в строку """
    def filter(self, record):
        # TODO: похоже, это всё больше не работает, потому что вместо request'а тут какой-то socket
        request = getattr(record, 'request', None)

        if request and hasattr(request, 'user'):  # user
            record.user = request.user
        else:
            record.user = '--'

        if request and hasattr(request, 'META'):  # IP
            x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
            if x_forwarded_for:
                record.ip = x_forwarded_for.split(',')[-1]
            else:
                record.ip = request.META.get('REMOTE_ADDR')
        else:
            record.ip = '--'

        return True
```
блок `LOGGING` с указанием обработчика (`'applogs.handlers.DBLogsHandler'`)

пример:
```
LOGGING = {
    'version': 1,
    'disable_existing_loggers': True,
    'filters': {
        'main': {
            '()': F
        }
    },
    'formatters': {
        'stamp': {
            'format': '%(levelname)s [%(asctime)s] %(ip)s "%(user)s" %(name)s.%(module)s %(message)s'
        },
    },
    'handlers': {
        'file_main': {
            'class': 'logging.FileHandler',
            'filename': os.path.join(BASE_DIR, 'logs', 'main.log'),
            'formatter': 'stamp',
            'filters': ['main'],
        },
        'console': {
            'class': 'logging.StreamHandler',
            'formatter': 'stamp',
            'filters': ['main'],
        },
        'db': {
            'class': 'applogs.handlers.DBLogsHandler',
            'filters': ['main'],
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file_main', 'console'],
            'level': 'WARNING',
        },
        'apps': {
            'handlers': ['file_main', 'console'],
            'level': 'DEBUG',
        },
        'command': {
            'handlers': ['db', 'console'],
            'level': 'DEBUG',
        },
        'api': {
            'handlers': ['db', 'console'],
            'level': 'DEBUG',
        },
        'remote_service': {
            'handlers': ['db', 'console'],
            'level': 'DEBUG',
        },
    },
}
```
а также указать дополнительную базу `applogs` в секцию `DATABASES` файла `settings_local.py`
пример:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'HOST': os.environ.get('WFM_DB_HOST', '127.0.0.1'),
        'NAME': os.environ.get('WFM_DB_NAME', 'out_db'),
        'USER': os.environ.get('WFM_DB_USER', 'wfm'),
        'PASSWORD': os.environ.get('WFM_DB_PASSWORD', 'wfm'),
    },
    'applogs': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'HOST': os.environ.get('WFM_DB_HOST', '127.0.0.1'),
        'NAME': 'app_logs',
        'USER': os.environ.get('WFM_DB_USER', 'wfm'),
        'PASSWORD': os.environ.get('WFM_DB_PASSWORD', 'wfm'),
    },
}

```
