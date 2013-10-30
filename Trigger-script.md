When extending Thunderbird or a mail application, FireTray has a trigger option labelled *Launch on count change*. As the tip says, you should specify here :
> [the] Absolute path of the program to run when the message count changes. This program will get the new message count as the first argument.

Here is an example of a script that could be launched on count change:
```bash
# contributed by lots0logs 2013-10
#!/bin/bash
MAIL=$1
ZERO=0

if [[ $MAIL -eq $ZERO ]]; then
  notify-send -i /usr/share/icons/Faenza/apps/scalable/thunderbird.svg "Firetray:" "You've got mail.";
else
  exit;
fi
```
