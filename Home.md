# [Следующий проект](https://github.com/SammyVimes/san_francisco_crimes)

##Конкурс от Билайн по BigData

[Условия конкурса](http://special.habrahabr.ru/beeline/)

##Цель
Попасть в топ25 рейтинга **выполнена**

Используются: python-библиотеки для машинного обучения: scikit, numpy, xgboost, sklearn, а так же MS Azure Machine Learning.

##Требования к установленному ПО

**0. Операционная система Windows/Linux**

**1. Python > 3**

Установка с сайта [python](python.org).
Для Windows рекомендуется использовать [Anaconda for windows](https://www.continuum.io/downloads#_windows), так как для неё в репозитариях имеются бинарники numpy и scipy.

**2. numpy**

Установка из [репозитария](https://github.com/numpy/numpy). 
Linux: `pip install numpy`.

Windows: установка с помощью одного из инсталляторов для windows либо с использованием
anaconda for windows.

**3. pandas**

Установка с помощью pip:
`pip install pandas`

**6. xgboost**

Установка из [репозитария](https://github.com/dmlc/xgboost/tree/master/windows),
для сборки необходима Microsoft Visual Studio. Необходимо открыть проект,  выбрать 64-битный релиз и пересобрать.
Затем в /python-package нужно выполнить скрипт setup.py с параметром install (`python3 setup.py install`)

**7. scipy**

Установка из [репозитария](https://github.com/scipy/scipy).
Для установки необходим компилятор mingw, подробные инструкции в [INSTALL.txt](https://github.com/scipy/scipy/blob/master/INSTALL.rst.txt#windows)

##Демо:

Запустить netcover.py