AppScale provides API compatibility with Google App Engine, so any program that runs on Google App Engine can run on AppScale, without modification. Here's a list of the APIs that we support within AppScale and how we support it:

* Datastore - [[AppDB]]
* Memcache - [[memcached|http://memcached.org/]]
* URL Fetch - [[urllib2|http://docs.python.org/library/urllib2.html]]
* Blobstore API - custom server built on [[Tornado|http://www.tornadoweb.org/]]
* XMPP - [[ejabberd|http://www.ejabberd.im/]]
* Channel API - [[ejabberd|http://www.ejabberd.im/]] and [[strophejs|http://strophe.im/strophejs/]]
* Mail - sendmail
* Images - [[Python Imaging Library (PIL)|http://www.pythonware.com/products/pil/]]
* Task Queue - [[RabbitMQ|http://www.rabbitmq.com/]]
* Cron - Vixie Cron
* Search - [[SOLR|http://lucene.apache.org/solr/]]
* CloudSQL - MySQL
* Users - AppScale Dashboard