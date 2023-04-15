Use the following commands in Terminal/Shell/whatever command line:

# Using Docker

```
$ cd /path/to/your/Lute

# Build the image/environment:
$ docker compose build

# Run it
$ docker compose up -d
```

In your web browser, open http://localhost:8000

When you're done using it:

```
$ cd /path/to/your/Lute
$ docker compose stop
```

# Not using Docker

```
$ cd /path/to/your/Lute
$ cd public

$ # start the PHP built-in web server
$ php -S localhost:9999
```

In your web browser, open http://localhost:9999

When you're done, go back to your terminal window, and `Ctrl-C` will kill the PHP server.
