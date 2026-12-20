Скачайте репозиторий и откройте терминал в папке проекта. Нужны CMake и компилятор C++17.

Выполните cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug, затем cmake --build build --config Debug.

Запустите ./build/array_demo на macOS/Linux или .\build\Debug\array_demo.exe на Windows.

Для запуска тестов выполните ctest --test-dir build -C Debug --output-on-failure.
