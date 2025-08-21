You have an application (typically a webapp) and you are interested in adding a link to MobiDetails (or perhaps some of your users asked you to do so)? Then this is the right page.

First, let's see what you must do if you represent a commercial company

# Commercial entities

Just [contact us](mailto:mobidetails@chu-montpellier.fr) and we'll set up a proper plan.

# Technical aspects

## Common parameters to all 4 endpoints (see below)

### API key - mandatory

To generate new annotations, MobiDetails requires a valid API key. This will ensure that distant annotation requests are handled by registered users, and that a random bot won't bother us, at least not this way.

### Caller - optional, default "browser"

Another parameter used by all endpoints is the "caller", being either "browser" or "cli" (default: "browser").

When an endpoint is called in "cli" mode, it will return a JSON object (described in the [Swagger MobiDetails page](https://mobidetails.chu-montpellier.fr/MDAPI/)), while otherwise it will return a web page.

## Endpoints

As can be seen in the [Swagger MobiDetails page](https://mobidetails.chu-montpellier.fr/MDAPI/), there are 4 endpoints that are able to trigger the annotation process:

<table>
    <thead>
        <tr>
            <th colspan=5>/api/variant/create</td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required</th>
            <th>Default if optional</th>
            <th>Example value</th>
        </tr>
        <tr>
            <td>variant_chgvs</td>
            <td>HGVS transcript description</td>
            <td>Y</td>
            <td>-</td>
            <<td>NM_005422.4:c.5040G>T</td>
        </tr>
        <tr>
            <th colspan=5>/api/variant/create_g</td>
        </tr>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required</th>
            <th>Default if optional</th>
            <th>Example value</th>
        </tr>
        <tr>
            <td>variant_ghgvs</td>
            <td>HGVS strict genomic description</td>
            <td>Y</td>
            <td>-</td>
            <td>NC_000001.11:g.40817273T>G</td>
        </tr>
        <tr>
            <td>gene_hgnc</td>
            <td>HGNC gene symbol</td>
            <td>Y</td>
            <td>-</td>
            <td>KCNQ4</td>
        </tr>
        <tr>
            <th colspan=5>/api/variant/create_rs</td>
        </tr>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required</th>
            <th>Default if optional</th>
            <th>Example value</th>
        </tr>
        <tr>
            <td>rs_id</td>
            <td>dbSNP identifier</td>
            <td>Y</td>
            <td>-</td>
            <td>rs9919552</td>
        </tr>
        <tr>
            <th colspan=5>/api/variant/create_vcf_str</td>
        </tr>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required</th>
            <th>Default if optional</th>
            <th>Example value</th>
        </tr>
        <tr>
            <td>genome_version</td>
            <td>Genome version, accepted "hg19", "hg38", "GRCh37" or "GRCh38"</td>
            <td>N</td>
            <td>hg38</td>
            <td>hg38</td>
        </tr>
        <tr>
            <td>vcf_str</td>
            <td>Pseudo-VCF nomenclature, separators can be '-', ':' or '_' (can be mixed)</td>
            <td>Y</td>
            <td>-</td>
            <td>1-216247118-C-A</td>
        </tr>
        <tr>
            <th colspan=5>Common parameters to all 4 endpoints</td>
        </tr>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required</th>
            <th>Default if optional</th>
            <th>Example value</th>
        </tr>
        <tr>
            <td>api_key</td>
            <td>API key - obtained from the user profile page</td>
            <td>Y</td>
            <td>-</td>
            <td>xgAdhlf7....bdez75N</td>
        </tr>
        <tr>
            <td>caller</td>
            <td>MD API calling mode</td>
            <td>N</td>
            <td>browser</td>
            <td>When an endpoint is called in "cli" mode, returns JSON object (described in the <a href="https://mobidetails.chu-montpellier.fr/MDAPI/" target="_blank">Swagger MobiDetails page</a>), otherwise returns a web page</td>
        </tr>
    </tbody>
</table>

You are free to choose the endpoint that suits your needs, given that the faster one is the /api/variant/create endpoint and the slower one, the /api/variant/create_rs endpoint.

## GET, POST

Since June 2023, all of the 4 cited endpoints work both using GET and POST requests.

You might want to read the following to chose the proper method for your needs.

### GET method

The easy method: you just need to build a link with the variant you want to annotate, and it will work as is.

For example:

```
<a href="https://mobidetails.chu-montpellier.fr/api/variant/create?variant_chgvs=NM_001429.4:c.3069A>G&caller=browser&api_key=YOUR_API_KEY" target="_blank">MD link</a></li>
```

Note: the API key is a fake one ;-)

As the caller used by default is "browser", you don't really need this parameter:

```
<a href="https:///mobidetails.chu-montpellier.fr/api/variant/create?variant_chgvs=NM_001429.4:c.3069A>G&api_key=YOUR_API_KEY" target="_blank">MD link</a></li>
```

**Severe drawback:**

The API key will appear in the URL and in the source code of your HTML page.

**It is highly recommanded to use the GET method only if your users provide their own API keys**. Their MobiDetails API key can be part of their profile in your app, for example.

### POST Method

Otherwise, you can get a unique API key for your app, and just use the POST method described below. Or mix both your app's key and your user's key for those who have one. If you don't want to read all the details, a complete code snippet is shown at the bottom of the page.

UPDATE 20250821: the preferential way to send API keys are now using headers instead of a single parameter. See the code below.

This method can be done live with a javascript snippet and an AJAX query to the Mobidetails server, but requires 2 steps:

1. Get the MobiDetails URL of your annotated variant

Using AJAX and for example, [JQuery](https://jquery.com/), you can easily set up a function that will launch the annotation process and get back the id of your variants:

```
$.ajax({
    type: 'POST',
    url: 'https://mobidetails.chu-montpellier.fr/api/variant/create',
    headers: {'Authorization': 'Bearer YourAPIKeyHere'},
    data: {
        variant_chgvs: encodeURIComponent('NM_001429.4:c.3069A>G'),
        caller: 'cli'
    }
}) 
```

Note: here, the caller parameter is mandatory as we want to get a JSON object back.

This object looks like:

```
{
  "mobidetails_id": 371078,
  "url": "https://mobidetails.chu-montpellier.fr/api/variant/371078/browser/"
}
```

Then we just need to redirect to the given URL.

If an error occurs, you would receive this type of object:

```
{
  "mobidetails_error": "Hopefully informative error message"
}
```

2. Redirect to the variant URL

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
        url: 'https://mobidetails.chu-montpellier.fr/api/variant/create',
        headers: {'Authorization': 'Bearer YourAPIKeyHere'},
        data: {
            variant_chgvs: encodeURIComponent(variant_hgvs_c),
            caller: 'cli'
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

You can test this method live using the following [JSFiddle](https://jsfiddle.net/vidboda/h4pnyj89/1/). Don't forget to add your API key in the javascript function!





 