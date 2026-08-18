# Claude Code

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows -- all through natural language commands. Use it in your terminal, IDE, or tag @claude on Github.

**Learn more in the [official documentation](https://code.claude.com/docs/en/overview)**.

<img src="./demo.gif" />

## Get started
> [!NOTE]
> Installation via npm is deprecated. Use one of the recommended methods below.

For more installation options, uninstall steps, and troubleshooting, see the [setup documentation](https://code.claude.com/docs/en/setup).

1. Install Claude Code:

    **MacOS/Linux (Recommended):**
    ```bash
    curl -fsSL https://claude.ai/install.sh | bash
    ```

    **Homebrew (MacOS/Linux):**
    ```bash
    brew install --cask claude-code
    ```

    **Windows (Recommended):**
    ```powershell
    irm https://claude.ai/install.ps1 | iex
    ```

    **WinGet (Windows):**
    ```powershell
    winget install Anthropic.ClaudeCode
    ```

    **NPM (Deprecated):**
    ```bash
    npm install -g @anthropic-ai/claude-code
    ```

2. Navigate to your project directory and run `claude`.

## Plugins

This repository includes several Claude Code plugins that extend functionality with custom commands and agents. See the [plugins directory](./plugins/README.md) for detailed documentation on available plugins.

## Troubleshooting

### Running on non-AVX / non-AVX2 hardware

Claude Code bundles a [Bun](https://bun.sh) runtime that requires AVX CPU instructions (Intel Sandy Bridge / AMD Bulldozer, ~2011, or newer). On older hardware or in virtualised environments where the hypervisor does not expose AVX to guests, the binary crashes with `Illegal instruction` or a segmentation fault.

**Affected environments include:**
- CPUs older than ~2011 (e.g. Intel Westmere/Nehalem, AMD pre-Bulldozer)
- VMs where AVX is not passed through: Hyper-V (Windows default), VirtualBox, many KVM/OpenStack/Proxmox VPS providers, Docker on non-AVX hosts

**Workaround — source build with esbuild:**

A community-maintained source build replaces the Bun runtime with [esbuild](https://esbuild.github.io/) (a pure Go binary with no AVX requirement):

```bash
git clone https://github.com/genose/claude-code-source-build-community-edition-noAVX-foroldtimer.git
cd claude-code-source-build-community-edition-noAVX-foroldtimer
git checkout noavx_esbuild
npm install
node scripts/build-cli.mjs
```

See [genose/claude-code-source-build-community-edition-noAVX-foroldtimer](https://github.com/genose/claude-code-source-build-community-edition-noAVX-foroldtimer) for full instructions.

**Tracked issues:** [#33153](https://github.com/anthropics/claude-code/issues/33153) · [#55520](https://github.com/anthropics/claude-code/issues/55520) · [#85571](https://github.com/anthropics/claude-code/issues/85571)

> **For Anthropic:** Bun officially publishes `*-baseline` builds that do not require AVX. Bundling the baseline variant would resolve this for all affected users without any code changes.

## Reporting Bugs

We welcome your feedback. Use the `/bug` command to report issues directly within Claude Code, or file a [GitHub issue](https://github.com/anthropics/claude-code/issues).

## Connect on Discord

Join the [Claude Developers Discord](https://anthropic.com/discord) to connect with other developers using Claude Code. Get help, share feedback, and discuss your projects with the community.

## Data collection, usage, and retention

When you use Claude Code, we collect feedback, which includes usage data (such as code acceptance or rejections), associated conversation data, and user feedback submitted via the `/bug` command.

### How we use your data

See our [data usage policies](https://code.claude.com/docs/en/data-usage).

### Privacy safeguards

We have implemented several safeguards to protect your data, including limited retention periods for sensitive information, restricted access to user session data, and clear policies against using feedback for model training.

For full details, please review our [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and [Privacy Policy](https://www.anthropic.com/legal/privacy).
