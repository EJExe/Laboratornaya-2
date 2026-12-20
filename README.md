Скачайте репозиторий и откройте терминал в папке проекта. Нужны CMake и компилятор C++17.

Выполните cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug, затем cmake --build build --config Debug.

Запустите ./build/array_demo на macOS/Linux или .\build\Debug\array_demo.exe на Windows.

Для запуска тестов выполните ctest --test-dir build -C Debug --output-on-failure.

На Windows установите Git, CMake и Visual Studio 2022 с компонентом «Разработка классических приложений на C++». Для первой сборки тестов нужен интернет.

Откройте PowerShell и последовательно выполните команды:

git clone https://github.com/EJExe/Laboratornaya-2.git

cd Laboratornaya-2

cmake -S . -B build -G "Visual Studio 17 2022" -A x64

cmake --build build --config Debug

.\build\Debug\array_demo.exe

Для проверки тестов выполните ctest --test-dir build -C Debug --output-on-failure.
