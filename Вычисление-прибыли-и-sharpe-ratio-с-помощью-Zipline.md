# Отчет по работе с Zipline

***

## Задачи

1) Запуск примитивного алгоритма на искусственных данных

2) Вычисления прибыли и sharpe ratio

## Исполнение

1) Для запуска использовался **utility.py** на тестовых данных **minute1.csv**, **minute2.csv**, **minute3.csv** с использованием стандартного алгоритма из **user_defined.py**.

Чтобы использовать **utility.py**, необходимо установить версию **zipline 0.9.0**.

2) Для подсчета _прибыли_ использовалась библиотека **pyfolio** от Quantopian.
```
    performance = algo.run(test_panel)
    rets = pyfolio.utils.extract_rets_pos_txn_from_zipline(performance)
    returns = rets[0] 
```
Для вычисления _sharpe ratio_ использовалась библиотека **empyrical** от Quantopian.
```
    empyrical.sharpe_ratio(returns=returns, annualization=1)
```

Параметр annualization всегда должен быть единицей. 

Обе библиотеки можно установить через pip install. Также какая-то из этих библиотек переустанавливает **pandas** на более новую версию, однако для использования **zipline 0.9.0** необходима версия **pandas 0.17.1**.