---
- summary: |
    Успешный поиск товара по ключевому слову
  requirement: |
    При вводе ключевого слова в поле поиска, должен вывести товар по запросу.
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ 
  test-data: |
    Samsung
  steps:
    - Вводим в строку поиска "Samsung"
  expected-result: |
    Поиск товара завершился успешно

- summary: |
    Успешный просмотр товара и подробной информации о товаре
  requirement: |
    При клике по товару появляется товар и подробное описанием
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    карточка товара Samsung Universe 9
  steps:
    - Кликаем на карточку "Samsung Universe 9"
  expected-result: |
    Просмотр товара с подробным описанием завершился успешно 

- summary: |
    Успешное добавления товара в корзину 
  requirement: |
    При нажатии на кнопку "В корзину" товар должен добавиться в корзину
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    карточка товара Samsung Universe 9
  steps:
    - Нажимаем на кнопку "В корзину"
  expected-result: |
    Товар добавляется в корзину

- summary: |
    Успешный просмотр содержимого корзины
  requirement: |
    При нажатии на кнопку Корзины просматривается её содержимое
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ 
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Корзина"
  expected-result: |
    Просмотр содержимого корзины завершился успешно

- summary: |
    Успешная проверка фильтрации товара
  requirement: |
    При установке фильтрации запрос выдает соответствующие товары
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    категория "mens-watches"
    цена от 40 до 47
  steps:
    - Выбираем категорию "mens-watches"
    - В фильтре "Цена" вводим: 40 70
  expected-result: |
    Успешная фильтрация по цене и по категории товара

- summary: |
    Проверка отображения спиннера при низкой скорости интернета
  requirement: |
    При низкой скорости интернета при загрузке страницы интернет-магазина должен отображаться спиннер
  prerequisites: |
    Открыта страница интернет-магазина https://hexlet-products-store.vercel.app/ 
  test-data: |
    Тестовые данные
    -
  steps:
    - Открываем инструмент разработчика
    - Во вкладке Network выбираем Slow 3G
    - Перезагружаем страницу
  expected-result: |
    Появляется спиннер, который пропадает с полной загрузкой страницы

- summary: |
    Проверка наличия мобильной версии сайта
  requirement: |
    Сайт должен иметь мобильную версию 
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ в браузере Google Chrome
  test-data: |
    Страница https://hexlet-products-store.vercel.app/
  steps:
    - Открываем инструмент разработчика
    - Во вкладке Dimensions выбираем различные устройства
  expected-result: |
    Страница отображаться на экране мобильного устройства, все поля отображаются полностью

- summary: |
    Проверка мультиязычности
  requirement: |
    Сайт должен переключаться на разные языки
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ на русском языке
  test-data: |
    Страница https://hexlet-products-store.vercel.app/
  steps:
    - Нажимаем на кнопку "Language"
    - Выбираем "English"
  expected-result: |
    Информация на сайте становится на английском языке

- summary: |
    Проверка прокрутки страницы
  requirement: |
    Страница должна прокручиваться 
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
    Страница https://hexlet-products-store.vercel.app/
  steps:
    - Нажимаем на кнопку Previous
    - Нажимаем на кнопку Next
  expected-result: |
    Страница прокручивается вперед и назад

- summary: |
    Проверка удобства использования 
  requirement: |
    Страница должна быть удобна для использования
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
    Страница https://hexlet-products-store.vercel.app/
  steps:
    - Нажимаем на кнопку Previous
    - Нажимаем на кнопку Next
  expected-result: |
    Страница прокручивается вперед и назад

- summary: |
    Проверка кроссбраузерности
  requirement: |
    Страница должна корректно отображаться во всех актуальных браузерах
  prerequisites: |
    Установлены браузеры Edge, Mozilla Firefox, Google Chrome 
  test-data: |
    Страница https://hexlet-products-store.vercel.app/
  steps:
    - Открываем браузер Edge
    - Переходим на страницу https://hexlet-products-store.vercel.app/ 
    - Открываем браузер Mozilla Firefox
    - Переходим на страницу https://hexlet-products-store.vercel.app/ 
    - Открываем браузер Google Chrome
    - Переходим на страницу https://hexlet-products-store.vercel.app/ 
  expected-result: |
    Приложение корректно отображается и функционирует во всех браузерах

- summary: |
    Успешное удаление содержимого корзины 
  requirement: |
    Содержимое корзины должно удаляться по одному клику и с подтверждением
  prerequisites: |
    В корзину должны быть добавлены товары
  test-data: |
    Страница https://hexlet-products-store.vercel.app/ 
  steps:
    - Нажимаем на кнопку "Удалить"
  expected-result: |
    Содержимое успешно удалено

- summary: |
    Проверка работы скроллинга
  requirement: |
    Страница должна прокручиваться вниз при использовании скролла
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
    Страница https://hexlet-products-store.vercel.app/ 
  steps:
    - Нажимаем на кнопку скролла и ведём указатель мыши вниз 
  expected-result: |
    Текст перемещается 
