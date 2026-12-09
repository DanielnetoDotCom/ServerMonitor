# ServerMonitor

A small PHP utility that displays Linux CPU, memory, disk and temperature information in a browser, with JSON endpoints for integration.

**Project status:** legacy utility. The repository's last source update was in January 2018; it is retained as an example of earlier work.

## What is included

- [Browser dashboard](index.php)
- [CPU usage](cpu.json.php)
- [Memory usage](memory.json.php)
- [Disk usage](disk.json.php)
- [Temperature](temperature.json.php)
- [PHP implementation](ServerMonitor.php)

## Running it

Use a Linux environment with PHP and a PHP-capable web server. Place the project in a local test web root and open `index.php`. The JSON endpoints can also be consumed by another application. Availability of individual metrics depends on the host.

The former demo is no longer maintained. For current projects, see [Daniel Neto's profile](https://github.com/DanielnetoDotCom), [AVideo](https://github.com/WWBN/AVideo) and [Local Encoder](https://github.com/YPT-ME/Local-Encoder).

## License

[MIT](LICENSE).

