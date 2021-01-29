# Development Setup Instructions

1. Make sure you have git installed locally. https://git-scm.com/downloads
  > - Note: Windows will come with something called "Git Bash" and it's great to use for local development repo management.
  > - Additionally, it's more convenient to [set up git ssh access to github.](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh): 
2. Pull the repo into your [unity directory](https://forum.unity.com/threads/where-does-unity-store-project-directories.185950/)
  > - git bash
  > - `cd $YOUR_UNITY_PROJECT_DIR`
  > - `git clone git@github.com:Fluffy-Dollop/global-game-jam-2021.git`
3. Add project to Unity
  > - Go to unity hub and click "Add" and select the game folder
4. Open the project
5. Click Assets in the folder menu in the bottom left, and under the assets window just to the right of that find "test-multiplayer.unity" and click.
6. Go to Tools -> Project Cloner
  > - Attach the tab next to hierarchy in the up left corner
7. Click "Clone Project"
8. Open up unity hub and add your cloned project just like you added the original
9. Open the cloned project also so that you have two unity editors.
10. In the cloned project
  > 1. click on Hierarchy (top left) -> NetworkingManager 
  > 2. Go to the Inspector tab on the right side
  > 3. Find "Network Mode (Script)" and expand the options
  > 4. Un-check "Is Host"
11. Click Play in the original editor window
12. Click Play in the clone editor window

You should be able to move two separate players at the same time.