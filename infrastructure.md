## our migratation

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

## primary .com site

a `.build.sh` which is in the repo does the main work. (look at it): pulls latest, runs two make commands and keeps our mobile up to date.

this happens once an hour. :) (including pulling latest documentation)


## Setting up a new locale....  

    # make the new subdomain.. cd into it.
    git clone git://github.com/nimbupani/html5boilerplate-site.git
    cd html5boilerplate-site
    make build
    cd ..
    nano .htaccess


       # put this shit in it
       RewriteEngine On
       RewriteCond $1 !^html5boilerplate-site/built/en/
       RewriteRule ^(.*)$ /html5boilerplate-site/built/en/$1 [L]

      # and match the locale folder to the one of these
      # LANGUAGES="en_US,de_DE,it,pt_BR,fr_FR,nl,he,sr,ru,es,ro_RO,ja"
      # from:   github.com/nimbupani/html5boilerplate-site/blob/master/Makefile#L10

    # now update the makefile to only make just the one locale

    # kay you're all set

    

## Updating all the sites.

    # do all the locales
    cd br.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd br.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd de.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd fr.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd he.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd it.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd jp.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd nl.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd ru.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd ro.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../
    cd sr.html5boilerplate.com/html5boilerplate-site/ && git up && make build && cd ../../

    # english last (including docs)
    cd html5boilerplate.com/html5boilerplate-site/ 
    git up
    make docs
    make build && cd ../../
    

    # optionally update the demo site 
    cd demo.html5boilerplate.com/html5-boilerplate  && git up && cd ../../

## js to update download links everywhere

```js
$('<div>').load('http://html5boilerplate.com/index.html .dwn', function(){ 
	var links = $(this).find('a');
	var down = $('.dwn a');
	down.eq(0).attr('href', links.eq(0).attr('href'));
	down.eq(1).attr('href', links.eq(1).attr('href'));
 });
```

## updating the docs

    # has to happen from -site folder
    make docs

also you need node, npm, and [h5bp-docs](https://github.com/mklabs/h5bp-docs) installed.