Welcome to the pychron wiki!

## Config Snippets
==================


### NGX 
--------
```ini
[Communications]
host=
port=1059
use_end=False
```

### ChromiumCO2
--------


```xml

<plugin enabled="true">ChromiumCO2
  <manager enabled="true">stage_manager</manager>
  <klass>ChromiumCO2Manager</klass>
  <communications>
    <host></host>
    <port>1234</port>
    <use_end>True</use_end>
  </communications>
  <mode>client</mode>
</plugin> 
```