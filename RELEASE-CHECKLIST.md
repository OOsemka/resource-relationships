# Maintainer checklist

Prepared from [PR #4](https://github.com/singlecheeze/resource-relationships/pull/4) at f8052d7f921fdcfdf38b116eb36bd1f6c066f8c6 against main 7fee70a0028f834d1c2bd631d4b15f11f8d8e228. The ZIP adds built assets, release documentation, an updated standalone deployment script, regenerated checksums and a quick-start correction. No plugin source changes.

1. Apply quick-start.patch to the PR checkout with git apply, then commit and push the README correction. The ZIP already includes it. The original quick start would have deployed v0.5.11 after building v0.5.12.
2. Confirm the Image check passes and merge PR #4. Verify the merged tree still matches the reviewed application and build files. Rebuild the ZIP if they differ.
3. Create tag v0.5.12 on the actual merged commit. Do not reuse v0.5.11. Wait for the tag-triggered Image run to finish.
4. Confirm GHCR publishes both 0.5.12-ocp4.22 and 0.5.12 for ghcr.io/singlecheeze/resource-relationships. For anonymous pulls, check package visibility and make it public if appropriate. Verify an unauthenticated pull.
5. Create the GitHub release from the existing tag, use RELEASE-NOTES.md as the body, and attach the prebuilt ZIP. Check the rollout and HTTPS manifest probes on OpenShift 4.22.

The PR Image run passed on Node 22. Local checks used Node 24 with previously installed dependencies after the offline npm cache missed a tarball. Typecheck, 28 tests, two DOM scenarios and production build passed. The compiled manifest reports 0.5.12. No cluster rollout was performed.
