# Contributing to MagicSmoke

Check the [open issues](https://github.com/After-Byte/MagicSmoke/issues) for
work in progress. For substantial changes, discuss the approach in an issue
or discussion first.

## Start a branch

Click **Fork** on [MagicSmoke](https://github.com/After-Byte/MagicSmoke)
and create a fork under your account. Copy the HTTPS URL from **Code** on
your fork. Replace `YOUR-USERNAME` below with your GitHub username.

```sh
git clone https://github.com/YOUR-USERNAME/MagicSmoke.git
cd MagicSmoke
git switch -c parts/update-hc-sr04
npm ci
```

Use a branch name that describes your change. Run `npm run dev` to open
the workbench locally at <http://localhost:5173>.

## Find or add a part

Each part has a manifest at `parts/<group>/<part-id>/part.json`. Use
lowercase kebab-case for the part folder and match the manifest's `id`
to it. For example, the HC-SR04 sensor lives in
[parts/sensors/hc-sr04/part.json](parts/sensors/hc-sr04/part.json).

| Folder | Manifest category | Example part ID |
| --- | --- | --- |
| `parts/actuators/` | `actuator` | `n20-motor` |
| `parts/drivers/` | `driver` | `tb6612fng` |
| `parts/mcu/` | `mcu` | `arduino-uno-r3` |
| `parts/power/` | `power` | `battery-pack-7v4` |
| `parts/sensors/` | `sensor` | `hc-sr04` |

Start with a similar part and check the [manifest schema](src/parts/schema.ts)
for required fields and pin types. For a new manifest, add its name and
path to `partsToTest` in the [schema tests](test/parts-schema.test.ts).
That list is explicit, so adding the file alone leaves it untested.

## Check and submit

Run `npm test -- test/parts-schema.test.ts` for part changes. Use `npm test`
for the full unit suite and `npm run build` to check TypeScript and build
the app.

Review the diff and commit your changes. Push with `git push -u origin HEAD`,
then open a pull request from your branch to `After-Byte/MagicSmoke:main`.
Link the issue and describe the checks you ran, including any failures.
