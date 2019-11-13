> https://www.cyberciti.biz/faq/unix-linux-check-if-port-is-in-use-command/

See all running ports 

`sudo lsof -i -P -n | grep LISTEN`

See a specific port such as 22

`sudo lsof -i:22 `