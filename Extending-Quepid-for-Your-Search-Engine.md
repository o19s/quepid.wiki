To extend Quepid to natively support a search engine, you need to actually update two open source projects. [Splainer-Search](https://github.com/o19s/splainer-search) is the underlying interface to various search engines.   It is used by both Quepid and a sister project Splainer, which you can check out at http://splainer.io.  

Recently [Sumit Sarkar](https://github.com/sumitsarkar) added Algolia support to Quepid, and did it in a way that is a great model for others to follow.

Here is the PR for adding Algolia support to Splainer-search: https://github.com/o19s/splainer-search/pull/145

Here is the corresponding PR for Quepid: https://github.com/o19s/quepid/pull/933

If you are doing kind of a one off, you may find that just using the Search API and adding some javascript mappers might be sufficient.

