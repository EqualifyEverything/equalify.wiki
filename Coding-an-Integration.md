# Integrations
Extend Equalify with integrations.

The best examples of integrations are available in  [/integrations](https://github.com/bbertucc/equalify/tree/main/integrations). Use those existing integrations for inspiration when building your own integration.

## Anatomy of an Integration
```
/my_integration
- functions.php
- logo.jpg
```
An integration is comprised of a folder with a name that contains no special characters or spaces (example: `my_integration`). Equalify will use the folder name to reference the integration. You must also include a `functions.php` file and a `logo.jpg` file.

### logo.jpg
Logo files must be jpegs. Recommended size: 426px by 240px.

### functions.php
`functions.php` is where Equalify reads the unique features of your integration. 

Every file should include, at a very minimum, markup with a name and a short description of the integration:
```
<?php
/**
 * Name: WAVE
 * Description: Links to WCAG 2.1 page reports.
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
Response functions turn request data into alerts. Your response function must correspond with a request function. Example: To have a response function named `my_integration_scan_response()` you must have declared `myintegration_scan_request($ must have a request function with the same name as your response function for this named function to work properly. `_scan_response()` is 

The output should use a `$data` variable, which will be the response from any `.._request()` function you created. **NOTE:
```

```

## Coding an Integration

Learn about integrations by coding your own integration.

### 1. Create a folder and `functions.php`.
Let's create a folder called `my_integration`. 

Equalify uses the folder name to reference the integration. 

In the folder, we'll add a `functions.php` file. 

When the integration is activated, Equalify will run the code in `functions.php`.

The file also requires the following markup:

```
<?php
/**
 * Name: My Integration
 * Description: A very short description.
 */
```

### 2. Adding alerts.
Equalify's alert process triggers any functions that end with the name `_alerts`.

Every alert function must return an array with `source`, `url`, and `message` attributes.

Here's a very basic alert function:
```
my_integration_alerts(){
  return array(
     array(
       'source' => 'my_integration',
       'url' => 'test.com',
       'message' => 'This is only a test.'
     ),
     array(
       'source' => 'my_integration',
       'url' => 'test2.com',
       'message' => 'This is another test.'
     )
  )
}
```
Now, if you run Equalify's scan you should see those two test integrations.

Equalify also allows you to use variables from its scan: `$response_body`, which is a response from when Equalify pings any URL web service in your integration, and `$page_url`, which is the url of the page being scanned when your integration is pinging.

Let's use `$page_url` to make our alerts more dynamic:
```
my_integration_alerts($page_url){
  return array(
     array(
       'source' => 'my_integration',
       'url' => $page_url,
       'message' => 'This is only a test.'
     ),
     array(
       'source' => 'my_integration',
       'url' => $page_url,
       'message' => 'This is another test.'
     )
  )
}
```
Now, when we run the scan, we should see the url of whatever page is being scanned reported.

### 3. Pinging a web service.
You can ping a web service with your integration by adding a function that ends with `_urls`. Again you can pass our global variables through the function to push information from the scan.

For instance, let's ping the WAVE web service. We'll use the `$page_url` being scanned:
```
function wave_urls($page_url) {
    return 'https://wave.webaim.org/api/request?key='.DataAccess::get_meta_value('wave_key').'&url='.$page_url.'&reporttype=4';
}
```
That function also introduces another global Equalify function, `DataAccess::get_meta_value()`. Integrations can use any functions from the [db model](https://github.com/bbertucc/equalify/blob/main/models/db.php).

Once we've pinged our web service, we can use any response with the `$response_body` variable. 

Checkout how we've created a loop from the WAVE response body in our [WAVE integration](https://github.com/bbertucc/equalify/blob/main/integrations/wave/functions.php).

### 4. Creating Custom Tags
Integrations can create custom tags that users can filter with. You can register a function that creates new tags by adding `_tags` to a function's name in your `functions.php`. 

In our [WAVE integration](https://github.com/bbertucc/equalify/blob/main/integrations/wave/functions.php), for instance, we're creating tags that are defined in a JSON file.

Tag functions must return an array with `slug`, `title`, `category`, and `description` for each tag.

Here's a very basic tag function example:
```
function my_integration_tags(){
  return array(
    array(
      'slug' => 'test',
      'title' => 'test title',
      'category' => 'test',
      'description' => 'this is a test'
    )
  )
}
```
Note: `category` is the title that will group multiple tags when a user is creating a new report.

### 5. Integration Settings Page
Sometimes an integration needs custom settings.

For instance, [WAVE](https://github.com/bbertucc/equalify/blob/main/integrations/wave/functions.php) needs a setting where users can add an API key.

You can create your settings fields by adding `_fields` to a function's name.

The function will need to return DB values where you want the fields to save (we recommend you save to the meta table) and the type of fields you want on a settings page.

Here's an example that adds a text setting field:
```
function my_integration_fields(){

    $fields = array(
        
        // These fields are added to the database.
        'db' => [

                // Meta values.
                'meta' => [
                    array(
                        'name'     => 'sample_field',
                        'value'     => '',
                    )
                ]
            
        ],

        // These fields are HTML fields on the settings view.
        'settings' => [

            // Meta settings.
            'meta' => [
                array(
                    'name'     => 'sample_field',
                    'label'    => 'Sample field',
                    'type'     => 'text',
                )
            ]

        ]

    );

    // Return fields
    return $fields;

}
```

### 6. Activate Integration and Add Logo
With your integration coded, all you are left to do is add a logo and activate the integration. Logos must be named `logo.jpg`. We recommend you the logo is sized to 426px × 240px.