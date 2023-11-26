# Introduction
Mod versioning is crucial for maintaining consistency, tracking changes, and ensuring compatibility with other mods. To facilitate a standardized approach, every mod must follow a specific versioning pattern. The recommended versioning scheme are `X.Y.Z`, where each part represents a different aspect of the version.

# Version Components
* **X (Major):** Signifies significant, often backward-incompatible, changes or overhauls. Increment this number when introducing major features or structural changes that may affect existing functionality.

* **Y (Minor)**: Indicates backward-compatible additions or improvements. Increment this number for new features or enhancements that don't break existing functionality.

* **Z (Patch)**: Represents bug fixes, optimizations, or minor adjustments. Increment this number for small changes that don't introduce new features but enhance overall stability.

# Extended Versioning
While the standard versioning format is `X.Y.Z`, there are cases where an extended version may be necessary to accommodate specific scenarios or mod evolution over time. Once you adopt a versioning pattern, you shouldn't ever change to another one, as it may introduce issues with the automatic check of updates, if available.

* **"W.X.Y.Z":** Use this extended format when your mod undergoes significant changes or evolves over time, requiring additional digits for versioning. This accommodates more nuanced updates, substantial improvements, or major feature additions.

* **"X.Y":** For smaller mods or updates that don't warrant a patch-level change, a two-digit version like "X.Y" is suitable. This format is ideal for mods with incremental improvements without major overhauls.

* **"X":** In cases where only minor adjustments are made, a single-digit version like "X" may be appropriate. This is useful for mods with minimal changes or hotfixes.

# Filling in the GitHubLink variable
This should just contain the link to your repository, like this: `https://github.com/Author/RepositoryName`

# GitHub Releases Tags
If your mod has a corresponding GitHub repository, consider synchronizing your versioning pattern with the releases tags on the repository. This alignment provides users with a seamless experience, allowing your mod to automatically check for updates and notify users about it, all in-game.

For example, if your mod's GitHub release is tagged as `1.2.0`, ensure that the mod's version follows the same `X.Y.Z` pattern.

# Restrictions
Make sure that both your GitHub release tags, as well as the mod's version **do not contain any letters**, just numbers and periods. GitHub release tags usually start with the prefix "v" (for example, "v1.2.0"), but in this case this prefix should not be used.

