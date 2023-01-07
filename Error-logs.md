Lute writes logs to various locations, depending on your setup.

# Lute logs, in `var/log`

These files can be large, so don't try to open them directly.  Instead use something like `tail`:

`tail var/log/dev.log`, `tail var/log/prod.log`

For Windows, use Powershell:

`Get-Content var/log/dev.log -Wait -Tail 30`

# Apache log files

If the Lute logs aren't sufficient, check your Apache log files, which are configured in your Apache `httpd.conf` file (configured during installation).  e.g., for my mac, I have:

```
ErrorLog "/usr/local/var/log/httpd/error_log"
```


