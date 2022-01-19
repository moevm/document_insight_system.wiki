Пример конфига [поле custom parameters]: http://e.moevm.info/mod/lti/view.php?id=1496
```slides_number=bsc
slides_number=bsc
detect_additional=True
slides_enum=False
slides_headers=True
goals_slide=True
probe_slide=True
actual_slide=True
conclusion_slide=True
conclusion_actual=70
conclusion_along=True
slide_every_task=50
```
* slides_number:(str, list, bool) - количество основных слайдов. 'bsc' - [10,12]; 'msc' - [13,15]; любой []
* detect_additional:(bool) - slides_number по слайду "Запасные слайды"
* slides_enum:(bool) - нумерация слайдов
* goals_slide, probe_slide,conclusion_slide:(bool) - существование слайда "Задачи", "Аппробация", "Заключение"
* actual_slide:(bool) - поиск "актуальность" в презентации
* conclusion_actual:(int, bool) - соответствие заключения задачам
* conclusion_along:(bool) - наличие направлений дальнейшего развития
* slide_every_task:(int, bool) - для каждой задачи из соответствующего слайда существует слайд с подобным названием

В случае ошибки в типах значений критериев они установятся в дефолтные

