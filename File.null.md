The `File.null` method returns the null device (bitbucket) for your particular system.

```
# Examples:

# MS Windows

File.null # => 'NUL'

# Linux (and most Unixy operating systems)

File.null # => '/dev/null'
```

Note that this method is no longer necessary since more recent versions of Ruby now have the `IO::NULL` constant.