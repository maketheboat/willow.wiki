Format: {_ String _}

i18n are strings which need to be translated via gettext

In the following simple example the string {_ string _} is defined, and when the markup is parsed, the string is passed to gettext via the WordPress function __() - https://developer.wordpress.org/reference/functions/__/

<h1>{_ Page Title _}</h1>

The data returned is modified using the WordPress __() function, so the string passed is made available for translation via gettext callbacks.