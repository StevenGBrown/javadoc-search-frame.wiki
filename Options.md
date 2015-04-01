#summary Options that can be configured to change the behaviour of the script.

To access the Options page, open a Javadoc page with the javadoc-search-frame script enabled. Click on the Options link underneath the search field.

If running the Google Chrome Extension, the Options page can also be opened via `chrome://extensions`.

Options:
| **auto\_open** | Automatically open the first package or class in the list after each search or wait for the Enter key to be pressed. |
|:---------------|:---------------------------------------------------------------------------------------------------------------------|
| **hide\_package\_frame** | If the package frame is not hidden, only the classes list can be searched. |
| **class\_menu** | Menu displayed when pressing the `@` key if a class if currently displayed at the top of the search list. See the _Configuring the menu options_ section for more information. |
| **package\_menu** | Menu displayed when pressing the `@` key if a package is currently displayed at the top of the search list. See the _Configuring the menu options_ section for more information. |

# Configuring the menu options #

The `class_menu` and `package_menu` options are specified in the format:

@_mnemonic_:_label_ -> _url_

See the default values of these options for an example. The URL can contain alises which are replaced with information about the selected package, class or method:

| `##CLASS_NAME##` | The name of the class currently displayed at the top of the search list. |
|:-----------------|:-------------------------------------------------------------------------|
| `##PACKAGE_NAME##` | The name of the package currently displayed at the top of the search list or the package containing the class currently displayed at the top of the search list. |
| `##PACKAGE_PATH##` | The name of the package currently displayed at the top of the search list with period characters (`.`) replaced with forward slash characters (`/`). |
| `##MEMBER_NAME##` | In class member search mode, the name of the class member currently displayed at the top of the search list. `##METHOD_NAME##` and `##FIELD_NAME##` are also recognised. |