# Obsidian Second Brain

Agent Skills workflow for retrieving project context, recording decisions and maintaining an index of installed skills in a local Obsidian vault.

## Установка в Codex

Нужны Git, Codex и локальная папка хранилища. Выполните в PowerShell:

    git clone https://github.com/worodor94-coder/obsidian-second-brain.git
    $codexSkills = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME skills } else { Join-Path $env:USERPROFILE .codex/skills }
    New-Item -ItemType Directory -Path $codexSkills -Force | Out-Null
    Copy-Item -Recurse ./obsidian-second-brain/obsidian-second-brain $codexSkills

Укажите путь к хранилищу, главной заметке и индексу скиллов в глобальном AGENTS.md. Запустите новый чат и попросите Codex открыть главную заметку Obsidian.

## Установка в Claude

Нужны Git, Claude Code и доступ к локальной папке хранилища. После клонирования из примера выше выполните в PowerShell:

    $claudeSkills = Join-Path $env:USERPROFILE .claude/skills
    New-Item -ItemType Directory -Path $claudeSkills -Force | Out-Null
    Copy-Item -Recurse ./obsidian-second-brain/obsidian-second-brain $claudeSkills

Укажите путь к хранилищу, главной заметке и индексу скиллов в ~/.claude/CLAUDE.md. Запустите новую сессию Claude Code и вызовите /obsidian-second-brain.

Для поиска и переименования через Obsidian включите [штатный CLI](https://obsidian.md/help/cli) в настройках приложения. Для доступа по MCP можно подключить локальный файловый сервер с доступом к папке хранилища. Скилл также работает с Markdown-файлами напрямую.
