```
#!/bin/bash
MAIL=
ZERO=0

if [[ $MAIL -eq $ZERO ]]; then
  notify-send -i /usr/share/icons/Faenza/apps/scalable/thunderbird.svg "Firetray:" "You've got mail.";
else
  exit;
fi
```
