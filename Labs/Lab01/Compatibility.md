# Juice Shop compatibility after cloning

The exact course repository currently contains Juice Shop `14.5.1`. Its `package.json` declares Node.js `14 - 19`, the Dockerfile uses Node 18, and the checked-out tree has no tracked `yarn.lock`. The root `test` script only prints a message. The source revision used for this lab is `86c3d408bd0bba65a573185d9ebe115638e64e2b`.

## Reproduce the course on an isolated runner

1. Run `git show HEAD:package.json` and `git ls-files yarn.lock`. Check these again if you use a different revision.
2. Use the supplied Node `18.20.8` compatibility image for the legacy Yarn job. No host Node downgrade is required. The scanner jobs and Docker CLI use separate images. Node 18 is end-of-life; use it only for the disposable lab.
3. The baseline Yarn job skips package lifecycle scripts and optional downloads. This avoids triggering the legacy Angular/Cypress build simply to run the placeholder test. If an instructor-reviewed `yarn.lock` is available, track it; the examples automatically use `--frozen-lockfile`. Without it, the example keys the cache from the available manifest and tool reproducibility is limited. A package cache speeds downloads, but it does not turn an unpinned dependency tree into a lockfile. If old packages still will not resolve, set `JUICE_SHOP_INSTALL_MODE=placeholder-only` in the private GitLab project. This skips dependency installation and the cache writer, but still runs the recorded test stub. Record it as a CI wiring check, not an install, cache demonstration, or application test. To retry the real install, unset the variable.
4. To try the lecture's source-image build, check and apply the compatibility patch from the repository root:

   ```bash
   git apply --check "$LAB_FILES/examples/legacy-dockerfile.patch"
   git apply "$LAB_FILES/examples/legacy-dockerfile.patch"
   ```

   It pins both stages to the last Node 18 patch release and the same Debian family, pins the global TypeScript helpers to the legacy tree's generation, skips the Cypress browser download, and starts the app through `node`. Review the diff before committing it to your private project. Set `JUICE_SHOP_BUILD_MODE=source` in GitLab to select `docker build`.
5. If source dependency resolution, native compilation, or the frontend build still fails, capture the first meaningful package/build error. Set `JUICE_SHOP_BUILD_MODE=reference` (or unset it) to continue with the verified registry tag `bkimminich/juice-shop:v14.5.1`. That mode builds a tiny wrapper Dockerfile around the **prebuilt** image. The scanners still inspect your exact clone; the reference image does not contain your changes. The staged examples default to reference mode and the final config prevents publishing a reference image as if it contained your source commit.
6. If you cannot use a working Docker runner, still complete the local scans and use the failing/queued job plus a brief runner diagnosis as evidence. Do not enable privileged jobs on a shared runner that accepts untrusted code.

The GitLab YAML, pin existence, patch applicability and local scanner behavior were checked separately. A successful reference tag lookup does not prove the legacy source Dockerfile will build on every architecture or runner.

## Move to a maintained runtime

Use a separate branch or clone of [upstream OWASP Juice Shop](https://github.com/juice-shop/juice-shop/releases/tag/v20.5.0). That release provides Node.js 22 and 24 distributions. Prefer its documented Node.js version, package manager and Dockerfile together, then retest installation, image build, startup and scanner baselines. Renaming the old `FROM` image to Node 22/24 in isolation does not update Angular, native modules, dependencies or the application's engine support. The newer application is still intentionally insecure and belongs only in an isolated training environment.

- [Node.js release status](https://nodejs.org/en/about/previous-releases)
- [OWASP Juice Shop project](https://owasp.org/www-project-juice-shop/)
- [GitLab Docker-in-Docker requirements](https://docs.gitlab.com/ci/docker/docker_in_docker/)
