# Reusable Aseprite environment — v0.1

Status: recovery inputs preserved; runnable package NOT yet produced. This repository is public: do not commit proprietary binaries, private artwork, credentials or private runtime archives.

The private Drive infrastructure folder contains the pinned 1.3.18.7 source archive, offline CLI patch and rebuild script; their SHA-256 checksums match the original CP519 register. Historical build and verification evidence is also preserved. The current executable is absent and CMake has not produced build.ninja. Historical verification is not current readiness.

## Packaging and restoration

Use the existing approved verification launcher and its companion scripts from the game repository's CP519 Aseprite verification branch (commit 72764c2428b9315a1dc75763755b689499b0156b). Supply the approved input privately. After a successful build, if permitted by the applicable licence:

    bash aseprite/runtime.sh pack /path/to/build/bin /path/to/verify_approved_aseprite.sh /path/to/approved.png /private/path/runtime.tar.gz

Keep the archive and SHA-256 privately. Restore without CMake or Ninja:

    bash aseprite/runtime.sh restore /private/path/runtime.tar.gz ARCHIVE_SHA256 /path/to/verify_approved_aseprite.sh /path/to/approved.png /empty/restore/directory

The helper checks platform, executable digest, dynamic-library resolution, version and existing real editor verification. It does not bundle OS libraries; the host must supply compatible libraries. The script does not certify a GUI. Store archives only if permitted; never publish them. No game artwork is included in the archive. A successful fresh-directory restoration, followed by cross-conversation restoration, is required before declaring continuity solved.

Source recovery remains a fallback only. Other native tools remain in the original game repository and private recovery register; do not duplicate game archives merely to populate infrastructure.
