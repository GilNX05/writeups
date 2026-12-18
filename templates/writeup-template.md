# NombreMaquina

| | |
|---|---|
| **Plataforma** | DockerLabs |
| **Dificultad** | Muy fácil / Fácil / Medio / Difícil |
| **Autor de la máquina** | |
| **Fecha** | 2026-12-18 |
| **Técnicas** | SQLi, fuerza bruta SSH, SUID... |
| **Herramientas** | nmap, gobuster, hydra... |

## Resumen
Dos o tres líneas: qué vulnerabilidad había y cómo se explotó.

## Despliegue
```bash
unzip maquina.zip
sudo bash auto_deploy.sh maquina.zip
```

## Reconocimiento
```bash
nmap -p- --open -sS --min-rate 5000 -n -Pn 172.17.0.2 -oG allPorts
nmap -sCV -p<puertos> 172.17.0.2 -oN targeted
```
Qué encontraste y qué te llamó la atención.

## Explotación
Paso a paso, explicando por qué elegiste cada camino.

## Escalada de privilegios
Cómo llegaste a root y por qué funcionó.

## Lecciones aprendidas
- Qué aprendí
- Qué haría diferente
- Cómo se mitigaría la vulnerabilidad
