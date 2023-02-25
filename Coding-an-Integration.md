# Integrations
Extend Equalify with integrations.

The best examples of integrations are available in  [/integrations](https://github.com/bbertucc/equalify/tree/main/integrations). 

## Anatomy of an Integration
```
/my_integration
- functions.php
- logo.jpg
```
An integration is comprised of a folder with a name that contains no special characters or spaces (example: `my_integration`). The folder name becomes the integration slug, used by Equalify elsewhere. You must also include a `functions.php` file and a `logo.jpg` file.

### logo.jpg
Logo files must be jpegs. Recommended size: 426px by 240px.

### functions.php
`functions.php` is where Equalify reads the unique features of your integration. 

Every file should include, at a very minimum, markup with a name and a short description of the integration:
```
<?php
/**
 * Name: My Integration
 * Description: A sample integration, short and sweet.
 */
```

## Function Name Endings
Equalify has reserved specific “Function Name Endings” (eg: `_fields`). Function Name Endings tell Equalify how to use a function. For instance, Equalify knows `my_integration_fields()` will define user input fields because the function includes `_fields()` at the end of the function name. Equalify also expects specific output from each function. 

Equalify will return an error if you use the same function name ending twice.

Here is a complete list of function name endings:

### _fields()
The `_fields` name ending is usually used to store unique data your integration uses. This is most often used for API keys. 

If you add `_fields` to the end of a function, Equalify expects the following output:

```
array(

  // These fields are added to the database.
  'db' => [

    // Meta values.
    'meta' => [
      array(
        'name'  => '',
        'value' => ''
      )
    ]

  ]

  // These fields are HTML fields on the settings view.
  'settings' => [

    // Meta settings.
    'meta' => [
       array(
         'name'     => '',
         'label'    => '',
         'type'     => 'text' // HTML field type
       )
     ]

  ]

);
```

Get the value of any field you create using `DataAccess::get_meta_value('field_name');`, replacing `field_id` with the name you created.

### _tags()
Tags filter alerts. You can define tags by adding `_tags` name ending to a function. 

Any tags function must return an array with the following output for each tag:
```
array(
  'slug' => '', // No special characters allowed!
  'title' => '',
  'category' => '', // This is how a tag is grouped.
  'description' => ''
)
```

### _scan_request($url),  _crawl_request($url), and _sitemap_request($url)
These function name endings can tell Equalify to ping an API: `_scan_request($url)`, `_crawl_request($url)`, and `_sitemap_request($url)`. They all require a page URL into the function. 

Any function using those name endings should also include the output in the following format:

```
array(
  'method' => '', // 'POST' or 'GET' are supported.
  'uri'  => '',
  'headers' => [
    'Content-Type' => '', // e.g.- 'application/json'
    'Authorization' => '' // optional.
  ],
  'body' => [

    // Add any body content to pass to uri.

  ]
)
```

### _scan_response(), _crawl_response(), and _sitemap_response()
Response functions turn request data into alerts. Your response function must correspond with a request function. Example: To use `my_integration_scan_response()`, you must have declared `my_integration_scan_request($url)`.

The output should turn a `$data` variable into an array with alerts. All alerts must include the standard alert variables.

Example:
```
$data = array(
  array(
    'error' => 'Missing Alt text.',
    'code'  => '<img src="demo.jpg"/>',
    'section' => 'alt'
  ),
);

$alerts = array();

foreach ($data as $datum){
 $alert =
    array(
      'source' => 'my_integration', // Use integration slug in string.
      'url'    => $page_url,
      'message' => $datum['error'],
      'more_info' => $datum[,
      'tags'      => array($datum['section'])
    )
  );
  $alerts[] = $alert;
}
```