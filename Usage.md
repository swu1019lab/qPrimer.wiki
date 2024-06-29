![graphical_abstract-2](https://github.com/swu1019lab/qPrimer/assets/108250874/75254998-b1e8-4cf0-9842-6cba3b6dc26f)

```shell
# Display help information
qPrimer --help
```

```shell
usage: qPrimer [-h] [--log_file LOG_FILE] [--out_name OUT_NAME] {design,annotate,check,visualize} ...

Run qPrimer package.

positional arguments:
  {design,annotate,check,visualize}
                        Specify the module to run
    design              Run design module
    annotate            Run annotate module
    check               Run check module
    visualize           Run visualize module

optional arguments:
  -h, --help            show this help message and exit
  --log_file LOG_FILE   Path to the log file
  --out_name OUT_NAME   Prefix name of the output file
```

Each module is invoked with the `qPrimer <command> [options]` syntax. Please use the sidebar to navigate to more detailed documentation for each module.