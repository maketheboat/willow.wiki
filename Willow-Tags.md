All Willow tags include an opening and closing pair, starting and ending with a curly bracket and one other character, as follows:

* {{ variable }}
* {~ willow ~}
* {+ argument +}
* {@ loop @}
* {: scope :}
* {% php_function %}
* {# php_variable #}
* {> partial <}
* {! comment !}

The only additional tag available currently is the flag tag, which is composed of an opening and closing square bracket:

[ flag ]

Flags are placed within other Willow tags to control the format and usage of returned data.