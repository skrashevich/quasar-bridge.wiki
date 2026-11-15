[Главная и все разделы](Home)

<!-- guide:start 325:429 -->
# Подписка ChatGPT/Codex

Режим `llm_api: "chatgpt"` использует план ChatGPT через
[Sign in with ChatGPT для локальных приложений](https://developers.openai.com/siwc/token-sharing-open-source).
Доступность зависит от аккаунта, рабочего пространства и разрешения использовать
план в приложении. Расход учитывается в лимитах подписки; отдельный API-ключ
не нужен. `QUASAR_LLM_API_KEY` в этом режиме игнорируется. Доступ к истории
чатов ChatGPT этот вход не предоставляет.

При новой установке введите `chatgpt` вместо адреса API. Установщик предложит
войти в браузере, загрузит доступные этому аккаунту модели и попросит выбрать
номер. При ручной настройке существующей установки задайте в `config.json`
следующие поля либо используйте
[config.chatgpt.example.json](https://github.com/skrashevich/quasar-bridge/blob/183f2335c742ad1000911c6512cba83fcafff9da/config.chatgpt.example.json):

```json
{
  "mode": "hybrid",
  "llm_api": "chatgpt",
  "llm_base_url": "https://api.openai.com/v1",
  "llm_model": "your-account-model",
  "llm_chatgpt_auth_file": "/data/opt/quasar-bridge/chatgpt-auth.json",
  "llm_reasoning_effort": "low"
}
```

`llm_base_url` можно не указывать: выбирается `https://api.openai.com/v1`.
Другие адреса запрещены, чтобы токен подписки не попал стороннему провайдеру.
Если в `runtime.env` есть переопределения `QUASAR_LLM_API`,
`QUASAR_LLM_BASE_URL` или `QUASAR_LLM_MODEL`, измените их тоже: окружение
имеет приоритет над JSON. Модель должна быть доступна вашему аккаунту.
Точный идентификатор можно узнать командой `chatgpt-models` после входа.

Для входа на колонке **на компьютере** откройте SSH-туннель и оставьте его работать:

```sh
ssh -N -L 1455:127.0.0.1:1455 -p 2222 root@SPEAKER_IP
```

В другом терминале выполните:

```sh
ssh -t -p 2222 root@SPEAKER_IP /data/opt/quasar-bridge/app/control.sh chatgpt-login
```

Откройте напечатанную ссылку в браузере компьютера, войдите в ChatGPT и
разрешите Quasar Bridge использовать план. Обратный вызов браузера пройдёт
через туннель на колонку. Вход ожидается до 10 минут. Если локальный порт
1455 занят Codex, завершите его текущую процедуру входа либо выберите другой
порт: туннель и `-chatgpt-login-listen` должны указывать один и тот же порт.
Сам сервис Quasar Bridge не нужно останавливать для повторного входа.

После входа проверьте доступные модели, замените `your-account-model`
на нужный идентификатор, проверьте подключение и перезапустите сервис:

```sh
ssh -p 2222 root@SPEAKER_IP /data/opt/quasar-bridge/app/control.sh chatgpt-models
ssh -p 2222 root@SPEAKER_IP /data/opt/quasar-bridge/app/control.sh check-backends
ssh -p 2222 root@SPEAKER_IP /data/opt/quasar-bridge/app/control.sh restart
```

Состояние входа показывает `control.sh chatgpt-status`. Выход:
`control.sh chatgpt-logout`; он отзывает обновляемую сессию и удаляет локальные
токены, сохраняя регистрацию для повторного входа. Если удалённый отзыв
не подтверждён из-за сети, команда сообщает об этом; отключить приложение
можно также в настройках ChatGPT.

При запуске обычного бинарника доступны те же команды:

```sh
quasar-bridge -config config.json -chatgpt-auth login
quasar-bridge -config config.json -chatgpt-auth status
quasar-bridge -config config.json -chatgpt-auth models
quasar-bridge -config config.json -chatgpt-auth logout
```

JSON-конфигурация должна существовать и проходить проверку. Если файл учётных
данных не задан, используется каталог конфигурации ОС:
`quasar-bridge/chatgpt.json` внутри `os.UserConfigDir()`. Для колонки укажите
постоянный путь в `/data`. Файл создаётся атомарно с правами `0600`.
Токен обновляется автоматически, обновления сериализуются между процессами.
Не публикуйте файл и не добавляйте его в репозиторий. Для другого аккаунта
или рабочего пространства выберите другой `llm_chatgpt_auth_file` и выполните
вход; переключение файла в конфигурации требует перезапуска сервиса.
Кеш `~/.codex/auth.json` к этому формату не подходит: Bridge использует
собственную регистрацию приложения и не меняет сессию Codex.

По [ограничениям режима подписки](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations)
запросы используют `store=false`, `stream=true` и передают контекст в каждом
запросе. Bridge принимает результат только после `response.completed`:
обрыв потока или ошибка не приводят к выполнению частичных вызовов инструментов.
История диалога, локальные инструменты и подключённые MCP работают через
function tools. Для классификации и планирования JSON запрашивается промптом
и проверяется мостом. `llm_chat_parameters` не поддерживается;
`llm_max_output_tokens` не передаётся, поскольку этот параметр запрещён
для подписки. Общий таймаут прямого запроса — 60 секунд. Из hosted-инструментов
можно указать только `web_search`, если он доступен модели и аккаунту;
`code_interpreter` отклоняется при проверке конфигурации.

При исчерпании лимита Bridge сообщает ошибку; платный API автоматически
не подключается. Проверить расход и разрешения приложения можно в
[ChatGPT → Settings → Usage](https://chatgpt.com/settings/usage).
Ошибки доступа и недоступные модели нужно проверить для выбранного аккаунта;
сам факт наличия подписки не гарантирует доступ к каждой модели.

<!-- guide:end -->

## Связанные разделы

- [API LLM: модели и совместимость](Настройка-LLM)
- [Home Assistant: подключение и особенности](Home-Assistant)

---

Источник: [docs/guide.md, PR #70, `183f233`](https://github.com/skrashevich/quasar-bridge/blob/183f2335c742ad1000911c6512cba83fcafff9da/docs/guide.md). [Оглавление](Home) · [Проверка переноса](Проверка-переноса).
