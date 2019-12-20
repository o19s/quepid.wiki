## Connecting Solr to Quepid

Here's a blog written for Quepid beginners, explaining how to set up a connection to a Solr index (ignore the bits about the free trial and single Case, this was written before Quepid was free to use): https://www.flax.co.uk/index.html@p=3316.html

Quepid talks to Solr using the JSONP method, which basically means sending a big JSON request wrapped in some Ajax.  It's not as reliable as using CORS, but avoids having to enable CORS in Solr.  Your Solr should be ready out of the box!

### Solr w/ Basic auth
If you are using Basic Authentication, ie a URL in the format of `[http|https]://[username:password@][host][:port]/solr/[collectionName]/select` then you will be prompted by your browser to authenticate.  Otherwise there isn't anything in Quepid to be done to support this.

### Demo Solr Indexes with the TMDB dataset
We now have a number of different versions of Solr deployed with the same TMDB dataset, as well as some others, which is useful if you have a new feature that you want to make sure is backwards compatible.

 * http://quepid-solr.dev.o19s.com:8985/solr/tmdb/select?q=goonies is Solr 8.2
 * http://quepid-solr.dev.o19s.com:8985/solr/statedecoded/select?q=legal is Solr 8.2
 * http://quepid-solr.dev.o19s.com:8985/solr/icecat/select?q=samsung is Solr 8.2 + Querqy
 * http://quepid-solr.dev.o19s.com:8983/solr/tmdb/select?q=goonies is Solr 7.2
 * http://quepid-solr.dev.o19s.com:8983/solr/statedecoded/select?q=legal is Solr 7.2
 * http://quepid-solr.dev.o19s.com:8983/solr/icecat/select?q=samsung is Solr 7.2 + Querqy
 * http://quepid-solr.dev.o19s.com:8984/solr/tmdb/select?q=goonies is Solr 6.6.5
 * http://quepid-solr.dev.o19s.com:8984/solr/statedecoded/select?q=legal is Solr 6.6.5

### Highlighting of Results in Quepid Results Page
Quepid by default tries to be smart with how it handles the fields returned.  If you are searching on a field, then it automatically creates a snippet of the field using highlighting.   If you aren't searching on the field, then it returns the entire field.  You can pass in `hl` parameters as part of your query to tweak the behaviors.
