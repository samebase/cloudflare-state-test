# Alchemy state on a GitHub branch

An example app that [Alchemy v2](https://alchemy.run) deploys, with its Alchemy state in this
repository, on the branch
[`alchemy-state-store`](https://github.com/samebase/cloudflare-state-test/tree/alchemy-state-store).
GitHub Actions writes state with its own `GITHUB_TOKEN`. Alchemy encrypts secrets before they
reach GitHub. You need a repository secret for the passphrase and no separate storage service.

[Live site](https://elated-clam-974.convex.site) ·
[The state](https://github.com/samebase/cloudflare-state-test/tree/alchemy-state-store) ·
[The deploys](https://github.com/samebase/cloudflare-state-test/actions/workflows/alchemy.yml) ·
[The store's package](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit#github-state-store)

## The whole setup

The [stack](./alchemy.run.ts) supplies Alchemy's passphrase encryption to the GitHub store.
These are the imports and the state setting to use in a stack.

```ts
import * as GitHubState from "@samebase/alchemy-kit/github-state";
import { withRunRecord } from "@samebase/alchemy-kit/run-record";
import { passphraseEncryption } from "alchemy/State/PassphraseEncryption";
import * as Layer from "effect/Layer";

const state = withRunRecord(
  GitHubState.state().pipe(Layer.provide(passphraseEncryption()), Layer.orDie),
);
```

Pass `state` alongside `providers` in `Alchemy.Stack`. The optional `withRunRecord` wrapper adds
the commit and the workflow run to each stage output.

The [deploy](./.github/workflows/alchemy.yml) and [destroy](./.github/workflows/destroy.yml)
workflows use the same settings for state.

- `permissions: contents: write`, so the run writes the branch with its own `GITHUB_TOKEN`.
- The repository secret `ALCHEMY_STATE_PASSPHRASE`. Generate it once and keep a backup. A different
  passphrase cannot open existing encrypted files.

The first deploy made the two branches. The
[quick start](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit#quick-start) has
the same steps for your repository.

## Where to look

- **[The state](https://github.com/samebase/cloudflare-state-test/tree/alchemy-state-store)** is one
  file for each resource.
  [The production project](https://github.com/samebase/cloudflare-state-test/blob/alchemy-state-store/samebase/cloudflare-state-test/prod/Project.json)
  is plain JSON. Files with secrets written by kit 0.16.0 start with an `alchemy:sealed:1:` header
  followed by JSON. The separate `github-state-spike` experiment and the state branch's original
  README use the [older format](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit#upgrade-from-versions-before-0160).
- **[Each write is a commit](https://github.com/samebase/cloudflare-state-test/commits/alchemy-state-store)**
  that names what it changed, such as `samebase/cloudflare-state-test prod: set Deployment`.
- **[The lock](https://github.com/samebase/cloudflare-state-test/commits/alchemy-state-store-lock)**
  of each stage is on the branch `alchemy-state-store-lock`. A second deploy of the same stage
  fails at once.
- **The stages.** A push to `main` deploys the stage `prod`. Each pull request deploys the stage
  `pr-<number>`, and closing it removes the preview and its state.
- **A preview and production deploy at the same time.** A preview reads the Convex project from the
  state of `prod` (`Convex.Project.ref("Project", { stage: "prod" })`). That read takes no lock, so
  each deploy holds only the lock of its own stage.

## How the store works

- It is Alchemy's own `makeBucketState` (`alchemy/State/BucketState`) with a Git branch as the
  bucket, read and written through GitHub's Git database API.
- All the writes that are waiting go into one commit. When another deploy moved the branch first,
  the store reads the new head and tries again.
- The lock is a lease file. A deploy renews it while it runs, and it ends after 60 seconds if the
  deploy stops without a release.
- Kit 0.16.0 uses [Alchemy's state encryption](https://github.com/alchemy-run/alchemy/pull/3167).
  Only values marked as secrets are encrypted. All other state is public in this repository.

The [package's README](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit#limits)
has the limits, and
[`GitHubState.ts`](https://github.com/samebase/samebase/blob/main/packages/alchemy-kit/src/github-state/GitHubState.ts)
is the source.

## The app

The app is the [samebase/base](https://github.com/samebase/base) starter: a public todo list on
[Convex](https://convex.dev), with Google sign-in on every pull request preview. Its README has the
app, the sign-in, and local development.

One thing differs here: a local `alchemy` run needs `GITHUB_TOKEN` and `ALCHEMY_STATE_PASSPHRASE` in
its environment. See
[From your laptop](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit#from-your-laptop).

- [How deploys work](./docs/deploys.md): the stages, the state, and local `alchemy deploy`.
- [Google sign-in](./docs/google-sign-in.md): the broker, `/oauth-client.json`, development, the
  broker's terms, and how to run your own broker.
- [Files](./docs/files.md): where things are, and which files are generated.

## License

[MIT](./LICENSE). Copy it, change it, ship it; keep the copyright line. See
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) for
included third-party material.
