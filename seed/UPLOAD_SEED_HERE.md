# Загрузка исходного пакета

Загрузите в эту папку один бинарный файл:

`BitvaMagov_GitHub_Seed_0.3.61.zip`

Используйте GitHub Web UI: откройте папку `seed/`, выберите **Add file → Upload files**, перетащите ZIP и нажмите **Commit changes** в ветку `main`.

После коммита сработает workflow **Build and publish Bitva Magov**. Он соберёт Core, соберёт автономный Windows x64 updater и создаст GitHub Release только в случае успешной сборки.

Не распаковывайте seed ZIP перед загрузкой. Загружается именно один ZIP-файл целиком.
