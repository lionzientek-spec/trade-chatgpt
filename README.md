# Cleric Trader — GitHub Actions build project

This project is configured for **Minecraft 26.4 + Fabric** and Java 25.
GitHub Actions will attempt to compile the supplied `ClericTrader.java` and publish the resulting JAR as a workflow artifact.

## Create the GitHub repository

1. On GitHub, create a new empty repository (for example `ClericTrader`).
2. Download and extract this ZIP.
3. In the new GitHub repository, choose **Add file → Upload files**.
4. Upload the *contents* of the extracted folder (including the hidden `.github` folder), not the ZIP itself.
5. Commit the files to `main`.

## Download the JAR

1. Open the repository's **Actions** tab.
2. Select **Build Fabric mod**.
3. Open the latest successful run.
4. At the bottom under **Artifacts**, download `ClericTrader-JAR`.
5. Extract that artifact ZIP. The `.jar` inside goes into your Minecraft `mods` folder.

Every push to `main`/`master` starts a build. You can also start one manually with **Actions → Build Fabric mod → Run workflow**.

## Important

- This workflow creates a JAR only if the Java source compiles successfully.
- The uploaded Java source has not yet been compiled against the 26.4 dependencies in this environment. If GitHub Actions reports compile errors, open the failed run, expand **Build mod**, and share the first error block so the source can be corrected.
- This is a **client-side** mod (`environment: client`). It does not install code on the DonutSMP server. Server rules and server-side validation still apply.
- The current source implements the settings menu, trade-selection logic, container/shulker handling and villager navigation as written in the uploaded file. A GitHub build does not by itself prove that every action works correctly in-game.
- The build uses the 26.4 toolchain values (Loom 1.19, Gradle 9.8, Loader 0.20.1, Java 25). Fabric's 26.4 development guidance specifies Loom 1.19 and Gradle 9.8. See https://fabricmc.net/2026/12/08/264.html.
