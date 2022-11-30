# Axe Web Service "How-To"
Equalify uses [axe-core](https://github.com/dequelabs/axe-core) to generate WCAG 2.1 compliance errors. This guide will show you how to set up your axe web service and integrate it with Equalify.

## Requirements
- SSL Certificate ([how to install](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-20-04)) is required for Guzzle to run.

## Steps on Digital Ocean (and most Linux machines)
Assuming you have setup a linux web server..
1. [Install node and npm](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04).
2. [Install Selenium and dependencies](https://towardsdatascience.com/how-to-setup-selenium-on-a-linux-vm-cd19ee47d922) - note: when installing chromdriver, you'll need to install the [latest version](https://chromedriver.chromium.org/downloads)
3. [Install axe-cli](https://www.npmjs.com/package/@axe-core/cli).
4. Add [axe-equalify](https://github.com/bbertucc/axe-equalify) wherever you want to run the web service.
5. Run `[yourdomain]/?url=[yoururl]`, replacing `[yourdomain]` and `[yoururl]`. You should see an output of axe.

## Some steps to fix errors
- axe-core kept saying that I had the wrong version of chromedriver installed. I had the correct version. I had to add the flag `--chromedriver-path /usr/local/bin/chromedriver` to the axe-core call.
- axe-core had an error related to the chromedriver sanbox settings. I had to add `--chrome-options="no-sandbox` to the axe-core call.