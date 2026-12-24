# Terminus · cliente (PÚBLIC)

Instal·lador PowerShell per donar accés de suport remot a un servidor Windows via **Azure Arc** (SSH + RDP en túnel, només surt pel 443). **Repo públic**: genèric, sense dades de cap entorn. Part d'un trio amb `terminus_operador` (públic) i `terminus_admin` (privat; allà és la guia completa).

## Regla d'or
**Mai** IDs d'Azure, tenants, subscripcions, secrets, claus ni noms de clients en aquest repo, ni en codi, ni en exemples, ni en commits, ni en PR. Tot això entra per la línia d'instal·lació (base64) que l'administrador guarda a el gestor de contrasenyes, o es pregunta per pantalla.

## Mapa
- `Terminus.cmd` (s'eleva a administrador) → `Terminus.ps1` (menú: Validar, Instal·lar, Manual, Reparar, Quitar, Netejar, Monitor) · `Terminus.config.ps1` (configuració d'exemple; la real és `Terminus.config.local.ps1`, no es puja).
- Requisits: Windows Server 2016+, PowerShell 5.1. Si ja hi ha un `sshd`, es fa servir tal qual; si no, capacitat de Windows o zip oficial amb SHA256 comprovat.
- La clau pública només val en local (`from="127.0.0.1,::1"`) i només permet redirigir a l'RDP local (`permitopen`).
- El secret del SP s'esborra en acabar (bé o malament), també de l'historial de PowerShell.

## Estat (24-12-2026)
Estable. Últim canvi: el missatge final d'instal·lació remet a `Anadir-Cliente.ps1`. Idioma de docs i missatges: castellà. Detalls a `README.md`.

## Normes de treball (Àlex)
- Català, concís, sense farciment. Si fa una pregunta o un dubte, només respon: no toquis res fins que ho digui.
- Un canvi = una PR. S'ajunta amb *squash* quan el CI és verd (si n'hi ha). No facis deploys: els fa ell.
- Passos de terminal amb `vim` (no `nano`). Codi comentat per blocs.
- Mai contrasenyes, claus ni tokens en codi, notes ni README.
- En acabar una sessió: posa al dia l'**Estat** d'aquest fitxer i afegeix una entrada a `docs/historial.md`.
