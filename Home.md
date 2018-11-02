Welcome to the recipes wiki!

====================================

# Ver política por defecto del firewall UFW en Ubuntu.

`# ufw status verbose`

La salida nos indicará las políticas por defecto. Veamos el ejemplo.

```php
# ufw status verbose

Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
```

En la línea **Default** vemos que por defecto se deniega el acceso a todo el tráfico entrante `deny (incoming)` o que incorpore reglas de redirección `deny (routed)`. Para el tráfico saliente (desde el servidor) permitimos todo el tráfico `allow (outgoing)`.

