# Backup and Logging

## Backup

All tokens and their objects are stored in the directory specified by `softhsm2.conf`. To back up your tokens, simply copy this directory to a safe location.

## Restore

To restore, copy the backup directory back to the location specified in your configuration file.

## Logging

- Log information is sent to syslog (Linux/macOS) or the Windows event log (Windows).
- The log level is set in the configuration file.
- Each log event includes the source file name and line number for easier troubleshooting.
