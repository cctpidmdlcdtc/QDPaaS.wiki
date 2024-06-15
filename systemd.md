Start/stop:

```shell
systemctl start    [service_name]
systemctl stop     [service_name]
systemctl restart  [service_name]
```

Start at system boot:

```shell
systemctl enable  [service_name]
systemctl disable [service_name]
```

Status:

```shell
systemctl status [nombre_del_servicio]
```

Logs:

```shell
journalctl -xefu [nombre_del_servicio]
```