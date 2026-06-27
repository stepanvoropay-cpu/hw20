## Задание 1

```
#!/bin/bash

FULL_NAME="Степан"
MY_AGE="24"
PLACE_OF_LIVING="Минск"

echo "Имя:  $FULL_NAME"
echo "Возвраст:  $MY_AGE"
echo "Город:  $PLACE_OF_LIVING"


┌──(deathpod㉿deathpod)-[~]
└─$ ./my_info.sh   
Имя:  Степан
Возвраст:  24
Город:  Минск
```

## Задание 2

```
#!/bin/bash

read -p "Укажите полный путь: " PATH

if [ -f "$PATH" ]; then
        echo "Обычный файл"
elif [ -d "$PATH" ]; then
        echo "Директория"
elif [ -L "$PATH" ]; then
        echo "Символическая ссылка"
fi

┌──(deathpod㉿deathpod)-[~]
└─$ ./file_checker.sh   
Укажите полный путь: /home/deathpod/password_wazuh.txt
Обычный файл
```

## Задание 3

```
#!/bin/bash

for FILE in *.txt; do
        if [ -f "$FILE" ]; then
                mv "$FILE" "${FILE%.txt}_$(date +%Y-%m-%d).txt"
        fi
done

┌──(deathpod㉿deathpod)-[~]
└─$ ls                  
batch_rename.sh              nuclei_20260614_101707.json    ports_2026Y06m14d_09H55M08S.json  Videos
demo.sh                      passwordgvm_2026-06-27.txt     ports_2026Y06m14d_09H56M38S.json  wazuh-install-files.tar
Desktop                      password_wazuh_2026-06-27.txt
```

## Задание 4

```
#!/bin/bash

read -p "Введите два числа через пробел: " -a NUMBERS
while [[ ! ${NUMBERS[0]} =~ ^-?[0-9]+$ ]] || [[ ! ${NUMBERS[1]} =~ ^-?[0-9]+$ ]]; do
        read -p "Введите два числа через пробел: " -a NUMBERS
done
read -p "Укажите операцию (+, -, *, /): " OPERATION

case $OPERATION in
        +)
                echo "Ответ: $((${NUMBERS[0]}+${NUMBERS[1]}))"
                ;;
        -)
                echo "Ответ: $((${NUMBERS[0]}-${NUMBERS[1]}))"
                ;;
        \*)
                echo "Ответ: $((${NUMBERS[0]}*${NUMBERS[1]}))"
                ;;
        /)
                if [ ${NUMBERS[1]} -ne "0" ]; then
                        echo "Ответ: $((${NUMBERS[0]}/${NUMBERS[1]}))"
                else
                        echo "На ноль делить нельзя"
                fi
                ;;
esac

┌──(deathpod㉿deathpod)-[~]
└─$ ./calculator.sh   
Введите два числа через пробел: 6 0
Укажите операцию (+, -, *, /): /
На ноль делить нельзя
                                                                                                                                                   
┌──(deathpod㉿deathpod)-[~]
└─$ ./calculator.sh
Введите два числа через пробел: 6 3
Укажите операцию (+, -, *, /): /
Ответ: 2
                                                                                                                                                   
┌──(deathpod㉿deathpod)-[~]
└─$ ./calculator.sh
Введите два числа через пробел: 3 5
Укажите операцию (+, -, *, /): *
Ответ: 15
                                                                                                                                                   
┌──(deathpod㉿deathpod)-[~]
└─$ ./calculator.sh
Введите два числа через пробел: 4 1
Укажите операцию (+, -, *, /): -
Ответ: 3
                                                                                                                                                   
┌──(deathpod㉿deathpod)-[~]
└─$ ./calculator.sh
Введите два числа через пробел: 2 4
Укажите операцию (+, -, *, /): +
Ответ: 6
```

## Задание 5

```
LOG_FILE="server.log"

analyze() {

    local total=0
    local errors=0
    local warnings=0
    local info=0

    while IFS= read -r line || [[ -n "$line" ]]; do
        ((total++))

        if echo "$line" | grep -qi "ERROR"; then
            ((errors++))
        elif echo "$line" | grep -qi "WARNING"; then
            ((warnings++))
        elif echo "$line" | grep -qi "INFO"; then
            ((info++))
        fi
    done < "$LOG_FILE"

    echo "Всего строк:  $total"
    echo "ERROR:        $errors"
    echo "WARNING:      $warnings"
    echo "INFO:         $info"
}

analyze

┌──(deathpod㉿deathpod)-[~]
└─$ ./log_analyzer.sh   
Всего строк:  67
ERROR:        7
WARNING:      0
INFO:         60
```
