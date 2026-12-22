# ccstatusline

Use Bun for development. Keep both paths through `src/ccstatusline.ts` working under Bun and the built Node CLI.

- `bun install` applies the Ink patch for macOS backspace (`0x7f`). Check that behavior when upgrading Ink. Bun loads environment files directly.
- `bun run start` opens the Ink TUI in a terminal. `bun run example` pipes the sample JSON through the status renderer. Exercise both when changing shared behavior.
- Run `bun run test --run` for Vitest. Use only `bun run lint` for type checks and linting. Check both outputs and review ESLint's automatic fixes. Don't suppress rules in comments.
- `bun run build` bundles the Node CLI and replaces the version placeholder in `dist/ccstatusline.js` during postbuild.

Implement widgets against `src/types/Widget.ts` and register them in `src/utils/widgets.ts`. Check the editor preview and rendered output, including narrow terminals and flex separators.

Preserve settings migration in `src/utils/config.ts`. Claude installation logic must respect `CLAUDE_CONFIG_DIR`. For token metrics, cover the same model ID with and without the `[1m]` suffix and check JSONL transcript handling.
