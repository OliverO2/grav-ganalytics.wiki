# Notes on grav-ganalytics

## Resource usage

Here are the elapsed time results for the PHP code checking the default configuration for
* `blockedIps: []` and
* `blockedIpRanges: ["private", "loopback", "link-local"]`

**Results:**
* Intel(R) Core(TM) i5-3570K CPU @ 3.40GHz: 0.000023 s elapsed

Here is a [gist of the code used](https://gist.github.com/OliverO2/28a27d0f6895b8d902c0b93459de1254) to check the timing.
