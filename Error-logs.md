Lute writes logs to various locations, depending on your setup.

# Lute logs, in `var/log`

These files can be large, so don't try to open them directly.  Instead use something like `tail`:

`tail var/log/dev.log`, `tail var/log/prod.log`

For Windows, use Powershell:

`Get-Content var/log/dev.log -Wait -Tail 30`
