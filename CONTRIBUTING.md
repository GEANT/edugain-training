# Workflow for contributing to eduGAIN Training Materials

Guidelines for managing eduGAIN training material using per-event branches.
Each event has its own branch where all work is done under the common `materials/` folder.
Generic improvements are later cherry-picked back into `main`.

---

## 1. Start working on a new event

#### 1. **Fetch and update local main branch**

```bash
git checkout main
git pull origin main
```

#### 2. **Create a new event branch**

Use the naming pattern training/YYYYMM-event.

```bash
git checkout -b training/202602-istanbul
git push -u origin training/202602-istanbul
```

Alternatively, through the GitHub web interface:

1. Navigate to the main branch: https://github.com/GEANT/edugain-training/tree/main
2. Click the **branch selector** at the top (left). A dropdown appears with a search box (text input).
3. Type the new branch name, for example `training/202602-istanbul`

GitHub will show a line like:

> **Create branch: training/202602-istanbul from main**

4. Click that line

The new branch is immediately created from the current main branch and checked out in the web UI.

#### 3. **Work on the event materials**

* Place all new or updated files (slides, agendas, tutorials, configs) in the `materials/` folder.
* Commit logically:
  * Generic changes (e.g. updated tutorials, improved configs)
  * Event-specific changes (slides, agenda, logistics)

Example:

```bash
git add materials/
git commit -m "feat(materials): add slides and attendance roster" # try to use a separate commit e.g. for an "updated IdP configuration tutorial"
git push
```

Alternatively, on the GitHub web interface:
1. Navigate to the branch: https://github.com/GEANT/edugain-training/tree/training/YYYYMM-event
2. Add or upload files directly via Add file → Upload files, or
3. Use Edit on existing files under materials/ to make initial changes, then commit to the new branch.

---

**Note:** Git is not well suited for managing large binary files (blobs), such as PowerPoint and PDF presentations.

⚠️ GitHub in particular warns when pushing files larger than 50 MiB and **blocks the push for files larger than 100 MiB. Files uploaded via a browser can be no larger than 25 MiB.** Reference: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github#file-size-limits

[Git LFS](https://git-lfs.com/) provides an abstraction layer for handling large files by storing references to the file in the repository, but not the actual file itself. Support is provided also built-in to GitHub, with 2 GB max file size plus 10 GiB bandwidth and storage included in the baseline plan (GitHub Free).
However client-side support for Git LFS is required, otherwise collaborators (team members, attendees) will only fetch the pointer files, and won't have access to any of the actual data. On the GitHub web interface only the pointer files are shown as a consequence. Reference: https://docs.github.com/en/repositories/working-with-files/managing-large-files/collaboration-with-git-large-file-storage

#### 4. **Share draft materials with teammates**

Push frequently and use GitHub’s web interface for early review if needed.
Team members can browse the branch directly at:
https://github.com/GEANT/edugain-training/tree/training/YYYYMM-event

## 2. Provide attendees with download instructions

Once the event branch contains finalized materials:

* Find the download link in GitHub:

   * Navigate to: https://github.com/GEANT/edugain-training/tree/training/YYYYMM-event
   * Click the “Code” button → “Download ZIP”

* Or provide a direct download URL for an archive, which includes every file in the tree, extracted under `edugain-training-training-YYYYMM-event/materials/`.

```
https://github.com/GEANT/edugain-training/archive/refs/heads/training/YYYYMM-event.zip # or .tar.gz
```

Replace training/YYYYMM-event with the actual branch name. Example:

```
https://github.com/GEANT/edugain-training/archive/refs/heads/training/202602-istanbul.zip
```

## 3. Finalize the event and tag the materials

After the training concludes:

#### 1. Tag the final commit

Tag the event branch to mark the finalized material snapshot.

```bash
git checkout training/202602-istanbul
git pull
git tag -a training-202602-istanbul -m "Final materials for eduGAIN 2026 training in Istanbul"
git push origin training-202602-istanbul
```

Alternatively, on the GitHub web interface, tags can be created as part of publishing a new release:
1. Navigate to https://github.com/GEANT/edugain-training and click **Create a new release**, or go directly to https://github.com/GEANT/edugain-training/releases/new
2. Click **Tag** at the top (left). In the dropdown that appears click **Create new tag** and enter the tag name, for example: training-202602-istanbul
3. Click **Target** (next to Tag). In the dropdown that appears select the event branch, for example: training/202602-istanbul
4. In the **Release Title** enter the same message as for the annotated tag above: Final materials for eduGAIN 2026 training in Istanbul
5. Click **Publish Release**

#### 2. Share tag-based download link (optional)

GitHub similarly supports ZIP downloads of tags:

```
https://github.com/GEANT/edugain-training/archive/refs/tags/training-202602-istanbul.zip
```

You can also find the download links on the GitHub web interface: https://github.com/GEANT/edugain-training/tags

This link remains stable even if the branch is later deleted.

## 4. Cherry-pick generic updates back to main

After tagging the event, identify commits that improved generic materials (tutorials, configs, etc.) and port them to main.

#### 1. Create a feature branch for merging

```bash
git checkout main
git pull origin main
git checkout -b feature/generic-updates-202602
```

#### 2. Cherry-pick specific commits from the event branch

List commits first:

```bash
git log training/2026202-istanbul -- materials/
```

Then cherry-pick individual commits:

```bash
git cherry-pick <commit-sha>
```

#### 3. Push and open a Pull Request

```bash
git push -u origin feature/generic-updates-202602
```

Then open a pull request (PR) on GitHub:

* Base branch: main
* Compare branch: feature/generic-updates-202509
* Title: “Generic material updates from Istanbul 2026 training”
* Add reviewers as needed.

Upon pushing the feature branch, GitHub's hooks will provide the link to follow for opening the PR.
