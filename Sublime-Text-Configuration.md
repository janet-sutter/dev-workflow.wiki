## Install sublime text

https://sublime.wbond.net/installation#st3

## Install recommended packages

Preferences > Package settings > Package control  > Settings user
<pre>
{
   "installed_packages":
   [
      "BracketHighlighter",
      "Emmet",
      "Git",
      "GitGutter",
      "JsFormat",
      "SideBarEnhancements",
      "Solarized Color Scheme",
      "SublimeLinter-jshint",
      "Theme - Spacegray"
   ],
   "repositories":
   [## 
      "https://github.com/jdc0589/JsFormat"
   ]
}
</pre>

## Config Beautifier Settings

Preferences > Package Settings > JSFormat > Settings User
<pre>
{
    // exposed jsbeautifier options
    "indent_with_tabs": false,
    "preserve_newlines": true,
    "max_preserve_newlines": 4,
    "space_in_paren": false,
    "jslint_happy": true,
    "brace_style": "collapse",
    "keep_array_indentation": false,
    "keep_function_indentation": false,
    "eval_code": false,
    "unescape_strings": false,
    "break_chained_methods": false,
    "e4x": false,
    "wrap_line_length": 0,
    "indent_char": " ",
    "indent_size": 4,

    // jsformat options
    "format_on_save": true,
    "jsbeautifyrc_files": false,
    "translate_tabs_to_spaces": true
}
</pre>