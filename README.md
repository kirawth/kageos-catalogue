# KageOS app catalogue

Apps that [KageOS](https://github.com/kirawth/kageos) installs with one
click. Each app is a plain Docker Compose file in `apps/<id>/compose.yaml`
and an entry in `catalogue.json`.

## Adding an app

1. Add `apps/<id>/compose.yaml`. Pin every image to a version tag, never
   `latest`; keep data in named volumes; add a health check to databases
   other services wait for.
2. Use `${PORT}` for the web port and `${NAME}` for every setting the
   person chooses or KageOS generates. Bind ports that should not be public
   to `127.0.0.1`.
3. Add an entry to `catalogue.json`:

   | Field | Meaning |
   |---|---|
   | `id` | The folder name and default project name: lower case, digits, dashes. |
   | `name`, `description`, `website`, `category` | Shown in KageOS. |
   | `compose` | Path of the Compose file. |
   | `port` | The variable, default and label of the main port; `local` if it binds to 127.0.0.1. |
   | `variables` | Each setting: `name`, `label`, and a `default`, or `generate` as `password` or `secret`. |
   | `notes` | What to do after the app starts. |

4. Check the file with `docker compose config` and run it once.

KageOS shows the Compose file before installing, checks it with the Compose
parser, and warns about privileged containers, host networking and mounts
of system folders. Templates that need those are not accepted here.

## Licence

The templates are released under the [MIT licence](LICENSE). Each app keeps
its own licence.
