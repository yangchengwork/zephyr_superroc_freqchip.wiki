# 使用WSL建立环境

因为wsl下的ubuntu 20.04，我还在使用开发openharmony，而openharmony改变了系统默认的python到3.8，这就是一个很难受的事。所以要先建立多份ubuntu 20.04

## 导出现在的20.04为harmony

```bash
wsl --export Ubuntu-20.40 Ubuntu-20.04-harmony
wsl --import OpenHarmony .\work\wsl\ Ubuntn-20.04-harmony
```

## 重新安装20.04并导入成FrZephyr

```bash
wsl --export Ubuntu-20.40 Ubuntu-20.04-zephyr
wsl --import FrZephyr .\work\wsl\freqchip_zephyr Ubuntn-20.04-zephyr
```

## 需要重新设置用户名

```bash
wsl --manage FrZephyr --set-default-user gump
```

# 上面有错误，完全放弃

因为自己印象中是使用Ubuntu 20.04，但其实现在已经最低要求22.04。所以自己使用24.04重新建立



