You have an application (typically a webapp) and you are interested in adding a link to MobiDetails (or perhaps some of your users asked you to do so)? Then this is the right page.

First, let's see what you must do if you represent a commercial company

# Commercial entities

Just contact us and we'll set up a proper plan.

# Technical aspects

## Common parameters

### API key

To generate new annotations, MobiDetails requires a valid API key. This will ensure that distant annotation requests are handled by registered users, and that a random bot won't bother us, at least not this way.

### Caller

Another parameter used by all endpoints is the "caller", being either "browser" or "cli" (default: "browser").

When an endpoint is called in "cli" mode, it will return a JSON object, while otherwise it will return a web page.

## Endpoints

As can be seen in the [Swagger MobiDetails page](https://mobidetails.iurc.montp.inserm.fr/MDAPI/), there are 4 endpoints that are able to trigger the annotation process:

* /api/variant/create (using HGVS expressions of type NM_005422.4:c.5040G>T) - this one will be used in the examples
* /api/variant/create_g (using 2 paramaters, an HGVS expression of type NC_000001.11:g.40817273T>G and an HGNC gene symbol, e.g. KCNQ4)
* /api/variant/create_rs (using the dbSNP identifier (rsid))
* /api/variant/create_vcf_str (using pseudo-VCF expressions of type 1-216247118-C-A and a genome version (default hg38)

You are free to choose the endpoint that suits your needs, given that the faster one is the /api/variant/create endpoint and the slower one, the /api/variant/create_rs endpoint.

## GET, POST

Since June 2023, all of the 4 cited endpoints work both using GET and POST requests.

You might want to read the following to chose the proper method for your needs.

### GET method

The easier method: you just need to build a link with the variant you want to annotate, and it will work as is.

For example:

```
<a href="https://mobidetails.iurc.montp.inserm.fr/MD/api/variant/create?variant_chgvs=NM_001429.4:c.3069A>G&caller=browser&api_key=YOUR_API_KEY" target="_blank">MD link</a></li>
```

Note: the API key is a fake one ;-)

As the caller used by default is "browser", you don't really need this parameter:

```
<a href="https://mobidetails.iurc.montp.inserm.fr/MD/api/variant/create?variant_chgvs=NM_001429.4:c.3069A>G&api_key=YOUR_API_KEY" target="_blank">MD link</a></li>
```

**Severe drawback:**

The API key will appear in the URL and in the source code of your HTML page.

**It is highly recommanded to use the GET method only if your users provide their own API keys**. Their MobiDetails API key can be part of their profile in your app, for example.

### POST Method

Otherwise, you can get a unique API key for your app, and just use the POST method described below. Or mix both your app's key and your user's key for those who have one. If you don't want to read all the details, a complete code snippet is shown at the bottom of the page.

This method can be done live with a javascript snippet and an AJAX query to the Mobidetails server, but requires 2 steps:

#### get the MobiDetails URL of your annotated variant

Using AJAX and for example, [JQuery](https://jquery.com/), you can easily set up a function that will launch the annotation process and get back the id of your variants:

```
$.ajax({
    type: 'POST',
    url: 'https://mobidetails.iurc.montp.inserm.fr/MD/api/variant/create',
    data: {
        variant_chgvs: encodeURIComponent('NM_001429.4:c.3069A>G'),
        caller: 'cli',
        api_key: <user_md_api_key>
    }
}) 
```

Note: here, the caller parameter is mandatory as we want to get a JSON object back.

This object looks like:

```
{
  "mobidetails_id": 371078,
  "url": "https://mobidetails.iurc.montp.inserm.fr/MD/api/variant/371078/browser/"
}
```

Then we just need to redirect to the given URL.

If an error occurs, you would receive this type of object:

```
{
  "mobidetails_error": "Hopefully informative error message"
}
```

#### redirect to the variant URL

You can complete your javascript function with something like this:

```
.done(function(data) {
    if (data.url) {
        // we're good to go
        // display a link in case of an error during redirection
        $('#md_link').html('Click <a href="' + data.url + '">here</a> to get to MobiDetails');
        // actual redirection
        window.open(data.url);
    } else {
        // something went wrong - display an error message
        $('#md_error').html(data.mobidetails_error);
    }
});
```

You're done!

#### Complete snippet example

```
<p><button id="variant_hgvs_c" onclick="redirect_mobidetails('NM_001429.4:c.3069A>G');">NM_001429.4:c.3069A>G</button></p>
<p>
<span id="md_link"></span>
<span id="md_error"></span>
</p>
<script src="https://code.jquery.com/jquery-3.4.2.min.js" type="text/javascript"></script>
<script>
function redirect_mobidetails(variant_hgvs_c) {
    $.ajax({
        type: 'POST',
        url: 'https://mobidetails.iurc.montp.inserm.fr/MD/api/variant/create',
        data: {
            variant_chgvs: encodeURIComponent(variant_hgvs_c),
            caller: 'cli',
            api_key: 'your API key here'
        }
    })
    .done(function(data) {
        if (data.url) {
            // we're good to go
            // display a link in case of an error during redirection
            $('#md_link').html('Click <a href="' + data.url + '">here</a> to get to MobiDetails');
            // actual redirection
            window.open(data.url);
        } else {
            // something went wrong - display an error message
            $('#md_error').html(data.mobidetails_error);
        }
    });
}
```

## Live test

You can test this method live using the following [JSFiddle](https://jsfiddle.net/vidboda/ftze90vh/2/). Don't forget to add your API key in the javascript function!





 