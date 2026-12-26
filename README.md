# asus-gpu

Script para encender o apagar la gráfica NVIDIA desde Linux en el
**ASUS Vivobook 16 V3607VU**, y ajustar a la vez el perfil de energía.

Resuelve este caso: se activa el modo Eco en Windows, el firmware lo recuerda y
la NVIDIA desaparece en Linux (`lspci` no la muestra). `asusctl` no puede
encenderla porque en este modelo el kernel no expone `dgpu_disable`.

## Equipos probados

| Equipo | Placa | BIOS | GPU | Sistema | Kernel | asusctl |
|---|---|---|---|---|---|---|
| ASUS Vivobook 16 V3607VU | V3607VU | V3607VU.305 | Intel Raptor Lake-P + RTX 4050 Laptop (`10de:28a1`) | Fedora 45 Workstation, GNOME (Wayland) | 7.2.11 y 7.3.11 | 6.5.0 |

Qué se ha probado en ese equipo (26 de diciembre de 2026):

| Prueba | Resultado |
|---|---|
| `estado` con la NVIDIA apagada | Funciona (kernel 7.2.11) |
| `estado` con la NVIDIA encendida | Funciona (kernel 7.3.11) |
| `hibrido` partiendo de eco | Funciona (kernel 7.3.11). La tarjeta apareció en PCI al momento, pero `nouveau` no la usó hasta reiniciar |
| `rendimiento` | Solo simulado, pendiente en equipo real |
| `eco` (apagar la NVIDIA) | Solo simulado, pendiente en equipo real |
| Con el driver privativo de NVIDIA | Sin probar |

El script se niega a funcionar en cualquier placa que no sea `V3607VU`.

## Requisitos

- Módulo `asus_nb_wmi` cargado y debugfs disponible. Con Secure Boot activo, el
  kernel puede bloquear debugfs; se probó con Secure Boot desactivado.
- [`asusctl`](https://github.com/OpenGamingCollective/asusctl) para los perfiles de energía.
- `sudo`.

## Instalación

```bash
sudo install -o root -g root -m 755 asus-gpu /usr/local/bin/asus-gpu
```

## Uso

```bash
asus-gpu <modo> [--reiniciar]
```

| Modo | NVIDIA | Perfil (corriente y batería) |
|---|---|---|
| `eco` | Apagada | Quiet |
| `hibrido` | Encendida | Balanced |
| `rendimiento` | Encendida | Performance |
| `estado` | No cambia nada | No cambia nada |

`hibrido` y `rendimiento` solo se diferencian en el perfil de energía: el kernel
no detecta un MUX en este modelo, así que no hay modo "solo NVIDIA".

## Advertencias

- **Úsalo bajo tu responsabilidad.** Escribe en el firmware mediante una
  interfaz de depuración del kernel.
- **En eco no funciona el HDMI**, porque está conectado a la NVIDIA.
- **Pasar a eco con la NVIDIA en uso puede congelar la sesión.** Guarda tu
  trabajo y desconecta el HDMI antes. El script pide confirmación.
- **El modo se comparte con Windows.** Se guarda en el firmware, así que si
  dejas eco en Linux, Windows también arrancará sin la NVIDIA, y al revés.

## Cómo funciona

El firmware controla la NVIDIA con el identificador WMI `0x00090120`, en lugar
del habitual `0x00090020`. El script lo usa a través de
`/sys/kernel/debug/asus-nb-wmi`:

| Valor | NVIDIA | Respuesta al leer |
|---|---|---|
| `0` | Encendida | `0x10000` |
| `1` | Apagada | `0x10001` |

Si la respuesta es cualquier otra, el script se detiene sin escribir nada.

Hay un [parche del kernel](https://patch.msgid.link/20260925144229.3693-4-denis.benato@linux.dev)
que añade este identificador a `dgpu_disable`. Cuando llegue a tu kernel,
este script debería dejar de ser necesario:

```bash
asusctl armoury list    # comprueba si aparece dgpu_disable
```

## Añadir otro equipo

No quites la comprobación de placa sin verificar antes que tu firmware responde
`0x10000` o `0x10001`. Esto solo lee, no cambia nada:

```bash
cat /sys/class/dmi/id/board_name
sudo sh -c 'cd /sys/kernel/debug/asus-nb-wmi && echo 0x00090120 > dev_id && cat dsts'
```

No leas el archivo `devs` de esa carpeta: leerlo ejecuta una escritura en el firmware.
