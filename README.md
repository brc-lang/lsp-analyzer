# BreadCrumbs Language Extension

Расширение VS Code для языка программирования **BreadCrumbs** (.brc) с полной поддержкой подсветки синтаксиса.

## Возможности

### Подсветка синтаксиса

Расширение поддерживает полную подсветку синтаксиса для языка BreadCrumbs, включая:

- **Ключевые слова**: `func`, `if`, `else`, `while`, `for`, `match`, `case`, `struct`, `enum`, `trait`, `async`, `await`
- **Модификаторы**: `var`, `const`, `let`, `pub`, `priv`, `static`, `mut`, `ref`
- **Типы данных**: `int`, `i8-i64`, `uint`, `u8-u64`, `float`, `f32`, `f64`, `str`, `bool`, `char`, `void`, `any`
- **Коллекции**: `Array`, `List`, `Map`, `Set`, `Dict`, `Vec`, `Tuple`, `Option`, `Result`
- **Операторы**: арифметические, логические, битовые, сравнения, присваивания, range (`..`)
- **Литералы**: 
  - Числа (decimal, hex, binary, octal) с суффиксами типов
  - Строки (двойные кавычки, одинарные кавычки, raw strings `r"..."`)
  - Символы
  - Boolean (`true`, `false`)
  - Константы (`null`, `nil`, `None`, `self`, `Self`, `super`)

### Поддерживаемые конструкции

- Объявления функций с дженериками: `func name<T>(param: Type) -> ReturnType`
- Структуры: `struct MyStruct<T> { ... }`
- Enum'ы: `enum Option<T> { Some(T), None }`
- Trait'ы: `trait Display { ... }`
- Lambda выражения: `|x, y| x + y`
- Декораторы: `@decorator`
- Строковая интерполяция: `"Hello {name}"`
- Комментарии: `#` однострочные и `#[ ... ]#` многострочные

### Языковые возможности

- **Автоматическое закрытие скобок**: `()`, `[]`, `{}`, `<>`, `""`, `''`, `||`
- **Умная индентация**: автоматическое выравнивание кода
- **Сворачивание блоков**: fold/unfold для блоков кода
- **Комментирование**: быстрое комментирование через `Ctrl+/`

## Использование

1. Установите расширение
2. Создайте файл с расширением `.brc`
3. Начните писать код на BreadCrumbs

### Пример кода

```brc
# Объявление структуры
struct Point {
    x: float,
    y: float
}

# Функция с дженериками
func distance<T>(p1: Point, p2: Point) -> float {
    const dx = p2.x - p1.x
    const dy = p2.y - p1.y
    return (dx * dx + dy * dy).sqrt()
}

# Async функция
async func fetch_data(url: str) -> Result<str> {
    try {
        const response = await http.get(url)
        return Ok(response.body)
    } catch (error) {
        return Err(error.message)
    }
}

# Lambda и match
const numbers = [1, 2, 3, 4, 5]
const doubled = numbers.map(|x| x * 2)

match doubled[0] {
    case 0 => print("zero"),
    case n if n > 0 => print("positive"),
    default => print("negative")
}
```

## Создание линтера

Для создания полноценного линтера для языка BreadCrumbs, смотрите подробное руководство в файле [LINTER_GUIDE.md](./LINTER_GUIDE.md).

Краткий обзор этапов:
1. Создание лексера для токенизации
2. Разработка парсера для построения AST
3. Реализация правил анализа
4. Интеграция с VS Code Diagnostics API

## Установка из исходников

```bash
# Клонировать репозиторий
git clone <repository-url>
cd bread-crumbs

# Установить зависимости (если есть)
npm install

# Скомпилировать (если используется TypeScript)
npm run compile

# Упаковать расширение
npx vsce package

# Установить .vsix файл в VS Code
code --install-extension bread-crumbs-0.0.1.vsix
```

## Разработка

### Структура проекта

```
bread-crumbs/
├── syntaxes/
│   └── .tmLanguage.json          # TextMate грамматика
├── language-configuration.json    # Конфигурация языка
├── package.json                   # Метаданные расширения
├── README.md                      # Документация
├── LINTER_GUIDE.md               # Руководство по созданию линтера
└── CHANGELOG.md                   # История изменений
```

### Тестирование

1. Откройте проект в VS Code
2. Нажмите `F5` для запуска Extension Development Host
3. Создайте тестовый `.brc` файл
4. Проверьте подсветку синтаксиса

## Улучшения грамматики

Версия 0.0.1 включает:

- ✅ Рефакторинг TextMate грамматики
- ✅ Поддержка одинарных кавычек для строк
- ✅ Raw strings (`r"..."`, `r#"..."#`)
- ✅ Символьные литералы
- ✅ Декораторы (`@decorator`)
- ✅ Lambda выражения (`|x| x + 1`)
- ✅ Generics в объявлениях (`<T>`)
- ✅ Async/await ключевые слова
- ✅ Расширенные операторы (range, bitwise)
- ✅ Числовые суффиксы (`42i32`, `3.14f64`)
- ✅ Вложенные многострочные комментарии
- ✅ Улучшенная категоризация ключевых слов

## Известные проблемы

Пока нет известных проблем. Если вы нашли баг, создайте issue в репозитории.

## История версий

### 0.0.1

- Начальная версия
- Базовая подсветка синтаксиса
- Поддержка всех основных конструкций языка

## Благодарности

Создано с использованием:
- [VS Code Extension API](https://code.visualstudio.com/api)
- [TextMate Grammar](https://macromates.com/manual/en/language_grammars)

## Лицензия

MIT

---

**Приятного программирования на BreadCrumbs!** 🍞
