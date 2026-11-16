[Главная и все разделы](Home)

<!-- guide:start 103:286 -->
# 3. Подключить LLM и Home Assistant

## API LLM

Скопируйте основной пример и откройте локальные файлы настроек:

```sh
cp config.example.json config.json
cp runtime.env.example runtime.env
chmod 600 config.json runtime.env
```

В `config.json` задайте:

- `mode`: `hybrid`;
- `llm_base_url`: базовый URL API **с `/v1`, без `/chat/completions` или `/responses`**;
- `llm_model`: точный идентификатор доступной модели;
- `home_warm_area`: при необходимости имя области HA, например `Кабинет`.

Если API требует ключ, запишите его в `QUASAR_LLM_API_KEY` в `runtime.env`.
Встроенная пара логин/пароль в URL не поддерживается.

Интерактивный установщик запрашивает доступные модели у выбранного провайдера
через `GET /models` и предлагает выбрать номер из списка. Сначала указываются
адрес и ключ API, для ChatGPT выполняется вход в браузере. Выбранный
идентификатор сохраняется в `QUASAR_LLM_MODEL`. При ошибке API или пустом
списке можно повторить настройку подключения либо отменить установку.

Для Chat Completions установщик также подбирает совместимые параметры запроса.
Сначала он проверяет стандартный набор; при HTTP 400/422 пробует убрать
отклонённое поле. Если сервер не указывает поле, по очереди убираются
`chat_template_kwargs`, `temperature`, `response_format`, `reasoning_effort`,
а `max_tokens` заменяется на `max_completion_tokens` или убирается совсем.
Каждый вариант должен вернуть обычный ответ и корректный JSON-объект.
Подбор ограничен десятью вариантами и двумя минутами. Ошибки авторизации,
квоты, доступности модели, региона и сети не исправляются перебором.

Рабочий объект сохраняется в `QUASAR_LLM_CHAT_PARAMETERS` в `runtime.env`
и переопределяет весь `llm_chat_parameters` из `config.json`.
Например, `{"chat_template_kwargs":null}` убирает это поле из запросов.
При явной настройке нового подключения подбор начинается со стандартных
параметров. Обновление с сохранением настроек их не меняет; отмена установки
восстанавливает прежние `config.json` и `runtime.env`.

Для обычных API-провайдеров установщик показывает HTTP-код и тело ошибки
LLM-сервера, включая неудачные
попытки, после которых удалось подобрать рабочий вариант. Ответы размером
до 2 МиБ выводятся полностью; превышение лимита или обрыв чтения помечаются
явно. Это действует также для получения моделей и проверки подключений.
Для Responses и ChatGPT подбор параметров не запускается. Вход через подписку
ChatGPT сохраняет прежний формат диагностики авторизации.

Подбор можно запустить отдельно, без записи настроек:

```sh
sh /data/opt/quasar-bridge/app/start.sh -probe-llm-compat
```

Команда использует выбранную модель, выводит рабочий JSON-объект в stdout,
а ответы сервера при ошибках — в stderr.

Для самостоятельной настройки список можно получить без генерации ответа:

```sh
quasar-bridge -config config.json -list-models
```

Команда использует тот же ключ или аккаунт ChatGPT, что и ответы LLM.
Она выводит по одной модели на строку: идентификатор и подпись, разделённые
табуляцией. Подпись заключена в кавычки. `llm_model` для этой команды и
`-chatgpt-auth` можно оставить пустым; обычный запуск и `-check-config`
по-прежнему требуют выбранную модель в режиме `hybrid`.

По умолчанию (`llm_api: "chat_completions"`) клиент делает
`POST /chat/completions` с `stream=false`, `temperature=0`,
`max_tokens=1024` и `chat_template_kwargs.enable_thinking=false`.
Для классификации и планирования действий он также передаёт
`response_format={"type":"json_object"}`. Сервер API должен принимать эти
параметры и возвращать `choices[0].message.content`.

Параметры запроса можно явно заменить через `llm_chat_parameters`.
Значение `null` удаляет поле из запроса, остальные значения заменяют его
целиком. Допускаются `temperature`, `max_tokens`, `max_completion_tokens`,
`response_format`, `chat_template_kwargs` и `reasoning_effort`. Поле
`response_format` применяется только к классификации и структурированному
планированию; обычные ответы остаются текстовыми. Модель, сообщения,
потоковый режим и настройки вызова инструментов задаёт мост. Непустой
`llm_chat_parameters` требует `llm_api: "chat_completions"` и перезапуска.
Формат и допустимые значения параметров зависят от выбранного API.

При работе с Gemini через Chat Completions мост сохраняет непрозрачные
`extra_content` сообщений и вызовов инструментов, включая
[`google.thought_signature`](https://ai.google.dev/gemini-api/docs/generate-content/thought-signatures).
Для endpoint `generativelanguage.googleapis.com` и моделей с последним
компонентом имени `gemini-*` (включая `models/gemini-*` и `google/gemini-*`
через прокси) автоматическая предзагрузка отключена: время, историю и
страницы запрашивает сама модель через подписанные вызовы. Это может
потребовать дополнительного раунда в пределах настроенных лимитов.
Результаты остаются недоверенными данными инструментов; запрет сетевых
вызовов после чтения истории сохраняется. Обычные OpenAI-совместимые
endpoint’ы и Responses API сохраняют прежнюю предзагрузку.

Для [OpenAI-совместимого endpoint Anthropic](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk)
отключите несовместимые параметры явно:

```json
{
  "llm_api": "chat_completions",
  "llm_base_url": "https://api.anthropic.com/v1",
  "llm_model": "claude-haiku-5-5",
  "llm_chat_parameters": {
    "temperature": null,
    "response_format": null,
    "chat_template_kwargs": null
  }
}
```

Ключ Anthropic задаётся через `QUASAR_LLM_API_KEY`. Параметры запроса задаются
явно и не зависят от имени хоста или модели.
JSON для классификации и планирования запрашивается инструкцией в промпте,
а результат проверяется мостом; серверная гарантия JSON-схемы здесь не
используется. Некорректный JSON приводит к штатной обработке ошибки,
а не к выполнению непроверенного плана.

Для [Responses API OpenAI](https://developers.openai.com/api/docs/guides/migrate-to-responses)
выберите `llm_api: "responses"`. Это позволяет использовать reasoning-модели
с локальными function tools, в том числе настроенными MCP-серверами:

```json
{
  "llm_base_url": "https://api.openai.com/v1",
  "llm_model": "your-reasoning-model",
  "llm_api": "responses",
  "llm_reasoning_effort": "low",
  "llm_max_output_tokens": 4096,
  "llm_hosted_tools": ["web_search", "code_interpreter"]
}
```

Это фрагмент настроек для добавления в `config.json`. Ключ по-прежнему
передаётся через `QUASAR_LLM_API_KEY`. Клиент отправляет `POST /responses`
с `stream=false` и `store=false`, без `temperature`, `max_tokens` и
`chat_template_kwargs`. Для классификации и планирования JSON-режим задаётся
через `text.format`. Контекст и результаты локальных инструментов передаются
в `input`; reasoning и другие элементы ответа сохраняются между вызовами
инструментов в рамках одного запроса.

`llm_reasoning_effort` необязателен: пустое значение оставляет выбор API.
Допускаются `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`;
конкретная модель может поддерживать только часть этих значений.
`llm_max_output_tokens` — положительный лимит Responses, по умолчанию 4096,
включающий reasoning-токены и текст ответа. При исчерпании лимита частичный
ответ отклоняется; при необходимости увеличьте бюджет. Эти параметры
не меняют `max_tokens=1024` режима Chat Completions.

`llm_hosted_tools` по умолчанию пуст. Можно включить
[веб-поиск](https://developers.openai.com/api/docs/guides/tools-web-search)
(`web_search`) и
[вычисления](https://developers.openai.com/api/docs/guides/tools-code-interpreter)
(`code_interpreter`, контейнер `auto`); их исполняет OpenAI.
Они работают и без `assistant_tools.enabled`. Для локальных инструментов
web/history/time/MCP требуется `assistant_tools.enabled: true`.
Hosted-инструменты отключены при классификации и структурированном
планировании, после доступа к приватной истории и в финальном раунде агента
при исчерпании его лимита инструментов. `llm_reasoning_effort` и непустой
`llm_hosted_tools` требуют режима `responses`.

Лимиты `assistant_tools.max_calls` и `max_rounds` учитывают локальные
function tools. Внутренние вызовы hosted-инструментов выполняются на стороне
провайдера в рамках одного HTTP-запроса и ограничены его правилами и общим
таймаутом запроса.

Оба режима ограничивают прямой запрос LLM 60 секундами. Изменение этих
настроек требует перезапуска моста; `SIGHUP` не пересоздаёт клиент LLM.
Один текстовый endpoint `/completions` не поддерживается.

Для [Responses API OpenRouter](https://openrouter.ai/docs/api_reference/responses/overview)
проверена следующая конфигурация:

```json
{
  "llm_api": "responses",
  "llm_base_url": "https://openrouter.ai/api/v1",
  "llm_model": "openrouter/free",
  "llm_max_output_tokens": 4096
}
```

Ключ OpenRouter задаётся через `QUASAR_LLM_API_KEY`. Маршрутизатор
`openrouter/free` выбирает доступную бесплатную модель для каждого запроса;
конкретная модель может меняться и между вызовами инструментов.
Проверены текст, JSON-режим, история диалога, `llm_reasoning_effort: "low"`
и локальные function tools. Hosted-инструменты OpenRouter в этот прогон
не входили. [Результаты проверки](https://github.com/skrashevich/quasar-bridge/blob/183f2335c742ad1000911c6512cba83fcafff9da/docs/validation.md#responses-api-и-openrouter).

<!-- guide:end -->

## Связанные разделы

- [Подписка ChatGPT/Codex](Подписка-ChatGPT)
- [Свой системный промпт](Системные-промпты)
- [Обращения к модели в начале фразы](Обращения-к-модели)
- [Home Assistant: подключение и особенности](Home-Assistant)
- [Диагностика и проверка без колонки](Диагностика)

---

Источник: [docs/guide.md, PR #70, `183f233`](https://github.com/skrashevich/quasar-bridge/blob/183f2335c742ad1000911c6512cba83fcafff9da/docs/guide.md). [Оглавление](Home) · [Проверка переноса](Проверка-переноса).
