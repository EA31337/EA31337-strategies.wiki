## Creating new strategy (v3)

This is step-by-step guidance how to create a new strategy based on another example strategy using EA31337 framework (v3). 

1. Navigate to [Strategy-Demo](https://github.com/EA31337/Strategy-Demo) repository. Alternatively you can use any of the strategies from [EA31337-strategies](https://github.com/EA31337/EA31337-strategies) repository as your starting point.
2. Download it and use it as a starting point. Either use "Use this template" (as a new repository or in a codespace), "Download ZIP" or simply clone the code using Git client.
3. If you're using MetaEditor (4 or 5), place the code under Experts/ folder located in platform's Data Folder (_File menu, then Open Data Folder_). Unless you're using VS Code (either using a container or in Codespaces).
4. Similarly, you also need to download [EA31337-classes](https://github.com/EA31337/EA31337-classes) repository and place it under Includes/ folder located in platform's Data Folder when using MetaEditor.
5. Open main Stg's `.mq4`/`.mq5` file (depending on the platform) and compile the code.
6. Rename files accordingly (e.g. `rename s/Demo/Rider/ *.mq? && git add *.mq?`).
7. Replace all previous strategy references (e.g. Demo) to the new name. Example command: `sed -i'.bak' "s/Demo/Newname/g;s/demo/newname/g" $(grep -ilr demo *.* .github)`.
8. Recompile the code again.
9. Modify strategy code as required.
10. Use Git to manage your changes by committing your code.
11. Backtest your code in strategy tester in MetaTrader.