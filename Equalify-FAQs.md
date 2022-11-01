# What is Equalify?

Equalify is a platform to manage website accessibility. We aim to make content accessibility more.. well.. accessible!

The project strives to be:
- **Ethical.** Any issue with the project's ethics can be raised in the repo's [Issues tab](https://github.com/bbertucc/equalify/issues) and treated as a mission-critical bug.
- **Open.** Open Source software inspires others to build ever greater innovations.
- **Accessible.** Our product is designed around WCAG accessibility reporting and enforcement. 
- **Efficient.** Efficiency promotes sustainability. Equalify is built to promote the efficiency of your WebOps. 
- **Collaborative.** Equalify promotes collaboration by cultivating a community of compassion. Everyone is welcome to use and build Equalify!

# How will Equalify sustain itself?

The Open Source version of Equalify is totally free, published under an [AGPL](https://github.com/bbertucc/equalify/blob/main/LICENSE). Folks who need extra support will eventually pay for our managed service, [equalify.app](https://equalify.app). That managed service will sustain the Open Source work on Equalify.

# How do I use Equalify?
To start, [request access](https://equalify.app/#access) to our managed service or download a [latest release](https://github.com/bbertucc/equalify/releases).

Once you are up and running, add a site under the "Sites" tab.
<img width="1316" alt="Screen Shot of the sites tab with an arrow pointing to a new site" src="https://user-images.githubusercontent.com/46652/191291335-0072ed04-7753-4c29-8e35-96652754912f.png">

You can add WordPress sites, an XML sitemap, or a single page.

When your site is added, you can click "Run Scan" under the "Scan" tab.

<img width="1316" alt="Screen shot of a page with a button to run a scan" src="https://user-images.githubusercontent.com/46652/191292123-8f849d64-eff3-469f-b8f0-ead8b7d0379b.png">

Feel free to leave this page while your scan is running. Any errors or updates will be reported on this page.

Any alerts are reported under the "Alerts" tab. 
<img width="1316" alt="Screen shot of a page that list alerts" src="https://user-images.githubusercontent.com/46652/191292919-824682d8-2b4a-4cfe-81b3-368fcde70aae.png">

The "Ignore" button will ignore that alert every time a scan runs.

The "Equalified" tab will display any alerts that you have successfully resolved.

# How do I install Equalify?
Any user can use Equalify now by signing up for [the Equalify service](at https://equalify.app/).

If you would rather host your own version, your host must be configured with PHP version 8.1.1 or greater and MySQL version 5.7 or greater installed.

Once your host is set up, download Equalify's [latest release](https://github.com/bbertucc/equalify/releases), then rename `sample-config.php` to `config.php`.

`config.php` requires several updates within the file.

First, you will need to configure your database. All the database information should be available from your host. Note: You will need to have access to the MySQL socket in order to run the scan.

You should also configure the path to where PHP is installed on your host. That information is usually accessible via [phpinfo](https://www.php.net/manual/en/function.phpinfo.php).

The final variable that's required is 'wave_key'. [Signup for the WAVE API](https://wave.webaim.org/api/) to get your WAVE key. WAVE currently gives you 100 free credits to try Equalify. NOTE: You do not need a WAVE key if you use at [the Equalify service](https://equalify.app/).

Additional config items, like 'page_limit' and 'scan_timeout' are optional.

## Troubleshooting Errors
Once your `config.php` is set up, Equalify should run normally.

Many installation errors occur when PHP 8.1.1 or greater is not installed. You should also make sure 'PHP_PATH' and 'DB_SOCKET' in config.php are pointed to the right path on your server.

Users unfamiliar with running local PHP apps should use [the Equalify service](at https://equalify.app/). You can also follow instructions on how to set up a local environment with [ddev](https://ddev.com/), detailed in [comments by kreyen](https://github.com/bbertucc/equalify/issues/40#issuecomment-1256343020).

# Where can I get more help?

Feel free to post bugs, feature requests, or questions to our repo's [Issues](https://github.com/bbertucc/equalify/issues) page.

Your feedback helps us Equalify the web.

Thanks!
