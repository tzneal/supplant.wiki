# Install

## Linux x64
```bash
sudo curl -sL https://github.com/tzneal/supplant/releases/latest/download/supplant_linux_x86_64 -o /usr/local/bin/supplant
sudo chmod a+x /usr/local/bin/supplant
```

# Quickstart

```
supplant config create myconfig.yml
# edit myconfig.yml to enable services to supplant and services to make available externally
supplant run myconfig.yml
```
