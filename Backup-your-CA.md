Follow these steps to backup and restore your CA.

(This assumes your CA is in `etc/ssl`.  If yours isn't, substitute your `--db` option.)

Backup
------

<div class="highlight highlight-sh"><pre>tar Ccz "<em>etc/ssl</em>" "." | gpg --recipient "<em>example@example.com</em>" --encrypt &gt;"ssl.tar.gz.gpg"</pre></div>

Restore
-------

<div class="highlight highlight-sh"><pre>gpg --decrypt &lt;"ssl.tar.gz.gpg" | tar Cxz "<em>etc/ssl</em>"</pre></div>

----

Next: [Revoke certificates](Revoke-certificates)