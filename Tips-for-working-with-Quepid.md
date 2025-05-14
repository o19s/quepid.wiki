# Tips and Tricks

1. Did you know you can add multiple queries at once by separating them with a `;` character? Go ahead and try out `star wars;star trek` in the Add Query field.
1. When importing CSV files with special characters like á, make sure to use UTF-8 encoding. 
1. Want to disable the snippeting that Quepid does on a long field?  Specify that you want the unabridged content via `unabridged:body_text`.
1. You can add a thumbnail image to each document result via `thumb:poster_path`, this assumes you have the full url in the field `poster_path` in your document.  If you have a RELATIVE url, then you can specify your http root via some json: `{"name": "poster_path", "type":"thumb", "prefix": "https://www.example.org/images/thumbs"}` in place of `thumb:poster_path`.  If you have multiple images, then please reindex one image as your "hero" image and reference that.
1. You can add a larger image to each document result via `image:poster_path`, this assumes you have the full url in the field `poster_path` in your document.  If you have a RELATIVE url, then you can specify your http root via some json: `{"name": "poster_path", "type":"image", "prefix": "https://www.example.org/images"}` in place of `image:poster_path`.  If you have multiple images, then please reindex one image as your "hero" image and reference that.
1. If you have an audio/image/video URL, you can embed in in the result listing via `media:field_name`
1. Sometimes you need to look at the original document.  If your field value starts with the string `http` or `https` then it will be turned into a clickable link.
1. Want to see the output of a function as a field?  Just add the function name to the field list, like `id title geodist()` and the function will run.  Sadly, aliasing field names isn't supported, like `distance:geodist()`.
1. Do you have a nested JSON document in your results like `{ "variants": [ { "name": "red" }, { "name": "blue" } ] }`? Specify your field as `variants.name` and it will pluck out the values _red,blue_ from the array.  If you have `{ "actor": { "name": "bob hope", "id":52 } }` you can do `actor.name` to just get the name.
1. If you ever run into a situation with Quepid refusing to start / respond due to `Unknown database: 'quepid'`, and you are using docker, it might be that the mysql database is not stored on the volume in the expected location (`volumes/mysql_data/quepid`) on your disk. Instead, it can be inside the docker image that had been running Quepid instance last. So, if you are not an expert in docker (like me), you can try your luck by grep'ing `quepid` in `/var/lib/docker/volumes/`. Something like this should do: `grep -r quepid /var/lib/docker/volumes/`. If grep outputs some files like `quepid/`, take a note of the path, cd in there and observe the directory. It should have the files like:
`
   ib_logfile1
   performance_schema/
   auto.cnf
   mysql/
   ib_logfile0
   ibdata1
   quepid/
`
Copy these files and directories into the expected location like `volumes/mysql_data/quepid` and start your quepid application with mysql and redis.

### Hacking Custom Scorers to CHANGE Search Result Presentation in Quepid!!!!

A crazy use of a custom scorer is to change the Quepid UI!  Since a Custom Scorer is JavaScript, it can manipulate the actual Quepid site!

Here is an example of making a relative URL that is in your search engine document a fully qualified URL:
```
window.onclick = function(event) {
  if(event.target.classList.contains('toggleSign') || event.target.classList.contains('query')) {
    var url;
    $(".subLabel").each(function(){
      console.log("Here we are:" + $(this).text());
      
      if($(this).text().indexOf("relative_image_url") > -1 ) {        
        url = $(this).next().text();
        if(url !== undefined && url.indexOf("http") == -1) {
          $(this).next().html("<a target='_blank' href='https://i.imgur.com" + url +"'>https://i.imgur.com" + url + "</a>");
        }
      }
    });
  }
};
```

Here is an example of modifying the image thumbnail to provide a full link!
```
window.onclick = function(event) {
  //console.log(event.target.classList);
  if(event.target.classList.contains('toggleSign') || event.target.classList.contains('query')) {
    var imgUrl;
      $(".img-thumbnail").each(function(){
      imgUrl =  $(this).attr("src");
      if(imgUrl !== undefined && imgUrl.indexOf("http") == -1)
      {
          $(this).attr("src", "https://i.imgur.com" + $(this).attr("src"));
      }      
    });
  }
};
```

# Blog Posts About Quepid

There are some blog posts that you may find valuable as well:

* [Custom Scorers Howto](https://opensourceconnections.com/blog/2015/09/01/quepid-scores-with-custom-scorers/)
* [How to write your own NDCG scorer](https://opensourceconnections.com/blog/2018/02/26/ndcg-scorer-in-quepid/) - Great for learning how to write scorers!  NDCG@10 now ships as default with Quepid.
* [Quepid Carries Your Caseload](https://opensourceconnections.com/blog/2020/03/02/multicase-quepid-dashboard/)
* [How to compare Legacy Search Results to Current Search in Quepid](https://opensourceconnections.com/blog/2020/02/24/importing-legacy-search-results-into-quepid/)
* [Introducing the Show Only Rated toggle in Quepid](https://opensourceconnections.com/blog/2020/12/21/introducing-the-show-only-rated-toggle-in-quepid/)
* [How to write a Unit Tests against Search Results](https://opensourceconnections.com/blog/2014/12/09/quepid-write-tests-against-your-search-results/)
* [Make Quepid Talk to your .NET Search API](https://opensourceconnections.com/blog/2022/05/05/make-quepid-talk-to-your-net-search-api/)
* [Evaluating Solr Vector Search With Quepid](https://sease.io/2024/10/evaluating-solr-vector-search-with-quepid.html)
* [Why Setting up Quepid for Vector Search Eval went Wrong](https://frutik.medium.com/why-setting-up-quepid-for-vector-search-evaluation-went-wrong-5fd0a90621f4).  (part 1)
* Using Vectors in Quepid! [Oops I did it!](https://frutik.medium.com/oops-i-did-it-76ff089ac7e4). (part 2)
* [Hacking Quepid to test search relevance on any website](https://thesearchjuggler.com/hacking-quepid-to-test-search-relevance/)
* [Making search relevance judgements is BORING  so let’s get AI to do it](https://thesearchjuggler.com/relevance-judgements-are-boring-so-lets-get-ai-to-do-it/)
* [Evaluating search in the era of semantic search and GenAI](https://docs.google.com/presentation/d/1D3gjJvbfHu6hwYW0DSlg2BefbOaMvfWpGEYgwMttavg/edit#slide=id.p)