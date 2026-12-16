# Клініка Руденко — лендинг «Онлайн-консультація хірурга-ортопеда»

Статична сторінка (HTML/CSS, без збірки), мобільна + десктоп. Анімації — [AOS](https://github.com/michalsnik/aos).
Шапка й футер повторюють https://ortho-rudenko.com.ua (пізніше сторінка переїде в Joomla).

## Локально
```
make dev        # http://localhost:8000
```

## GitHub Pages
Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.

## Що підставити
- `action` форми (`#order`) — поля названі як у Fox Contact (`fox_form[m133][...]`); у Joomla замінити модулем Fox Contact.
- Відгуки — зараз зразки з макету, замінити на реальні.
- Посилання Viber / Telegram під формою (зараз на номер +380678678727).
