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



 El usuario root en GNU/Linux es el usuario que tiene acceso y permisos de todo el sistema.
 Los usuarios normales (Usuario No root )no tienen este acceso por razones de seguridad en GNU/Linux

