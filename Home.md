# Welcome to the openinfradays-mexico-2022.github.io wiki!

**Replace site-wide HTTP by HTTPS**

`for FILE in $(grep -r 'http://' | awk '{print }' | sed 's/:.*//' | sort | uniq); do sed -i 's/http:\/\//https:\/\//g' $FILE ;done`
`grep -r 'http://'`
`grep -r 'https://'`
`git status`
`git add *`
`git status`
`git commit -m 'change http for https on references site-wide'`
`git push`
