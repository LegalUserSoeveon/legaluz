# LegalUz

**Русский · O‘zbekcha** | Civil Code of Uzbekistan, Articles 101–105

LegalUz helps law students study civil transactions in Russian and Uzbek. Search five article summaries, take a three-question quiz, or work through three fictional cases. Each answer comes with an explanation and the relevant article number.

## Быстрый старт

1. Нажми **Code → Download ZIP** и распакуй архив.
2. Открой `index.html` в браузере. В разделе **Статьи** введи `104`.
3. Прочитай, чем отличаются отлагательное и отменительное условия. Перейди в **Казусы** и попробуй определить, от какого события зависит обязанность поставить товар.

Кнопка **O‘zbekcha** переключает язык без потери ответов. При повторном выборе раздела или обновлении страницы результат сбрасывается.

## Boshlash

1. **Code → Download ZIP** tugmasini bosib, arxivni yuklab ol va uni och.
2. Brauzerda `index.html` faylini och. **O‘zbekcha** tugmasini bos va **Moddalar** bo‘limida `104` raqamini qidir.
3. Shartlarning ikki turini solishtir. **Kazuslar** bo‘limida tovar yetkazib berish majburiyati qaysi hodisaga bog‘liqligini aniqlab ko‘r.

Tilni almashtirganda javoblar saqlanadi. Bo‘limni qayta tanlasang yoki sahifani yangilasang, natija o‘chadi.

## Study guide

| Article | Русский | O‘zbekcha |
| --- | --- | --- |
| 101 | Понятие сделки | Bitim tushunchasi |
| 102 | Виды сделок | Bitim turlari |
| 103 | Обязанности третьих лиц | Boshqa shaxslarning burchlari |
| 104 | Условные сделки | Shartli bitimlar |
| 105 | Форма сделки | Bitim shakli |

The summaries are study aids. Check the current wording in the [Civil Code of Uzbekistan, Part I on LexUZ](https://lex.uz/docs/111181) before relying on a provision.

## Development

The entire app runs locally in [index.html](index.html) with plain HTML, CSS and JavaScript. No installation, account or API key is required. The external LexUZ link requires internet access.

To suggest a correction, open an issue with the article number, the current wording, the proposed change and a source link. For a new exercise, add both language versions to `tasks`. The first two numbers identify the entry in `notes` and the correct answer, both counted from zero.

### Checks before a pull request

- Search for `104` and confirm that exactly one card appears.
- Answer a question, switch languages and check that the selection and explanation remain visible.
- Complete the three cases with choices 2, 1 and 2. The score should be 3/3.
- Repeat the cases with one changed answer and confirm that the score drops to 2/3.
