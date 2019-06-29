### clean_cache.sh

```
#! /bin/bash

echo 'cache size:'
sudo du -sh /var/cache/apt
echo '================='
sudo apt autoremove
echo 'starting clear apt clean.'
echo '...'
sudo apt clean
echo 'clear end.'
echo ''
echo 'now cache folder size is:'
sudo du -sh /var/cache/apt
```