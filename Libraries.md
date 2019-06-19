### Background

All interaction with GemStone is through a GemStone C Library (GCI), a dynamically loaded library provided by the vendor for various platforms (including Linux, macOS, and Windows). There are between two and four version-specific libraries for each platform. At ~7.5 MB per version per platform, this can add up quickly (Jade has about 100 MB of libraries for Windows). Distributing every possible library is one approach, but seems a bit heavy-weight.

### Options
* As an initial approach, we rely on the user to obtain the libraries and provide a path to them as part of the login parameters.
* We could have the extension download the needed libraries.
* We could provide another extension (e.g., `gemstone-3.5.0`) that provides the required libraries. 
  * Should we have different extensions for each platform?