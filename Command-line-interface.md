Download and run the latest installer of **PHP Minifier** from the GitHub releases:  
[https://github.com/cedx/php-minifier.net/releases/latest](https://github.com/cedx/php-minifier.net/releases/latest)

Then, in a terminal, invoke the `Belin.PhpMinifier` program to find the instances of an executable command:

```shell
$ Belin.PhpMinifier --help

Description:
  Minify PHP source code by removing comments and whitespace.

Usage:
  Belin.PhpMinifier <input> [<output>] [options]

Arguments:
  <input>   The path to the input directory.
  <output>  The path to the output directory.

Options:
  -?, -h, --help          Show help and usage information
  --version               Show version information
  -b, --binary            The path to the PHP executable. [default: php]
  -e, --extension         The extension of the PHP files to process. [default: php]
  -m, --mode <fast|safe>  The operation mode of the minifier. [default: safe]
  -r, --recursive         Whether to process the input directory recursively.
  -s, --silent            Whether to silence the minifier output.
```

For example:

```shell
Belin.PhpMinifier dotnet
# /usr/bin/dotnet

Belin.PhpMinifier --all dotnet
# /usr/bin/dotnet
# /usr/local/bin/dotnet
```