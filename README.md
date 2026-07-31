# Clúster de 3 nodos con /home compartido (NFS) — Vagrant + VirtualBox + Ansible

Este proyecto levanta un clúster de 3 máquinas virtuales (1 master + 2 workers) usando **Vagrant** y **VirtualBox**, y las configura automáticamente con **Ansible** para compartir el directorio `/home` entre todos los nodos mediante **NFS**.

## ¿Qué hace este proyecto?

- Crea 3 VMs con Ubuntu 24.04 (`bento/ubuntu-24.04`), conectadas en una red privada.
- `node1` actúa como **master**: instala y configura un servidor NFS que exporta `/home`.
- `node2` y `node3` actúan como **workers**: instalan el cliente NFS y montan el `/home` del master, quedando así con el mismo directorio compartido.
- Toda la configuración (paquetes, exportación NFS, montaje, `/etc/hosts`) se aplica automáticamente vía Ansible al hacer `vagrant up` o `vagrant provision` — no requiere pasos manuales.

## Arquitectura

| Nodo  | Rol    | IP privada       | Recursos          |
|-------|--------|------------------|--------------------|
| node1 | master | 192.168.56.10    | 2 CPU / 2048 MB    |
| node2 | worker | 192.168.56.11    | 1 CPU / 1536 MB    |
| node3 | worker | 192.168.56.12    | 1 CPU / 1536 MB    |

El master exporta `/home` por NFS a toda la subred `192.168.56.0/24`. Los workers montan ese `/home` en su propio `/home`, quedando sincronizado en tiempo real entre las 3 máquinas.

## Estructura del repositorio

```
.
├── Vagrantfile              # Define las 3 VMs y dispara el provisioning con Ansible
├── playbooks/
│   ├── site.yml             # Playbook orquestador (importa master.yml y worker.yml)
│   ├── master.yml           # Instala y configura el servidor NFS en node1
│   └── worker.yml           # Instala el cliente NFS y monta /home en node2 y node3
├── .gitignore
└── README.md
```

## Requisitos previos

Antes de clonar y correr este proyecto, necesitas tener instalado en tu máquina:

- [VirtualBox](https://www.virtualbox.org/) (7.x recomendado)
- [Vagrant](https://www.vagrantup.com/) (2.4.x o superior)
- [Ansible](https://docs.ansible.com/) instalado en el **host** (no en las VMs)

Verifica las versiones:

```bash
vagrant --version
VBoxManage --version
ansible --version
```

> **Nota (Apple Silicon / ARM):** el box usado (`bento/ubuntu-24.04`) tiene soporte para arquitecturas ARM, por lo que este proyecto funciona tanto en Mac Intel como Apple Silicon (M1/M2/M3).

## Cómo correrlo (después de clonar el repo)

**1. Clona el repositorio y entra a la carpeta:**

```bash
git clone <URL-de-este-repositorio>
cd <nombre-de-la-carpeta>
```

**2. Levanta las 3 VMs:**

```bash
vagrant up
```

Esto va a:
1. Descargar el box `bento/ubuntu-24.04` (si no lo tienes ya en caché).
2. Crear y arrancar `node1`, `node2` y `node3`.
3. Al terminar de arrancar la última VM, ejecutar automáticamente el playbook de Ansible (`playbooks/site.yml`) sobre las 3 máquinas.

Este proceso puede tardar varios minutos la primera vez (descarga del box + instalación de paquetes NFS).

**3. Verifica que todo quedó bien:**

```bash
vagrant status
```

Las 3 VMs deben aparecer como `running`.

## Verificación manual del /home compartido

Entra al master y crea un archivo de prueba:

```bash
vagrant ssh node1
echo "hola desde node1" > /home/vagrant/prueba.txt
exit
```

Entra a un worker y confirma que el archivo aparece:

```bash
vagrant ssh node2
cat /home/vagrant/prueba.txt
exit
```

Si ves el contenido del archivo, el `/home` compartido por NFS está funcionando correctamente.

## Comandos útiles

| Comando | Qué hace |
|---|---|
| `vagrant up` | Crea y arranca todas las VMs, corre el provisioning |
| `vagrant halt` | Apaga todas las VMs sin destruirlas |
| `vagrant reload` | Reinicia las VMs (útil tras cambios en el Vagrantfile) |
| `vagrant provision` | Vuelve a correr los playbooks de Ansible sin recrear las VMs |
| `vagrant ssh <nombre>` | Entra por SSH a una VM específica (`node1`, `node2`, `node3`) |
| `vagrant destroy -f` | Elimina todas las VMs por completo |
| `vagrant status` | Muestra el estado actual de cada VM |

## Solución de problemas

**El playbook no encuentra `site.yml`:**
Verifica que la ruta en el `Vagrantfile` (`ansible.playbook = "playbooks/site.yml"`) coincida exactamente con el nombre real del archivo en `playbooks/`.

**El montaje NFS no aparece en los workers:**
```bash
vagrant ssh node1
sudo systemctl status nfs-kernel-server
sudo exportfs -v
```
Si el servicio no está activo, corre `vagrant provision` de nuevo. Desde un worker puedes probar la conexión NFS manualmente con:
```bash
showmount -e 192.168.56.10
```

**Una VM se queda en estado `paused`:**
Suele deberse a falta de RAM disponible en el host al correr las 3 VMs simultáneamente. Reanuda con:
```bash
vagrant resume <nombre-de-la-vm>
```
Si el problema persiste, reduce la memoria asignada a cada VM en el `Vagrantfile` (parámetro `memory` en el hash `NODES`).

## Notas técnicas

- El módulo `mount` de Ansible en `worker.yml` no solo monta `/home` al momento del provisioning, sino que también persiste la configuración en `/etc/fstab`, por lo que el montaje sobrevive a reinicios (`vagrant reload`).
- La tarea `wait_for` en `worker.yml` espera activamente a que el puerto NFS (2049) del master esté disponible antes de intentar montar, evitando errores de conexión por condiciones de carrera durante el arranque simultáneo de las VMs.
