# Máquina Extraviado

#### OS: Linux
#### Tier: Easy
#### IP de ejemplo: 172.17.0.2

## Reconocimiento
comenzamos realizando un escaneo de puertos por tcp con `nmap`:
```
sudo nmap -sS -p- --open --min-rate 5000 -vvv -Pn -n 172.17.0.2
```
```
PORT   STATE SERVICE REASON
22/tcp open  ssh     syn-ack ttl 64
80/tcp open  http    syn-ack ttl 64
```

puerto 22 (SSH) y 80, alojando una web. Al entrar vemos lo siguiente:

![imagen](assets/extra-front.png)

es la página por defecto de apache2. 

antes de ponernos a hacer fuzzing, podemos observar un comentario extraño en la parte de abajo

![imagen](assets/extra-64.png)

## Initial Infiltration

```
#...........................................ZGFuaWVsYQ== : Zm9jYXJvamE=
```

parece una cadena en base64, con dos partes. Decodifiquémoslas por separado
```
❯ echo -n ZGFuaWVsYQ== | base64 -d
daniela 
```
```
❯ echo -n Zm9jYXJvamE= | base64 -d
focaroja
```

lo cual nos dejaría con la siguiente cadena: `daniela:focaroja`

intentemos acceder con las credenciales obtenidas por ssh

>recordad usar el comando ssh-keygen -f '/home/your_user/.ssh/known_hosts' -R '172.17.0.2' para evitar problemas de "REMOTE HOST IDENTIFICATION HAS CHANGED!"

y efectivamente entramos
```
daniela@83211740572b:~$ id
uid=1002(daniela) gid=1002(daniela) groups=1002(daniela),100(users)
```

en /home/daniela hay un directorio visible: Desktop. Dentro de este hay un archivo `nota`
```
Daniela no recuerdo donde guarde la password de root, si la encuentras me dices.
```

## Lateral movement
parece que va a haber credenciales por aquí. Si listamos archivos ocultos en /home/daniela vemos un directorio `.secreto`, que contiene la contraseña del usuario `diego`
```
daniela@83211740572b:~/.secreto$ cat passdiego 
YmFsbGVuYW5lZ3Jh
```
sin embargo al tratar de usarla directamente nos da error, y tampoco funciona para root

```
daniela@83211740572b:~/.secreto$ su diego
Password: 
su: Authentication failure
daniela@83211740572b:~/.secreto$ su root
Password: 
su: Authentication failure
```
quizás esta cadena esté también encodeada, probemos a decodearla
```
❯ echo "YmFsbGVuYW5lZ3Jh" | base64 -d
ballenanegra
```

ahora su diego sí funciona, pues ya es la contraseña en texto plano


## Privilege Escalation

ya como diego vamos a nuestra home (/home/diego) y vemos el primer archivo visible: pass
```
diego@83211740572b:~$ cat pass 
donde estara? 
```
volvemos a listar archivos ocultos, y una carpeta vuelve a llamar la atención
```
diego@83211740572b:~$ ls -la
total 36
drwxr-x--- 1 diego diego 4096 Jan  9  2025 .
drwxr-xr-x 1 root  root  4096 Jan  9  2025 ..
-rw-r--r-- 1 diego diego  233 Jan  9  2025 .bash_logout
-rw-r--r-- 1 diego diego 3771 Jan  9  2025 .bashrc
drwxrwxr-x 1 diego diego 4096 Jan  9  2025 .local
drwxrwxr-x 1 diego diego 4096 Jan 11  2025 .passroot <-------------
-rw-r--r-- 1 diego diego  807 Jan  9  2025 .profile
-rw-rw-r-- 1 diego diego   15 Jan  9  2025 pass
```
dentro de .passroot vemos el archivo .pass, que vuelve a estar encodeado. 
```
❯ echo "YWNhdGFtcG9jb2VzdGE=" | base64 -d
acatampocoesta
```
pero vemos que no es la contraseña correcta de root.

seguimos investigando en ~/.local/share como diego, y vemos un archivo extraño cuyo creador es root
```
-rw-r--r-- 1 root  root   319 Jan 11  2025 .-
```
tenemos permiso de lectura, veámoslo

```
password de root

En un mundo de hielo, me muevo sin prisa,
con un pelaje que brilla, como la brisa.
No soy un rey, pero en cuentos soy fiel,
de un color inusual, como el cielo y el mar
tambien.
Soy amigo de los ni~nos, en historias de
ensue~no.
Quien soy, que en el frio encuentro mi due~no?
```
es una adivinanza, habla de "en un mundo de hielo" y "de un color inusual". Además, si seguimos la "política de contraseñas" de esta máquina (ballenanegra, focaroja) podemos deducir que la ontraseña es osoazul
```
diego@83211740572b:~$ su root
Password: 
root@83211740572b:~# id
uid=0(root) gid=0(root) groups=0(root)
```


#### Resumen: base64, ls -la

