---
- summary: |
    Успешный поиск товара по ключевому слову
  requirement: |
    При вводе ключевого слова в поле поиска, должен вывести товар.
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
    Samsung
  steps:
    - наводим указатель мыши на строку поиска
    - Вводим "Samsung"
  expected-result: |
    На странице каталога должны быть выведены товары с ключевым словом в названии

- summary: |
    Успешный просмотр товара и подробной информации о товаре
  requirement: |
    При клике по карточке товара должен появится товар и подробное описание
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    карточка товара Samsung Universe 9
  steps:
    - Кликаем на карточку "Samsung Universe 9"
  expected-result: |
    Должен появиться товар с подробным описанием

- summary: |
    Успешная проверка фильтрации товара по категории
  requirement: |
    При установке фильтрации запрос должен выдать соответствующие товары
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    категория "mens-watches"
  steps:
    - Кликаем указателем мыши по полю "Category"
    - Выбираем "mens-watches"
  expected-result: |
    На экране каталога должны появится товары категории "mens-watches" 

- summary: |
    Успешная проверка фильтрации товара по цене
  requirement: |
    При установке фильтрации запрос должен выдать соответствующие товары
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    цена от 1499 до 1749
  steps:
    - В поле "Цена" вводим: от 1499 до 1749
  expected-result: |
    На экране каталога должны появится товары товары стоимостью от 1499 до 1749 $

- summary: |
    Успешное добавления товара в корзину 
  requirement: |
    При нажатии на кнопку "В корзину" товар должен добавляться в корзину
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ с каталогом товаров
  test-data: |
    карточка товара Samsung Universe 9
  steps:
    - Нажимаем на кнопку "В корзину"
  expected-result: |
    Товар должен быть добавлен в корзину

- summary: |
    Успешный просмотр содержимого корзины
  requirement: |
    При нажатии на кнопку Корзины должно просматривается её содержимое
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app и в корзине должны быть товары 
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Корзина"
  expected-result: |
    Содержимое корзины должно просматриваться

- summary: |
    Успешное удаление отдельного товара из корзины 
  requirement: |
    Товар из корзины должен удаляться по одному клику
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/cart и в корзине должны быть товары
  test-data: |
    -
  steps:
    - Выбираем товар
    - Нажимаем на кнопку "Удалить"
  expected-result: |
    Товар должен быть удален из корзины

- summary: |
    Проверка подтверждения при удалении товара из корзины 
  requirement: |
    Удаление товара из корзины должно быть с подтверждением 
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/cart и в корзине должны быть товары
  test-data: |
    - 
  steps:
    - нажимаем на кнопку "Удалить"
  expected-result: |
    Должно выйти окно с подтверждением удаления

- summary: |
    Проверка подтверждения при очистке корзины
  requirement: |
    Очистка корзины должна быть с подтверждением 
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/cart и в корзине должны быть товары
  test-data: |
    - 
  steps:
    - нажимаем на кнопку "Очистить корзину"
  expected-result: |
    Должно выйти окно с подтверждением очистки

- summary: |
    Проверка закрытия окна заказа с помощью кнопки закрытия 
  requirement: |
   Кнопка закрытия должна закрывать окно заказа
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/cart и в корзине должны быть товары
  test-data: |
    - 
  steps:
    - нажимаем на кнопку "Оформить заказ"
    - нажимаем кнопку закрытия окна (крестик в правом верхнем углу)
  expected-result: |
    Окно должно закрыться

- summary: |
    Успешное оформление заказа и оплата заказа
  requirement: |
    Заказ должен быть оформлен после клика по кнопке "Оформить заказ" и оплаты заказа
  prerequisites: |
    открыта страница https://hexlet-products-store.vercel.app/cart и в корзине должны быть товары
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Оформить заказ"
    - Производим ввод данных в форме оплаты
    - Нажимаем "Оплатить заказ"
  expected-result: |
    Должно появится сообщение: "Ваш заказ оплачен! Вам придет сообщение о его готовности!"

- summary: |
    Проверка очистки корзины после оплаты заказа
  requirement: |
    После оплаты заказа содержимое корзины должно очиститься 
  prerequisites: |
    Должна быть произведена оплата заказа и открыта страница https://hexlet-products-store.vercel.app
  test-data: |
    - 
  steps:
    - нажимаем на кнопку "Корзина"
  expected-result: |
    В корзине ничего не должно быть

- summary: |
    Успешный переход из корзины на страницу сайта 
  requirement: |
    Со страницы корзины должен быть переход на основную страницу
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/cart 
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Продолжить покупки"
  expected-result: |
    Должен произойти переход на главную страницу

- summary: |
    Проверка отображения спиннера при низкой скорости интернета
  requirement: |
    При низкой скорости интернета при загрузке страницы должен отображаться спиннер
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ в браузере Google Chrome
  test-data: |
    -
  steps:
    - Открываем инструмент разработчика
    - Во вкладке Network выбираем Slow 3G
    - Перезагружаем страницу
  expected-result: |
    Должен появится спиннер, который пропадает с полной загрузкой страницы
    #аналогичная проверка для остальных популярных браузеров: Edge, Mozilla Firefox

- summary: |
    Проверка наличия мобильной версии сайта
  requirement: |
    Сайт должен иметь мобильную версию 
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ в браузере Google Chrome
  test-data: |
    -
  steps:
    - Открываем инструмент разработчика
    - Во вкладке Dimensions выбираем различные устройства
  expected-result: |
    Страница должна отображаться на экране мобильного устройства корректно, все поля отображаются полностью
    #аналогичная проверка для остальных популярных браузеров: Edge, Mozilla Firefox

- summary: |
    Проверка мультиязычности
  requirement: |
    Сайт должен переключаться на разные языки
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ на русском языке
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Language"
    - Выбираем "English"
  expected-result: |
    Должен произойти переход на английскую версию

- summary: |
    Проверка перехода на следующую и предыдущую страницу
  requirement: |
    Страница должна переходить по клику на следующую или предыдущую
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
    -
  steps:
    - Нажимаем на кнопку Previous
    - Нажимаем на кнопку Next
  expected-result: |
    Страница должна прокручиваться вперед и назад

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
    Приложение должно корректно отображаться и функционировать во всех браузерах

- summary: |
    Проверка работы скроллинга
  requirement: |
    Страница должна прокручиваться вниз при использовании скролла
  prerequisites: |
    Открыта страница https://hexlet-products-store.vercel.app/ 
  test-data: |
   
  steps:
    - Нажимаем на кнопку скролла и ведём указатель мыши вниз 
  expected-result: |
    Каталог с товарами должен перемещаться 