# SortAlgorithms

Лабораторная работа по сортировке массивов на C. Программа сравнивает время работы семи сортировок.

- Пузырьковая (AxeSort), вставками (InsertionSort) и выбором (SelectionSort)
- Слиянием (MergeSort), кучей (HeapSort) и быстрая (QuickSort)
- Подсчётом (CountingSort)

Реализации и замер времени находятся в [main.c](main.c), а тестовые массивы заданы в [sort_test_arrays.h](sort_test_arrays.h).

## Запуск

На Windows с установленным GCC (MinGW-w64) из папки проекта в PowerShell:

~~~powershell
gcc -O2 main.c -o sort_algorithms.exe
.\sort_algorithms.exe
~~~

В консоли выводятся название сортировки, размер массива и время в миллисекундах.
