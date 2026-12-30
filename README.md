# tg-day-form

Static single-page form used as a Telegram Mini App (opened from a keyboard button).
It has no backend and stores nothing: the page reads its initial values from the `?s=`
query parameter and returns the result to the bot with `Telegram.WebApp.sendData`.
