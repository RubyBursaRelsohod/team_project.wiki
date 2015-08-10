В нашем `Gemfile` в группе `:development, :test` находятся следующие гемы:

  ``gem 'better_errors'``     <------- Более читабельное отображение ошибок

  ``gem 'binding_of_caller'`` <------- Более читабельное отображение ошибок

  ``gem 'rails-erd'``         <------- Генерация pdf-диаграммы базы данных

  ``gem 'guard'``                          <-------↴↴↴↴

  ``gem 'guard-livereload'``  <----------- Более удобная прогонка тестов

  ``gem 'guard-rspec'``                    <-------↑↑↑↑

  ``gem 'rspec-rails'``       <------- rspec для rails

  ``gem 'capybara'``          <------- гем для тестирования поведения пользователя ([пример](https://gist.github.com/yakovenkodenis/4ae4a0db2e18e382d2c2)) 

  ``gem 'factory_girl_rails'``<------- удобная генерация моделей ([пример](https://gist.github.com/yakovenkodenis/043ba3a18b782b4c8c91))

  ``gem 'database_cleaner'`` <------- очищает тестовую базу данных

  ``gem 'shoulda-matchers'`` <------- удобные метчеры ([пример спека для модели](https://gist.github.com/yakovenkodenis/899785c2c269787e59dd))

  ``gem 'letter_opener'``    <------- гем для тестировки отправки email'ов

  ``gem 'email_spec'``       <------- гем для тестировки отправки email'ов

  ``gem 'web-console', '~> 2.0'``

  ``gem 'byebug'``

  ``gem 'pry'``

  ``gem 'spring'``


***

Структура каталогов в папке spec:

1. Папка `factories` - фабрики гема `FactoryGirl`

2. Папка `features` - интеграционные тесты (поведение пользователя). Именование файлов: `whatever_feature.rb`

3. Папка `models` - тестирование моделей на ассоциации и валидации.

4. Папка `support` - Содержит файлы с методами, которые повторяются в тестах либо которые просто мешают оформлению спеков (макросы).

 