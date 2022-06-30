# Интеграция slides-checker

Домен: http://slides-checker.moevm.info

## Авторизация
- URL: `domen/lti`
- Авторизация в SC из других систем происходит с помощью LTI-протокола (пример авторизации был выслан в письме)
- Для знакомства с веб-интерфейсом участники могут воспользоваться cookie-ами (cookie сообщены в письме)
   - Также тестовые куки можно использовать для тестирования API до разработки методов авторизации на стороне бота
   - Инструкция в конце документа

## Загрузка файла
URL: `domen/tasks`
- POST-запрос должен содержать файл (название - `presentation`, _в дальнейшем будет изменено_), а также cookie `session` полученный после авторизации
   - Формат ответа на запрос представлен ниже
      - `task_id` - идентификатор задачи в очереди, которая выполняет обработку присланного файла
```json
{
    "task_id": "9f43ae84-bf71-4214-a388-b0a8712e65d7"
}
```

## Получение статуса проверки
URL: `domen/tasks/<task_id>`
- GET-запрос с указанием необходимого task_id
   - Формат ответа на запрос представлен ниже
```json
{
    "task_id": "9f43ae84-bf71-4214-a388-b0a8712e65d7",
    "task_result": "<json_with_full_check_info>",
    "task_status": "SUCCESS"
}
```

## Тестовая авторизация
### При отправке в коде
Существующие requests-методы позволяют указывать cookies
```python3
import requests
cookies = {'session': '17ab96bd8ffbe8ca58a78657a918558'}
r = requests.post('http://slides-checker.moevm.info/tasks', cookies=cookies)
```
### В браузере
- Как ввести cookie в браузере (используйте режим инкогнито)
    - Перейдите на http://slides-checker.moevm.info/ (вас перекинет на http://slides-checker.moevm.info/login)
    - Открыть консоль разработчика (клавиша F12) и перейти в раздел `Application`
![image](https://user-images.githubusercontent.com/21632402/176729102-148acbb7-6518-40d5-a9d8-8ada7b266762.png)
    - Найти вкладку `Cookies` и ввести присланный cookie под именем `session`
![image](https://user-images.githubusercontent.com/21632402/176729116-530e5324-f25d-478e-aa93-abc87027a243.png)
    - Перейдите на страницу http://slides-checker.moevm.info/

