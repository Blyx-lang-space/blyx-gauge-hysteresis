# Gauge Hysteresis

![European bee-eater](vendor/gauge_hysteresis/assets/logo.png)

Raise and clear a flood-gauge advisory with a lower reset band using integer level units.

Maps, environment and scientific acquisition · framework · 0.1.3

Framework bird: European bee-eater.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-gauge-hysteresis](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-gauge-hysteresis.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-gauge-hysteresis)

## Drive the workflow

Start with `gauge_hysteresis_start()`. For each event call `gauge_hysteresis_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `gauge_hysteresis_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `gauge_hysteresis_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | set | x>=2 | watching | set_rise_level | x |
| watching | level | x>=r | high | announce_high | r |
| watching | level | x<r | watching | record_normal | r |
| high | level | x+2<=r | watching | announce_clear | r |
| high | level | x+2>r | high | retain_advisory | r |

Phase IDs in order from zero: idle, watching, high.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- set 12 level 12 level 11 level 10
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo gauge_hysteresis@0.1.2
blyxc native-run gauge_hysteresis-demo/main.blyx
```

Install with `nest add gauge_hysteresis@0.1.2` and import `vendor::gauge_hysteresis::gauge_hysteresis`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/gauge_hysteresis/verify_install.blyx
```

On success it prints `gauge_hysteresis: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 13 checks from your own Blyx test program, import `vendor::gauge_hysteresis::verification` and call `gauge_hysteresis_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `gauge_hysteresis_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::gauge_hysteresis::batch`. Pass the current state, an event list and a parallel numeric vector to `gauge_hysteresis_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `gauge_hysteresis_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/gauge_hysteresis/batch_example.blyx` from an extracted Nest package. It accepts the `set` event, stops at an unknown event and resumes from the checkpoint through `level`. The final command is `announce_clear`.
