Активации виртуального окружения.


1. делаем symlink директории  
```
ln -s /opt/provision_baremetal/env-python3/ venv
```
2. добавляем в конце файла .bashrc  скрипт
```
https://stackoverflow.com/questions/45216663/how-to-automatically-activate-virtualenvs-when-cding-into-a-directory
```

```
nano /root/.bashrc

function cd() {
  builtin cd $1

  if [[ -z "${VIRTUAL_ENV}" ]]; then
    if [[ -d ./venv && -f ./venv/bin/activate ]]; then
      source ./venv/bin/activate
    fi
  elif [[ ! "$(pwd)" == ${VIRTUAL_ENV:0:n-5}* && ! -z "$(command -v deactivate)" ]]; then
    deactivate
  fi
}
```