## Configurar sudo

```
$ su

# apt-get install sudo

# usermod -a -G sudo $USER

# groups $USER
```
$USER ,Tiene que ser igual al usuario , el cual desea que tenga 
permisos de administrador , es decir pueda ejecutar acciones con `sudo`


saber el usuario acual

```
$ echo $USER

```


"ahora podras usar sudo"


usuario no root ( es el usuario que aparece $ ese simbolo en la Terminal )
y el Usuario root ( aparece ese simbolos # en la Terminal )
