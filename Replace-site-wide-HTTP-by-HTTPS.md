Replace site-wide HTTP by HTTPS

`$ git clone git@github.com:alsotoes/openinfradays-mexico-2022.github.io.git`  
`$ cd openinfradays-mexico-2022.github.io/`  
`$ git checkout preview`  
`$ git pull`  
`$ for FILE in $(grep -r 'http://' | awk '{print }' | sed 's/:.*//' | sort | uniq); do sed -i 's/http:\/\//https:\/\//g' $FILE ;done`  
`$ git status`  
`$ wget https://raw.githubusercontent.com/alsotoes/openinfradays-mexico-2022.github.io/main/CNAME`  
`$ echo 'Same as https://openinfradays.mx' > README.md`  
`$ git add *`  
`$ git commit -m 'change http to https on references'`  
`$ git push origin preview`  