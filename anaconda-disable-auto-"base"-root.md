```# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/user/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/user/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/home/user/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/home/user/miniconda3/bin:$PATH"
    fi
 fi
unset __conda_setup
# <<< conda initialize <<<```

-
---

bashrc에서 위를 주석 처리하면 되는 줄 알았다.
하지만, 그게 아니고

`conda config --set auto_activate_base false` 
를 하면 된다.