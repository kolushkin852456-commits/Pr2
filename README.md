# Инструкция по работе с Git

Практическая работа по дисциплине "Тестирование и отладка ПО"
Тема: Закрепление навыков работы с Git

## Оглавление

1. Регистрация учетной записи в GitHub
2. Установка Git
3. Работа с локальным Git
4. Работа с удаленным Git и форками
## Работа с локальным Git

### 1. Инициализация репозитория
    git init

Пример:
```bush
mkdir MyProject
cd MyProject
git init
```

### 2. Проверка статуса
    git status

Пример:
```bush
 git status
 On branch main
 Your branch is up to date with 'origin/main'.

 nothing to commit, working tree clean
```

### 3. Добавление файлов в индекс
    git add <файл>
    git add .

Пример:
```
git add README.md
git add.
```
### 4. Создание коммита
    git commit -m "Описание изменений"

Пример:
```bush
    git commit -m "Добавить README"
```
### 5. Просмотр истории
    git log
    git log --oneline

Пример:
```bush
   git log --oneline
   # 460e790 (HEAD -> main, origin/main) Добавить полный текст инструкции с локальным и удаленным Git
   a4cc9fc Добавить базовую структуру документа и описание регистрации в GitHub


```
### 6. Отмена изменений
    git restore <файл>
    git reset --soft HEAD~1

Пример:
```bush
    git restore README.md
    git reset --soft HEAD~1
```

### 7. Работа с ветками
    git branch
    git branch <имя>
    git checkout <имя>
    git checkout -b <имя>

Пример:
```bash
    git branch feature/login
    git checkout feature/login
    git checkout -b feature/profile
```
### 8. Слияние веток
    git merge <ветка>

Пример:
```bush
    git checkout main
    git merge feature/login
```

## Работа с удаленным Git и форками

### 1. Добавление remote
    git remote add origin https://github.com/username/repo.git

Пример:
```bush
    git remote add origin https://github.com/Sergey/Pr2.git
    git remote -v
```
### 2. Отправка изменений
    git push origin <ветка>
    git push -u origin main

Пример:
```bush
    git push -u origin main
    git push origin feature/login
```

### 3. Получение изменений
    git fetch origin
    git pull origin <ветка>

Пример:
```bush
    git fetch origin
    git pull origin main
```

### 4. Клонирование репозитория
    git clone <url>
    git clone <url> <папка>

Пример:
    git clone https://github.com/Sergey/Pr2.git
    git clone https://github.com/Sergey/Pr2.git MyFolder

### 5. Удаление удаленной ветки
    git push origin --delete <ветка>

Пример:
    git push origin --delete feature/old-feature

## Работа с форками (Fork)

Форк — это копия чужого репозитория в вашем аккаунте GitHub.

### Шаг 1. Создание форка
1. Перейдите на страницу репозитория на GitHub
2. Нажмите кнопку Fork в правом верхнем углу
3. Выберите свой аккаунт

### Шаг 2. Клонирование форка
    git clone https://github.com/ВАШ_АККАУНТ/имя-репозитория.git
    cd имя-репозитория

Пример:
```bush
    git clone https://github.com/Sergey/NoteApp.git
    cd NoteApp
```

### Шаг 3. Добавление upstream
    git remote add upstream https://github.com/ОРИГИНАЛ/имя.git
    git remote -v
    

Пример:
```bush
    git remote add upstream https://github.com/vpboldyreva/NoteApp.git
    git remote -v
```

### Шаг 4. Синхронизация с оригиналом
    git fetch upstream
    git merge upstream/main

Пример:
```bush
    git fetch upstream
    git checkout main
    git merge upstream/main
    git push origin main
```

### Шаг 5. Создание Pull Request
1. Внесите изменения в свой форк
2. Запушьте: git push origin feature-branch
3. На GitHub нажмите Compare & pull request
4. Опишите изменения и нажмите Create pull request

## Работа с форком
```bush
    # 1. Клонировать форк
    git clone https://github.com/ваш_аккаунт/repo.git
    cd repo

    # 2. Добавить upstream
    git remote add upstream https://github.com/оригинал/repo.git

    # 3. Создать ветку для изменений
    git checkout -b feature/my-feature

    # 4. Внести изменения и закоммитить
    git add .
    git commit -m "Добавить новую функцию"

    # 5. Отправить в свой форк
    git push origin feature/my-feature

    # 6. Создать Pull Request на GitHub

    # 7. После принятия PR — синхронизировать форк
    git fetch upstream
    git checkout main
    git merge upstream/main
    git push origin main
```
