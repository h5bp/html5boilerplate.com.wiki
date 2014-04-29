# Domains

* http://h5bp.com/ (owner: [@paulirish](https://github.com/paulirish/) ~ redirects to: http://html5boilerplate.com/)
* http://html5-boilerplate.com/ (owner: [@drublic](https://github.com/drublic/) ~ redirects to: http://html5boilerplate.com/)
* http://html5boilerplate.com/ (owner: [@paulirish](https://github.com/paulirish/))
* http://mobileboilerplate.com (owner: [unknown](https://github.com/h5bp/mobileboilerplate.com/issues/1))

# Server Information:

* __Server__: Apache v2.2.22-14
* __Owner__: [@paulirish](https://github.com/paulirish/) ([@alrra](https://github.com/alrra/) and [@mathiasbynens](https://github.com/mathiasbynens/) also have access to it)
* __Directory structure__:

  ```text
/home/aurgasm/
   ├── demo.html5boilerplate.com/
   ├── h5bp.com/
   │   ├── .htaccess
   │   └── ...
   ├── html5boilerplate.com/
   │   ├──.htaccess
   │   ├── html5boilerplate.com/
   │   ├── mobileboilerplate.com/
   │   └── ...
   ├── ...
   ├── update-h5bp.sh
   └── ...
  ```

  #### `demo.html5boilerplate.com/`

  * contains the code from the [master](https://github.com/h5bp/html5-boilerplate/tree/master) branch of the [`html5-boilerplate`](https://github.com/h5bp/html5-boilerplate) repository
  * content is updated when the `update-h5bp.sh` is executed

  #### `h5bp.com/`
  * contains [@mathiasbynens](https://github.com/mathiasbynens/)'s [php-url-shortener](https://github.com/mathiasbynens/php-url-shortener) that handles most of the short URL redirects (`http://h5bp.com/<path>`), e.g.:

    | Path | URL |
|:---|:---|
| / | `http://html5boilerplate.com/` |
| /@ | `https://twitter.com/h5bp` |
| /`<number>` | if `<number>` has less then 9 digits, the `php-url-shortener` will redirect the page to  `https://github.com/h5bp/html5-boilerplate/issues`, otherwise, it will redirect it to `https://twitter.com/h5bp/status/<number>` |
| /`<string>` | if an entry for the `<string>` exists in the database, the `php-url-shortener` will redirect the page to the `<string>`'s associated URL, otherwise, it will redirect it to `http://html5boilerplate.com/<string>` |

  * contains a `.htaccess` file that handles the following redirects:

    | Slug | URL |
|:---|:---|
| /b/\<number\> | `https://github.com/h5bp/html5-boilerplate/issues/<number>` |
| /demo | `http://demo.html5boilerplate.com/` |
| /d/\<anything\> | `http://html5boilerplate.com/docs/<anything>` |
| /group | `https://groups.google.com/d/forum/html5boilerplate` |
| /i/\<number\> | `https://github.com/h5bp/html5-boilerplate/issues/<number>` |
| \<other\> | required by the `php-url-shortener` |


  #### `html5boilerplate.com/`

  * contains in:
     * `/html5boilerplate.com/` the code from the [server-content](https://github.com/h5bp/html5boilerplate.com/tree/server-content) branch of the [`html5boilerplate.com`](https://github.com/h5bp/html5boilerplate.com) repository
     * `/mobileboilerplate.com/` the code from the [master](https://github.com/h5bp/mobileboilerplate.com/tree/master) branch of the [`mobileboilerplate.com`](https://github.com/h5bp/mobileboilerplate.com) repository
     
        (The content from both `/html5boilerplate.com/` and `/mobileboilerplate.com/` is updated when `update-h5bp.sh` is executed. Additionally, for `/mobileboilerplate.com/` the build step is also run whenever `update-h5bp.sh` is executed)

  * contains a `.htaccess` file that:
    *  handles the following redirects (required for legacy reasons):

      | Slug | URL |
|:---|:---|
| /docs/changelog/ | https://github.com/h5bp/html5-boilerplate/blob/master/CHANGELOG.md |
| /docs/\<anything\> | https://github.com/h5bp/html5-boilerplate/blob/master/doc/TOC.md |
| /html5boilerplate-site | http://html5boilerplate.com/ |

     * maps:

         *  `http://html5boilerplate.com/mobile/` to `/mobileboilerplate.com/dist/` (we use `http://html5boilerplate.com/mobile/` because `http://mobileboilerplate.com` automatically redirects to it, and we [do not currently have access to `http://mobileboilerplate.com`](https://github.com/h5bp/mobileboilerplate.com/issues/1))

         *  everything else to `/html5boilerplate.com/`

  #### `update-h5bp.sh`

  * is executed every 20 minutes
  * updates the content for:

     * [`http://demo.html5boilerplate.com`](http://demo.html5boilerplate.com)
     * [`http://html5boilerplate.com`](http://html5boilerplate.com/)
     * [`http://mobileboilerplate.com`](http://mobileboilerplate.com)

    by:

     * fetching the latest changes from the different repositories
     * executing the build process (where applicable)
