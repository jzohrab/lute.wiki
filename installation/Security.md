**This will be added in release 2.0.1**

Lute doesn't have any security or user authentication, because during development I figured that users would be running it from a private folder on their personal machines.  For some people, that might not be good enough.

# Add security

You can add HTTP Basic Authentication to your Lute installation as follows:

1. Change "security: false" to "security: true" in config/packages/security.yaml

2. Add keys to your `.env` file

```
# ---------------------
# Security

LOGIN_USERNAME=yourusername
LOGIN_PASSWORD=yourpassword
```

Use whatever username and password you want.


# Notes

* This is (obviously) quite simple security - if anyone can access the box with the installation, they'll see the information in plaintext. :-)
* There is no log out button on the browser, so you might want to use incognito window every time you log in, so the creds aren't stored in the browser.
* If you use docker, you'll need to `docker compose stop; docker compose start` after editing the .env file.

_Thanks to 99MengXin for the notes in [GitHub issue 27](https://github.com/jzohrab/lute/issues/27)._