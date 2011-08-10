##  List of translators:

<table>
  <thead>
     <tr><th>Flag</th><th>Language</th><th>messages.po location</th><th>Translators</th><th>Status (v2.0)</th></tr>
  </thead>
  <tbody>
      <tr>
        <td>[[http://i.imgur.com/HMvS2.png]]</td>
        <td>Chinese</td>
        <td>[[cn_PRC|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/cn_PRC/messages.po]]</td>
        <td>[[Shichuan|https://github.com/shichuan]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>  
        <td>[[http://i.imgur.com/sGwlD.png]]</td>
        <td>Danish</td>
        <td>[[da_DK|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/da_DK/LC_MESSAGES/messages.po]]</td>
        <td>[[Daniel Hemmingsen|https://github.com/demenza]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr> 
        <td>[[http://i.imgur.com/01s4j.png]]</td>
        <td>Dutch</td>
        <td>[[nl|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/nl/LC_MESSAGES/messages.po]]</td>
        <td>[[Mathias Bynens|https://github.com/mathiasbynens]], [[Niels Bom|https://github.com/nielsbom]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/vZjRb.png]]</td>
        <td>French</td>
        <td>[[fr_FR|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/fr_FR/LC_MESSAGES/messages.po]]</td>
        <td>[[Zee-Julien|https://github.com/Zee-Julien]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/TbLXL.png]]</td>
        <td>German</td>
        <td>[[de_DE|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/de_DE/LC_MESSAGES/messages.po]]</td>
        <td>Julian Wachholz, [[lenzcom|https://github.com/lenzcom]], [[Mike West|https://github.com/mikewest]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr> 
        <td>[[http://i.imgur.com/gnpv7.png]]</td>
        <td>Hebrew</td>
        <td>[[he|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/he/LC_MESSAGES/messages.po]]</td>
        <td>[[Lavi Perchik|https://github.com/laviperchik]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/zDLTl.png]]</td>
        <td>Italian</td>
        <td>[[it|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/it/LC_MESSAGES/messages.po]]</td>
        <td>[[Giulia Alfonsi|https://github.com/electricg]], [[skill83|https://github.com/skill83]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/dTBjb.png]]</td>
        <td>Japanese</td>
        <td>[[ja|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/ja/LC_MESSAGES/messages.po]]</td>
        <td>[[Yuya Saito|https://github.com/studiomohawk]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/g5L7k.png]]</td>
        <td>Portuguese (Brazil)</td>
        <td>[[pt_BR|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/pt_BR/LC_MESSAGES/messages.po]]</td>
        <td>[[Marcos Coelho|https://github.com/marcoscoelho]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/DvLNh.png]]</td>
        <td>Romanian</td>
        <td>[[ro_RO|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/ro_RO/LC_MESSAGES/messages.po]]</td>
        <td>[[alrra|https://github.com/alrra]]</td>
        <td>OUT OF DATE</td>
     </tr>
      </tr>
        <tr>
          <td>[[http://i.imgur.com/d1cTa.png]]</td>
          <td>Russian</td>
          <td>[[ru|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/ru/LC_MESSAGES/messages.po]]</td>
          <td>[[Anton Kovalyov|https://github.com/antonkovalyov]]</td>
          <td>OUT OF DATE</td>
      </tr>
      <tr>
        <td>[[http://i.imgur.com/Pu4RV.png]]</td>
        <td>Serbian</td>
        <td>[[sr|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/sr/LC_MESSAGES/messages.po]]</td>
        <td>[[Milos Gavrilovic|https://github.com/GaVrA]]</td>
        <td>OUT OF DATE</td>
     </tr>
     <tr>
        <td>[[http://i.imgur.com/zjLy3.png]]</td>
        <td>Spanish</td>
        <td>[[es|https://github.com/nimbupani/html5boilerplate-site/blob/master/locale/es/LC_MESSAGES/messages.po]]</td>
        <td>[[jorge-vitrubio|https://github.com/jorge-vitrubio]], [[Gonzalo González Mora|https://github.com/gonzalogm]], [[Guillermo Pascual|https://github.com/pasku]]</td>
        <td>OUT OF DATE</td>
     </tr>
  </tbody>
</table>

# Tips
##1) when translating:

###1.1) `#, fuzzy` indicates that the text to be translated, has changed
     
  e.g.: when you have something like

    #: src/index.html:49
    #, fuzzy
    msgid "new text"
    msgstr "translation for the old text"
  
  you just need to delete the `#, fuzzy` part and update the translation

    #: src/index.html:49
    msgid "new text"
    msgstr "translation for the new text"

##2) when using the `{% blocktrans %}...{% endblocktrans %}`:

### 2.1) try not to surround non-ASCII characters like "★"  in  {% blocktrans %}...{% endblocktrans %}
 
  e.g.: something like

      {% blocktrans %} You may ask though,<a href="http://html5boilerplate.com/docs/#FAQs★do-i-need-
      to-upgrade-my-sites-to-a-new-version">}do I need to upgrade existing sites</a>?...{% endblocktrans %}

  will give an error:
  [[http://i.imgur.com/A4qOu.png|frame]]

  to solve the problem just ignore the part with the non-ASCII character
     {% blocktrans %} You may ask though,{% endblocktrans %}<a href="http://html5boilerplate.com/docs
     /#FAQs★do-i-need-to-upgrade-my-sites-to-a-new-version">{% blocktrans %}do I need to upgrade existing 
     sites</a>? ....{% endblocktrans %}

### 2.2) try to use character entities to display pre-defined non-ASCII characters 
(more info about character entities: [[list of HTML character entities|http://code.google.com/p/doctype/wiki/CharacterEntities]] & [[character reference names that are supported by HTML|http://www.whatwg.org/specs/web-apps/current-work/multipage/named-character-references.html]])

  e.g.: something like 

    `{% blocktrans %} 15-50% of page weight{% endblocktrans %}` 

 will generate

    #: src/index.html:185
    #, perl-format                                  
    msgid ""
    "Optimizes JPGs and PNGs (with jpegtran & optipng), saving 15-50% of page "
    "weight"
    msgstr ""

  that has `#, perl-format` and means the translation needs to have the `15-50% o` part (yea, the `o`, too) or else it won't translate; 

  to solve the problem just use the character entity name (`&percnt;`) instead of `%`: `{% blocktrans %} 15-50&percnt; of page weight{% endblocktrans %}`

### 2.3) try not to include more then 1 line in `{% blocktrans %}...{% endblocktrans %}` 
(it won`t translate for .txt files ... so weird :| )
   
  e.g.: something like

    # {% blocktrans %}
    # Because X-UA-Compatible isn't sent to non-IE (to save header bytes),
    # we need to inform proxies that content changes based on UA
    # {% endblocktrans %}

 will generate

    #: src/index.html:778
    msgid ""
    "\n"
    "# Because X-UA-Compatible isn&apos;t sent to non-IE (to save header bytes),\n"
    "# we need to inform proxies that content changes based on UA\n"
    "# "
    msgstr ""
    "\n"
    "# bla bla bla bla bla bla bla,\n"
    "# bla bla bla UA\n"
    "# "

  which, even if it has a translation, it won`t translate (as seen in the previous versions of the boilerplate translations);

  to solve the problem you need to have all the text in one line:

    #
    # {% blocktrans %} Because X-UA-Compatible isn't sent to non-IE (to save header bytes), we need to inform proxies that content changes based on UA {% endblocktrans %}
    #

 or to break it into multiple lines (where it makes sense):

    # 
    # {% blocktrans %}Because X-UA-Compatible isn't sent to non-IE (to save header bytes),{% endblocktrans %}
    # {% blocktrans %} we need to inform proxies that content changes based on UA{% endblocktrans %}
    #

### 2.4) try to surround only text in `{% blocktrans %}...{% endblocktrans %}` + break it into multiple lines (were possible):
  
 e.g:  for

    # 
    # allow concatenation from within specific js and css files
    #
    # e.g. Inside of script.combined.js you could have
    #
    #   <!--#include file="jquery-1.4.2.js" -->
    #   <!--#include file="jquery.idletimer.js" -->
    #
    # and they would be included into this single file
    # 
    #

 try to have something like:

    # 
    # {% blocktrans %}allow concatenation from within specific js and css files{% endblocktrans %}
    #
    # {% blocktrans %}e.g. Inside of script.combined.js you could have{% endblocktrans %}
    #
    #   <!--#include file="jquery-1.4.2.js" -->
    #   <!--#include file="jquery.idletimer.js" -->
    #
    # {% blocktrans %}and they would be included into this single file{% endblocktrans %}
    # 
    #

