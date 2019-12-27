# Ubuntu 환경 변수 설정하기

`ubuntu`는 `~/.bashrc`에 환경변수를 설정한다.

`export key=value`를 추가하면 된다.



```bash
$ vi ~/.bashrc
==========================
# enable programmable completion features (you don't need to enable
# this, if it's already enabled in /etc/bash.bashrc and /etc/profile
# sources /etc/bash.bashrc).
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi


JAVA_HOME=/home/ubuntu/jdk
PATH=$PATH:$JAVA_HOME/bin

export BOT_TOKEN=값
export CALENDAR_ID=값
export SIGNING_SECRET=값
export TZ=Asia/Seoul

export JAVA_HOME
export PATH
```

