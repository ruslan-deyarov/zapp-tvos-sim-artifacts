# zapp-tvos-sim-artifacts

Hosted tvOS simulator app artifacts for QuickBrick e2e CI (CircleCI `tvos_app_url`).

Each release holds `zapp-tvos-sim.zip`: root = `ZappTvOS.app/` (Debug appletvsimulator, QuickBrickXray toolbox, no embedded JS - fetches the Metro bundle at launch) + `index.bundle` (platform=ios dev bundle).

Build recipe: applicaster/tester-army `docs/tvos-simulator-build.md`.

Latest: `https://github.com/ruslan-deyarov/zapp-tvos-sim-artifacts/releases/latest/download/zapp-tvos-sim.zip`
