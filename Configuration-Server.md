## Description
Build an API endpoint which could return configuration parameters based on different services and different environments.


## There are 2 way to load your configuration:
* The configuration service loads from your local file system.
   * Search Location is defined by an absolute path.
   * Search Location is defined by a relative path with classpath.
* The configuration service loads from a git repository.