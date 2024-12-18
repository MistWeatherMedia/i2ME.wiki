# Prerequisites

Unless compiling from source, [download the latest release](https://github.com/mewtek/MistWX-i2ME/releases/latest).

In order to run i2ME, you first need to install the [.NET 6.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/6.0).

It is also necessary to obtain a key for The Weather Company's API Endpoints.

## Configuring i2ME

In the root directory of the program, edit the ``config.xml`` file, and set ``<TwcApiKey>`` to your API key. If you haven't changed your routine/priority ports, typically changing the Unit network configuration isn't necessary. The ``<MachineProductConfig>`` key should also be fine by default, unless you wish to generate locations for another unit.