## Our Migratation

we did this:

* paulirish/html5boilerplate    `->`    h5bp/html5-boilerplate
* paulirish/html5-boilerplate-server-configs    `->`    h5bp/server-configs
* nimbupani/html5boilerplate-site   `->`   h5bp/html5boilerplate.com
* shichuan/mobile-html5-boilerplate   `->`    h5bp/mobile-boilerplate

and that in regex:

```perl
s/paulirish\/html5-boilerplate-server-configs/h5bp\/server-configs/g
s/paulirish\/html5-boilerplate/h5bp\/html5-boilerplate/g
s/nimbupani\/html5boilerplate-site/h5bp\/html5boilerplate\.com/g
s/shichuan\/mobile-html5-boilerplate/h5bp\/mobile-boilerplate/g
```
### handy 

```bash
sed -i -e 's/paulirish\/html5-boilerplate/h5bp\/html5-boilerplate/' index.html
sed -i -e 's/html5-boilerplate-server-configs/server-configs/' index.html
```






   

    





