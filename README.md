Ядро командной оболочки. Функционируя в среде UNIX подобные системы. Представлена lowlevel архитектура и механизмы работы интерактивного терминала, обеспечивая выполнение user команд

<img width="700" height="550" alt="demo" src="shell-demo.png" />

# поддерживается
Команды:
   `cd`, `pwd`, `export`, `unset`, `echo`, `exit`
   `alias`, `history`, `type`, `which`
   `kill`, `jobs`, `fg`, `bg`
   `true`, `false`
   
Внешние команды через `fork/exec` + поиск по `PATH`
 Операторы:
   `;`, `&`, `&&`, `||`, `|`
   
 Перенаправления:
  `>`, `>>`, `<`, `2>`, `2>>`, `2>&1`, `&>`, `>&`, `<<` (heredoc)
  
 Подстановки:
   переменные: `$VAR`, `${VAR}`, `$?`, `$$`, `$!`
   command substitution: `$(...)` и обратные кавычки `` `...` ``
   
 Кавычки и экранирование
 Globbing:
   `*`, `?`, `[]`
   
 Job control:
   фоновые задачи (`&`), `jobs`, `fg`, `bg`
   
 Сигналы:
   `Ctrl+C`, `Ctrl+Z`, `Ctrl+D`
   
 История команд:
   в режиме `USE_READLINE`: стрелки, `Ctrl+R`, Tab completion
   без `USE_READLINE`: история хранится и доступна через builtin `history`
 Однострочные и многострочные команды

# примеры
```bash
ls | grep ".c"

echo hello > out.txt
cat < out.txt

sleep 30 &
jobs
fg %1

cat << EOF
line 1
line 2
EOF
```

PS это учебно-практический shell. Он покрывает большой набор возможностей, но не является 100% клоном `bash/zsh` по всем POSIX-деталям
