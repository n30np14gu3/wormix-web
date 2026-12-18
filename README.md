# wormix-web

## Project setup

Проверено на Node.js 24. Для транзитивного `@achrinza/node-ipc` закреплена версия 9.2.10 с поддержкой Node 24/25, без игнорирования `engines`. Browserslist включает Chrome 75 и новее.

```
yarn install
```

### Compiles and hot-reloads for development
```
yarn serve
```

### Compiles and minifies for production
```
yarn build
```

### Lints and fixes files
```
yarn lint
```

## Default .env fle
```dotenv
VUE_APP_API_BASE="http://127.0.0.1:8000/api/"
VUE_GAME_URL="http://127.0.0.1:3137/preloader.html"
```
