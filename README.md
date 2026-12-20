# Лабораторная №2 — динамический массив

Шаблонный `Array<T>` с выделением памяти через `malloc/free`, placement new,
вставкой, удалением, глубоким копированием, перемещением и итераторами.
Ёмкость удваивается; удаление не уменьшает буфер.

## Требования

CMake 3.15+, Git и компилятор C++17: GCC, Clang/AppleClang или MSVC.
На Windows установите Visual Studio с компонентом «Разработка классических
приложений на C++». Для первой сборки тестов требуется интернет:
CMake автоматически скачивает Google Test 1.14.0.

## Скачать, собрать и проверить

```sh
git clone https://github.com/EJExe/Laboratornaya-2.git
cd Laboratornaya-2
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug --parallel
ctest --test-dir build -C Debug --output-on-failure
```

Запуск на macOS/Linux:

```sh
./build/array_demo
```

Запуск на Windows (Visual Studio):

```powershell
.\build\Debug\array_demo.exe
```

Для Release замените Debug на Release в командах и используйте отдельную
папку `build-release`. На Windows при необходимости включите UTF-8 в терминале
(`chcp 65001`), чтобы читать русские заголовки.

## Ожидаемый результат

Демонстрация выводит исходные числа 1–10, затем числа 2, 4, …, 20
после умножения каждого элемента на два. Это пример использования Array,
а не сортировка. Все числа выводятся по одному на строку.

## Без тестов и загрузки зависимостей

```sh
cmake -S . -B build-demo -DBUILD_TESTING=OFF
cmake --build build-demo --config Debug
```

## Xcode

```sh
cmake -S . -B build-xcode -G Xcode
open build-xcode/Lab2Array.xcodeproj
```

Выберите схему `array_demo` и My Mac, затем Run. Тесты доступны как
`array_tests`; их также можно запускать командой CTest выше.

## Файлы

- `Array.h` — реализация контейнера.
- `main.cpp` — демонстрация.
- `tests.cpp` — Google Test, включая строки при росте буфера.
- `CMakeLists.txt` — переносимая сборка.
- `.github/workflows/build.yml` — Debug/Release-проверки на Linux, macOS и Windows.

Индексы проверяются assert в Debug. Итераторы предназначены для обхода
одного контейнера; изменение структуры массива во время обхода не поддерживается.
