## This is ...

Background name field translator. This use Yandex Translator for translating.

## Start:
Run it in background

    python3 app.py &

## Working description:
This is trying to get objects which have empty `russian_name` field from API every 10 seconds. If it get objects it try to translate `name` field of each object with 1 second interval. Also it translate `description` field and put result in `russian_description` field.

## Environment
`API_KEY` - yandex translator API key<br />
`API_ADDRESS` - url to [API service](https://github.com/CsteerDevops1/wiki-framework/wiki/API)

## Requirements:
`requests=2.23.0`


Author and maintainer: @Raxel55 (Aleksey)