[Back](https://github.com/3ndetz/NeuroDeva.wiki/blob/1df6cb7895f7f3011ec1d01c5a51150bdaa7e96d/Home.md)

ru version from main old readme

<details><summary>ML stack:</summary>

- NLP
  - Speech
    - TTS
    - STT
  - generative: T5 LLM
    - dialog system
  - classification: BERT (modified, multiple)
    - toxic detection
    - phrase type classification
- CV (MC captcha resolver)
  - keras-ocr
  - onnx
</details>

## ФИЧИ

```
Это что-то вроде списка технологий, фич и содержания одновременно =)
```

<details><summary>Структура структуры 📘</summary>

Формат: Название - ([ссылки](#ФИЧИ)) - _связанные файлы в репозитории, путь_

Ссылки:
- ([хабр](https://habr.com/ru/articles/812387/)): соответствующий раздел статьи на Хабре для подробностей по разработке (для удобства в ней также есть своя [навигация](https://habr.com/ru/articles/812387/#Portal)). 
- (репо): ссылка на другой репозиторий в GitHub
</details>

[Проскочить раздел](#инструкция-по-установке-и-запуску)

---

- Бот для автоматической игры - ([хабр](https://habr.com/ru/articles/812387/#CodeDisclaimer)) - _([репо](https://github.com/3ndetz/autoclef))_ + _HyperAI_BRIDGE.py_
   - Java-часть: ([репо](https://github.com/3ndetz/autoclef)) ([хабр](https://habr.com/ru/articles/812387/#CodeDisclaimer))
   - HyperAI_Bridge: сетевой мост между главным Python-скриптом и Java-ботом
   - Собственный ИИ для распознавания MC-капчи ([репо](https://github.com/3ndetz/MapResolverMC)) ([хабр](https://habr.com/ru/articles/812387/#MCMapCaptchaSolver)) ([потыкать на HF space](https://huggingface.co/spaces/3ndetz/mc_map_resolver))
   - <details><summary>Гифка: сбор ресурсов с побеждённого игрока</summary>
         <img src="https://habrastorage.org/getpro/habr/upload_files/f83/1ff/61c/f831ff61cf2cdd8d5b68b10e8dd9a8a5.gif" height="250"/>
      </details>
- Виртуальный аватар: VTube Studio - _HyperAI_VTube_
   - Live 2D: LiveroiD (автор разрешает использование для проведения трансляций)
   - Связь аватара с игрой и речью: эмоции, взгляд - ([хабр](https://habr.com/ru/articles/812387/#MineEyeBridge)) - _HyperAI.py + HyperAI_BRIDGE.py_
   - <details><summary>Гифка: аватар поворачивает взгляд в сторону цели игрового бота</summary>
         <img src=".github/Глаза2.gif" height="250"/>
      </details>
- Синтез речи - ([хабр](https://habr.com/ru/articles/812387/#AnotherCode)) - _HyperAI.py/TTS_PROCESS_
   - Silero TTS ([silero-models](https://github.com/snakers4/silero-models))
   - Realtime субтитры в OBS через веб-приложение на Flask ([хабр](https://habr.com/ru/articles/812387/#AnotherCode))
   - "Проброс" звука в OBS через virtual audio cable ([хабр](https://habr.com/ru/articles/812387/#AnotherCode))
- Наложение динамических элементов в OBS 
   - Элементы передаются и обновляются в OBS через веб-приложение на Flask ([хабр](https://habr.com/ru/articles/812387/#AnotherCode))
   - Элементы: индикатор настроения и псевдосинхронизированные субтитры ([хабр](https://habr.com/ru/articles/812387/#AnotherCode))
- Диалоговая система - ([хабр](https://habr.com/ru/articles/812387/#ChatSystem)) - _HyperAI_Models/LLM_
   - RAG-like подход ([хабр со всеми схемами](https://habr.com/ru/articles/812387/#ДиалоговаяСхема))
   - шаблоны промптов можно перезагружать прямо во время выполнения (они перезагружаются каждый раз при генерации текста, это сделано для непрерывного тестирования и разработки)
   - <details><summary>Пикча схемы сборщика промпта (абстрактно)</summary>
         <img src="https://habrastorage.org/getpro/habr/upload_files/18b/a93/94f/18ba9394f9b6cfc7b67c9bd74f44ec93.jpg" height="500"/>
      </details>
   - <details><summary>Хранение постоянных данных с помощью sqlite</summary>
         <img src="https://habrastorage.org/getpro/habr/upload_files/304/fe2/401/304fe240195c033080477044fbe1d310.png" height="400"/>
      </details>  
     
     _HyperAI.py + HyperAI_Database.py_
   - LLM - FredT5 (на Docker) ([Почему он? Ответ на хабр!](https://habr.com/ru/articles/812387/#GptCry))
   - Фильтры ИИ: токсичность, запретные темы ([хабр](https://habr.com/ru/articles/812387/#ФильтрацияДемо)) - _HyperAI_Models/Filters_
   - Обычный list-like фильтр на самые "опасные" слова - _HyperAI_Models/Filters_
- Распознавание речи - ([хабр](https://habr.com/ru/articles/812387/#AnotherCode)) - _HyperAI_Models/STT/docker_to_send_
   - Docker-based. Удобная mount-система, весь не-контейнерный код (и модель) подгружается через диск, поэтому редачьте файлы как хотите прямо в основной репе, в докер лезть не надо)
   - Модель: Nvidia fastconformer hybrid large ([HF](https://huggingface.co/nvidia/stt_ru_fastconformer_hybrid_large_pc))
- Подключение к социальным сетям - чтение чата и публикация ответов ([хабр](https://habr.com/ru/articles/812387/#AnotherCode))
   - youtube-data-api
   - twitch-api
   - trovo-api
   - discord-bot-api ([pycord](https://pycord.dev/))
- Связующая система - _HyperAI.py/..._
  - Система выбора релевантного вопроса - _.../ChooseQuestion_
    - здесь сходятся все полученные сообщения и в приоритет ответа выбирается наиболее релевантный и наименее "агрессивный" вопрос
  - Система синхронизации между процессами
    - (multiprocessing.namespace)
  - Система автоматического принятия решений - _.../CentralDecisionMaker/..._
    - объявления - доклад "статуса", интересные (или не очень) факты, приветствия зрителей - _.../BroadcastProcesser_
    - реакция на внутриигровые события (убийство/смерть) - _.../EventProcesser_
    - реакция на пожертвования DonationAlerts - _.../DonateProcesser_
    - ответы в чате _.../CentralChatProcesser_
  - Оболочка диалоговой системы -  _.../FredT5Chatbot_
  - Панель управления
    - Консольное приложение для отладки конкретных функций
    - PySimpleGui-окно с доступом к основным функциям