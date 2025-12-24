Plume utilizes environment variables for the majority of it's configuration. This page aims to be an exhaustive list of supported environment variables and their functions.

#### `APP_DEBUG`

Enable application debugging and display error messages.

> [!DANGER] It is recommended that debug remains OFF unless troubleshooting an issue. Leaving this enabled WILL cause leakage of sensitive server information.

##### Possible Values

##### Default Value |
| ----------------- | ------------- |
| | `false`       |

#### `DATE_FORMAT`

The format used for rendering post publish dates in the application.

Possible values
: See the [PHP `date` format documentation](https://www.php.net/manual/en/function.date.php#refsect1-function.date-parameters) for possible values.

Default value
: `Y-m-d H:i:s`

 *TODO*