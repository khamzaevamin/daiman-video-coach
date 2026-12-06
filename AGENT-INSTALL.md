# Комплект для Codex и Claude Code

Открой терминал в папке видеопроекта и вставь эту строку. Нужны Node.js с npm, Git и интернет. Команда устанавливает коуча и официальные скиллы в текущий проект для обоих приложений.

```sh
npx --yes skills add khamzaevamin/daiman-video-coach --skill daiman-video-coach -a codex claude-code -y && npx --yes skills add higgsfield-ai/skills --skill higgsfield-generate higgsfield-faceless-video -a codex claude-code -y && npx --yes skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli hyperframes-registry media-use -a codex claude-code -y
```

Открой этот проект в Codex или Claude Code и начни новый чат: **«DAIMAN Video Coach, начнём»**. Коуч сам выбирает инструмент под задачу. Для генерации он обращается к [официальным скиллам Higgsfield](https://github.com/higgsfield-ai/skills), для монтажа и экспорта — к [HyperFrames от HeyGen](https://github.com/heygen-com/hyperframes). При первом использовании инструмент может предложить установить свой движок или войти в аккаунт. Расходы на генерацию зависят от выбранного сервиса.
