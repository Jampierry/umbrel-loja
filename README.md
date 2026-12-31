# umbrel-loja

Loja comunitária do Umbrel com **atalhos** para apps que já rodam no servidor. Cada app aqui só cria o ícone no painel; o app em si é instalado separadamente.

| Atalho | Porta do app | Porta do atalho |
|---|---|---|
| CasaNVR | 8787 | 8788 |
| Meu Treino | 8093 | 18092 |
| Dimdim | 8443 (HTTPS, Tailscale) | 18094 |

Para usar: no Umbrel, App Store → ⋮ → Community App Stores → adicione `https://github.com/Jampierry/umbrel-loja`.

Se o IP do servidor não for `192.168.1.13`, ajuste `APP_HOST` no `docker-compose.yml` de cada atalho.
