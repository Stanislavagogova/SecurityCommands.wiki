### Команда 4: ssh

```markdown
# Команда 4: ssh

## Описание
`ssh` (Secure Shell) е протокол за сигурна комуникация, използван за отдалечено управление на устройства и прехвърляне на файлове.

## Примери за използване
```sh
# Връзка към отдалечен сървър
ssh user@hostname

# Изпълнение на команда на отдалечен сървър
ssh user@hostname 'ls -l'

# Прехвърляне на файл към отдалечен сървър
scp file.txt user@hostname:/path/to/destination

# Прехвърляне на файл от отдалечен сървър
scp user@hostname:/path/to/file.txt /local/destination