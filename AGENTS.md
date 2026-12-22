# AGENTS.md — Сайт вантажиться 9 секунд — прискорити

Завдання DevGuide: https://devguide.com.ua/practice/wordpress-image-weight-fix · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- weight: Вага всіх ресурсів головної менша 2 МБ.
- lazy: Зображення нижче першого екрана завантажуються відкладено.
- dimensions: У кожного img вказані розміри; макет не стрибає.
- hero: Hero завантажується пріоритетно, не відкладено.
- measurement: Заміри до/після зроблені в однакових умовах, якість перевірена.

Паспорт: `task.slug` = `wordpress-image-weight-fix`, `task.version` = `1.0.0`.
